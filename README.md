# JWT-Attacks
In this section, we'll look at how design issues and flawed handling of JSON web tokens (JWTs) can leave websites vulnerable to a variety of high-severity attacks.

Relevant sources (https://portswigger.net/web-security/jwt   |   https://www.jwt.io/)

I'm not going to give much details to the topic because the sources do that job quite well. I'll be focusing on the Labs challenges.

# Introduction to JSON Web Tokens (JWT)

A JWT (RFC 7519) is a compact, self-contained way to securely transmit information as a JSON object, trustable because it's digitally signed. It consists of three Base64-URL parts separated by dots: a **header** (token type + signing algorithm), a **payload** (claims — registered, public, or private), and a **signature** (computed over the header and payload using the declared algorithm and a secret/private key).

Signing is either **symmetric** (HS256 — one shared secret signs and verifies) or **asymmetric** (RS256 — a private key signs, a public key verifies). Confusing the two is itself an attack vector. JWTs are mainly used for authentication/authorization (sent with each request to prove session validity) and information exchange (signature proves integrity + sender identity).

**Why they're exploitable**: JWT attacks involve tampering with a token to bypass auth or impersonate users. This works because JWT specs are flexible by design, leaving implementation details — and mistakes — up to developers. A forged valid token can mean full account takeover.

PortSwigger's JWT module covers this through labs on unsigned/"none" tokens, weak HMAC secrets, algorithm confusion, and header injection (`jwk`, `jku`, `kid`) — covered one by one below.

## Exploiting flawed JWT signature verification
Servers don't store the JWTs they issue — each token is self-contained, so the server has no record of what the original signature should be. If it fails to verify the signature properly, an attacker can edit claims like `username` or `isAdmin` freely to impersonate users or escalate privileges.

One common cause: JWT libraries usually offer a `verify()` method and a separate `decode()` method. Developers sometimes mistakenly call only `decode()` — reading the claims but never checking the signature — letting attackers submit tampered tokens with any signature (or none) and have them accepted.
