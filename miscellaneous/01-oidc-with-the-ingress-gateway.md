# OpenID Connect at the Istio ingress gateway

How do you implement OpenID Connect (OIDC) with the ingress gateway in Istio?

## Key point

Istio itself only does **JWT validation**. It does not run an interactive OIDC login (no redirect to a login page, no Authorization Code flow). For a browser login you need an OIDC client in front of the apps, usually **oauth2-proxy** connected through External Authorization (ext_authz).

> [!NOTE]
> **What is oauth2-proxy?**
> A small external pod (not part of Istio) that acts as the OIDC client for apps without a login of their own.
>
> **Its job, in short:**
> 1. Redirect users without a session to the IdP (for example Keycloak).
> 2. Exchange the returned `code` for tokens (JWTs) on the back channel.
> 3. Give the browser a session cookie, so the IdP is not asked on every request.
> 4. Answer the gateway's ext_authz question per request: "allowed" (optionally with identity headers or the JWT) or "denied + redirect".
>
> **What it does not do:** it does not decide who may use which app (that is `AuthorizationPolicy`), and it is not the IdP (it stores no users and issues no tokens).

![Which variant do I need?](/images/oidc-decision.svg)

| | Variant 1: JWT validation | Variant 2: oauth2-proxy + ext_authz |
|---|---|---|
| Client | API or service that gets a token from the IdP first | Browser user without a session |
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

### How does the client know it has to get a token from the IdP?

In variant 1 it does not find out by itself. This is set up beforehand:

1. The client is registered at the IdP (in Keycloak as a client with `client_id` and `client_secret`) and gets the rights it needs.
2. The client is configured with the IdP address and credentials (config, secret or environment variable).
3. The token endpoint can be derived from the issuer URL via discovery: `https://<idp>/realms/<realm>/.well-known/openid-configuration`.
4. Machines get the token with the client credentials flow against the token endpoint.

"Client" means two things here: an **entry in Keycloak** (Clients, with `client_id`, `client_secret` and allowed flows, only a registration) and the **program** that makes the calls (your script, service or `curl`). Keycloak does not ship that program, you write or configure it. It uses the credentials from the entry.

Example with `curl` (client credentials flow, steps 1 and 2 in the diagram):

```bash
# 1 obtain the token from the IdP
TOKEN=$(curl -s -X POST \
  https://keycloak.example.com/realms/demo/protocol/openid-connect/token \
  -d grant_type=client_credentials \
  -d client_id=my-api-client \
  -d client_secret="$CLIENT_SECRET" | jq -r .access_token)

# 2 call the gateway with the token
curl -H "Authorization: Bearer $TOKEN" https://app.example.com/api
```

Libraries such as `keycloak-js` are meant for apps that handle the login themselves, not for the case where oauth2-proxy sits in front.

The gateway tells the client almost nothing: no token gives `403` (`RBAC: access denied`), an invalid token gives `401` (`Jwt verification fails`), neither names the IdP. Do not rely on Istio setting a `WWW-Authenticate` header that points to the IdP.

This is the difference to variants 2 and 3: with a browser the system tells the client. oauth2-proxy answers with `302 Location: https://<idp>/auth?...` and the browser follows the redirect, without any configuration by the user.

> Pitfall: `RequestAuthentication` alone does **not** reject requests without a token. Only the `AuthorizationPolicy` with `requestPrincipals` enforces it. A request with an *invalid* token is always rejected with 401. A request with *no* token gets 403 once the policy is in place.

## Variant 2: browser login with oauth2-proxy

![oauth2-proxy flow](/images/oidc-oauth2-proxy-flow.svg)

1. The browser calls the app without a session. The gateway asks oauth2-proxy (ext_authz), which denies the request and redirects to the IdP.
2. The user logs in at the IdP. The IdP redirects to `/oauth2/callback` with an authorization code.
3. oauth2-proxy exchanges the code for tokens on the back channel and sets a session cookie.
4. From then on, every request carries the cookie. oauth2-proxy answers "allow" and the gateway forwards the request, adding identity headers.

