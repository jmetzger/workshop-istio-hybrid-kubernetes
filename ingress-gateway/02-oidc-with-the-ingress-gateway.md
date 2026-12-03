# OpenID Connect at the Istio ingress gateway

How do you implement OpenID Connect (OIDC) with the ingress gateway in Istio?

## Key point

Istio itself only does **JWT validation**. It does not run an interactive OIDC login (no redirect to a login page, no Authorization Code flow). For a browser login you need an OIDC client in front of the apps, usually **oauth2-proxy** connected through External Authorization (ext_authz).

![Which variant do I need?](/images/oidc-decision.svg)

| | Variant 1: JWT validation | Variant 2: oauth2-proxy + ext_authz |
|---|---|---|
| Client | API or service that already has a token | Browser user without a session |
| Login redirect | no | yes (Authorization Code flow) |
| Extra component | none | oauth2-proxy |
| Istio resources | `RequestAuthentication`, `AuthorizationPolicy` (ALLOW) | `meshConfig.extensionProviders`, `AuthorizationPolicy` (CUSTOM) |
| Typical use | REST APIs, machine to machine | Web apps, dashboards |

## Variant 1: JWT validation at the gateway

![JWT validation flow](/images/oidc-jwt-flow.svg)

1. The client gets a token from the identity provider (IdP).
2. The client sends the request with `Authorization: Bearer <JWT>` to the ingress gateway.
3. istiod fetches the public keys (JWKS) from the IdP and pushes them to the gateway via xDS. The gateway checks signature, issuer and audience.
4. The `AuthorizationPolicy` decides whether the request is allowed, and a valid request is forwarded to the app.

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-keycloak
  namespace: istio-system        # namespace of the ingress gateway
spec:
  selector:
    matchLabels:
      istio: ingressgateway
  jwtRules:
  - issuer: "https://keycloak.example.com/realms/demo"
    jwksUri: "https://keycloak.example.com/realms/demo/protocol/openid-connect/certs"
    audiences: ["my-app"]
    forwardOriginalToken: true
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
  namespace: istio-system
spec:
  selector:
    matchLabels:
      istio: ingressgateway
  action: ALLOW
  rules:
  - from:
    - source:
        requestPrincipals: ["*"]   # only requests with a valid JWT
```

> Pitfall: `RequestAuthentication` alone does **not** reject requests without a token. Only the `AuthorizationPolicy` with `requestPrincipals` enforces it. A request with an *invalid* token is always rejected with 401. A request with *no* token gets 403 once the policy is in place.

## Variant 2: browser login with oauth2-proxy

![oauth2-proxy flow](/images/oidc-oauth2-proxy-flow.svg)

1. The browser calls the app without a session. The gateway asks oauth2-proxy (ext_authz), which denies the request and redirects to the IdP.
2. The user logs in at the IdP. The IdP redirects to `/oauth2/callback` with an authorization code.
3. oauth2-proxy exchanges the code for tokens on the back channel and sets a session cookie.
4. From then on, every request carries the cookie. oauth2-proxy answers "allow" and the gateway forwards the request, adding identity headers.

### Setup in three steps

1. Deploy oauth2-proxy (`--provider=oidc`, `--oidc-issuer-url`, client ID and secret, `--set-xauthrequest`, and optionally `--pass-access-token`).
2. Register it in the mesh config:

```yaml
meshConfig:
  extensionProviders:
  - name: oauth2-proxy
    envoyExtAuthzHttp:
      service: oauth2-proxy.auth.svc.cluster.local
      port: 4180
      includeRequestHeadersInCheck: ["cookie", "authorization"]
      headersToUpstreamOnAllow: ["authorization", "x-auth-request-user", "x-auth-request-email"]
      headersToDownstreamOnDeny: ["set-cookie", "location"]
```

3. Apply it to the gateway with a `CUSTOM` policy:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ext-authz-oidc
  namespace: istio-system
spec:
  selector:
    matchLabels:
      istio: ingressgateway
  action: CUSTOM
  provider:
    name: oauth2-proxy
  rules:
  - to:
    - operation:
        notPaths: ["/healthz", "/oauth2/*"]   # callback must not be checked
```

Optional: combine it with variant 1. The apps then verify the JWT that oauth2-proxy passes on and can use claims such as groups in policies (`request.auth.claims[groups]`).

## Alternatives

- **Envoy OAuth2 filter via EnvoyFilter:** no extra pod, but fragile and hard to maintain.
- **Istio Authservice:** exists, but is barely maintained. Not recommended.
- **Gateway API instead of the Istio Gateway:** the policies attach with `targetRefs` instead of `selector`.

## Recommendation

- Pure APIs: variant 1.
- Web apps with a login: variant 2, optionally with `RequestAuthentication` on top.
- The IdP (Keycloak, Entra ID, a Telekom IdP) only changes issuer and JWKS URL. The Istio side stays the same.
- Check the exact oauth2-proxy flags and the `security.istio.io` API version against the docs for your versions.
