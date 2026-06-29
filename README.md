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

### Lab: JWT authentication bypass via unverified signature
This lab uses a JWT-based mechanism for handling sessions. Due to implementation flaws, the server doesn't verify the signature of any JWTs that it receives.

To solve the lab, modify your session token to gain access to the admin panel at /admin, then delete the user carlos.

You can log in to your own account using the following credentials: wiener:peter

**Tool : Burp suite** 

1. As Burp Suite starts login to your account with the credentials given.


<br> 2. In Burp, go to the Proxy > HTTP history tab and look at the post-login GET /my-account request. Observe that your session cookie is a JWT.

 <img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/091c3ef1-b3e4-4a8f-903a-6d49e0eb6ea9" />

<br> 3. Double-click the payload part of the token to view its decoded JSON form in the Inspector panel. Notice that the sub claim contains your username. Send this request to Burp Repeater.

<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/0bc10a94-e8ac-42a7-a79b-d45f8c7e043c" /> 


<br> 4. In Burp Repeater, change the path to /admin and send the request. Observe that the admin panel is only accessible when logged in as the administrator user.

<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/c3f4e689-66cf-473a-8614-8776ddb96bd4" />


<br> 5. Select the payload of the JWT again. In the Inspector panel, change the value of the sub claim from wiener to administrator, then click Apply changes.
        Send the request again. Observe that you have successfully accessed the admin panel.
<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/ad245488-5ea6-46f7-911e-863db4187925" />


<br> 6. Once its shows success in burp repeater I copy the value in `Cookie: session =`. in the browser go to Inspect and navigate to application where Session Cookies are stored. 

<br> 7. Replace `weiner's` cookie with `admin's` cookie. That will escalate you to `admin` and you can now delete user `carlos`

<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/aecbd2fb-8621-445e-96dd-a6f2af4049f8" />