### What oauth2-proxy is and who talks to the IdP

oauth2-proxy is **not part of Istio**. It is a normal pod (Deployment plus Service, usually installed with the `oauth2-proxy/oauth2-proxy` Helm chart) that you run in the cluster, for example in a namespace `auth`. It acts as the OIDC client for apps that have no login of their own.

It is also not specific to Istio. It is an independent open-source project (CNCF sandbox, `github.com/oauth2-proxy/oauth2-proxy`) and works the same way behind nginx or Traefik. Istio does not ship it and has no add-on for it.

So why `action: CUSTOM`? That is just one value of `AuthorizationPolicy.action`:

| action | Who decides? |
|---|---|
| `ALLOW` / `DENY` | Istio itself, based on the rules in the policy |
| `AUDIT` | Istio only logs, it does not decide |
| `CUSTOM` | An **external service** that Istio does not bring along |

With `CUSTOM`, Istio only provides the hook (ext_authz). `provider.name` points to an entry in `meshConfig.extensionProviders`, which contains the address of the pod. Instead of oauth2-proxy this could be another service, for example OPA, Authelia or Pomerium. Keycloak Gatekeeper (later Louketo Proxy) used to be Keycloak's own proxy for this, but it is discontinued and was archived in 2021. Keycloak itself is only the IdP in this setup.

The IdP is contacted over two different channels:

| Channel | Who calls the IdP | What happens |
|---|---|---|
| Front channel (via browser) | The **browser** | oauth2-proxy answers the gateway with `deny` and a `302 Location: https://<idp>/auth?client_id=...&redirect_uri=.../oauth2/callback`. The gateway passes this on, the browser opens the IdP login page, and after the login the IdP redirects the browser back to `/oauth2/callback?code=...`. |
| Back channel (direct) | The **oauth2-proxy pod** | It sends the `code` together with client ID and client secret to the IdP token endpoint and receives ID and access token. |

Consequences:

- The IdP must be reachable **from the oauth2-proxy pod**. With a restricted egress (`outboundTrafficPolicy: REGISTRY_ONLY`) you need a `ServiceEntry` for the IdP host.
- The IdP must be reachable **from the browser** as well, because the login page is opened there.
- The redirect URI (`https://app.example.com/oauth2/callback`) must be registered at the IdP as a valid redirect for the client.
- After the login, oauth2-proxy sets a **session cookie** (`_oauth2_proxy`, encrypted and signed with `--cookie-secret`). It lives in the browser, not at the IdP. On later requests oauth2-proxy only checks this cookie and does not call the IdP again, except to refresh the token.
- The gateway asks oauth2-proxy **for every request** (ext_authz). This is why the callback and health paths must be excluded in the policy (see below). Otherwise the callback request itself goes through the check without a session cookie. Depending on the setup (for example with a `pathPrefix` such as `/oauth2/auth` on the extension provider) it is answered with 401 and redirected to the IdP again, so the code is never redeemed and the user ends up in a redirect loop. The exclusion makes this deterministic.

### Which tokens does Keycloak return?

In the back channel (step "code for tokens") Keycloak returns three tokens:

| Token | Purpose | Format at Keycloak |
|---|---|---|
| `id_token` | Says **who** logged in (name, email, `sub`) | JWT |
| `access_token` | For calling APIs | JWT |
| `refresh_token` | Gets new tokens without a new login | JWT |

That access and refresh token are JWTs is a Keycloak specific choice. OAuth2 does not prescribe the format. The **browser never sees these tokens**, it only gets the session cookie from oauth2-proxy. oauth2-proxy keeps the tokens, by default encrypted inside the cookie (which gets large) or in a Redis session store, which is recommended with more than one replica.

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

Why `notPaths`: `/oauth2/*` (callback, sign-in, sign-out) is served by oauth2-proxy itself. If the gateway asked ext_authz about these paths, the callback would be checked like any other request and, depending on the setup, the user could never complete the login. The app path itself stays protected, because every other path is checked. Since these paths skip the check, you also need a `VirtualService` (or HTTPRoute) rule that routes `/oauth2/*` to the oauth2-proxy service, otherwise the callback would reach the app instead.

Optional: combine it with variant 1, see variant 3 below.

## Variant 3: oauth2-proxy for the login, Istio checks the JWT and claims

![Combined flow](/images/oidc-combined.svg)

This is variant 2 plus a JWT check, for the browser path only. oauth2-proxy does the login. Istio then decides who may access the app, based on the claims in the token (for example `groups`).

- **Phase A (once per session):** login with Keycloak, oauth2-proxy gets the JWTs on the back channel and gives the browser only a session cookie.
- **Phase B (every request):** the gateway asks oauth2-proxy (ext_authz), which allows the request and adds `Authorization: Bearer <JWT>`. The gateway forwards it, and the sidecar of the app validates the JWT (`RequestAuthentication`) and checks the claims (`AuthorizationPolicy`).

oauth2-proxy does **not** pass the token on by default. You have to enable it in two places:

1. oauth2-proxy: `--set-authorization-header=true` (sets `Authorization: Bearer ...`, by default the ID token; check this for your version), `--set-xauthrequest=true` (`X-Auth-Request-User`, `X-Auth-Request-Email`), and with `--pass-access-token=true` also `X-Auth-Request-Access-Token`.
2. Istio: list the headers in `headersToUpstreamOnAllow` of the extension provider. Headers not listed there are dropped by the gateway.

| Pattern | oauth2-proxy passes on | Who checks? |
|---|---|---|
| A: identity only | `X-Auth-Request-User` / `-Email`, no JWT | Nobody checks a token. The app trusts the gateway, which is only safe if the app cannot be reached around the gateway. |
| B: pass the JWT (this diagram) | `Authorization: Bearer <JWT>` | The sidecar of the app: `RequestAuthentication` and `AuthorizationPolicy`. |

Put `RequestAuthentication` on the **app workload** (sidecar), not on the gateway. The gateway runs its own JWT check before ext_authz adds the header, so it would not see the token that oauth2-proxy passes on. istiod fetches the Keycloak keys (JWKS) and pushes them to the sidecar, so the signature is verified without calling Keycloak per request.

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-keycloak
  namespace: my-app
spec:
  selector:
    matchLabels:
      app: my-app
  jwtRules:
  - issuer: "https://keycloak.example.com/realms/demo"
    jwksUri: "https://keycloak.example.com/realms/demo/protocol/openid-connect/certs"
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-admin-group
  namespace: my-app
spec:
  selector:
    matchLabels:
      app: my-app
  action: ALLOW
  rules:
  - when:
    - key: request.auth.claims[groups]
      values: ["admin"]
```

Mixed clients: if the same app is also called by APIs, route `/api/*` with variant 1 (JWT only) and the web UI with variant 3. The two variants run side by side for different paths.

## Alternatives

- **Envoy OAuth2 filter via EnvoyFilter:** no extra pod, but fragile and hard to maintain.
- **Istio Authservice:** exists, but is barely maintained. Not recommended.
- **Gateway API instead of the Istio Gateway:** the policies attach with `targetRefs` instead of `selector`.

## Recommendation

- Pure APIs: variant 1.
- Web apps with a login: variant 3 (variant 2 plus JWT and claim check at the app sidecar). Variant 2 alone lets in everyone who can log in.
- The IdP (Keycloak, Entra ID, a Telekom IdP) only changes issuer and JWKS URL. The Istio side stays the same.
- Check the exact oauth2-proxy flags and the `security.istio.io` API version against the docs for your versions.
