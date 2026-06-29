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

### Accepting arbitrary signatures

JWT libraries typically provide one method for verifying tokens and another that just decodes them. For example, the Node.js library jsonwebtoken has verify() and decode().

Occasionally, developers confuse these two methods and only pass incoming tokens to the decode() method. This effectively means that the application doesn't verify the signature at all.

#### Lab: JWT authentication bypass via unverified signature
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
<br>



### Accepting Tokens with No Signature

The JWT header's `alg` parameter tells the server which algorithm to use for verification — but since this comes from unverified, attacker-controlled input, the attacker effectively dictates how their own token gets checked.

JWTs can also be left unsigned by setting `alg` to `none` (an "unsecured JWT"). Servers usually block this, but since the filtering is just string matching, it can sometimes be bypassed with obfuscation tricks like mixed-case (`None`, `NONE`) or unusual encodings.

**Note
Even if the token is unsigned, the payload part must still be terminated with a trailing dot.**

#### Lab: JWT authentication bypass via flawed signature verification

This lab uses a JWT-based mechanism for handling sessions. The server is insecurely configured to accept unsigned JWTs.

To solve the lab, modify your session token to gain access to the admin panel at /admin, then delete the user carlos.

You can log in to your own account using the following credentials: wiener:peter

<br> 1. Sames as before as you login intercerpt with Burp suite. Go to the Proxy > HTTP history tab and look at the post-login GET /my-account request.

<br> 2. Double-click the payload part of the token to view its decoded JSON form in the Inspector panel. Notice that the sub claim contains your username. Send this request to Burp Repeater.

<br> 3. In Burp Repeater, change the path to /admin and send the request. Observe that the admin panel is only accessible when logged in as the administrator user.

<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/421d5377-91e5-424f-a530-104599b70223" />



<br> 4. Select the payload of the JWT again. In the Inspector panel, change the value of the sub claim to administrator, then click Apply changes.

<br> 5. Select the header of the JWT, then use the Inspector to change the value of the alg parameter to none. Click Apply changes.

<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/c5f8ae28-5275-4154-9f46-191e0a802202" />

<br> 6. In the message editor, remove the signature from the JWT, but remember to leave the trailing dot after the payload.

<img width="640" height="633" alt="image" src="https://github.com/user-attachments/assets/bdefc80e-5b71-4523-b442-7bf235029dc6" />

<br> <img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/cdb3cbfc-ab97-49de-9a7e-b165f8948598" />

<br> 7. Copy the Session Cookie and replace it like before in the browser to sign in as admin.

<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/7b583400-0343-4a14-bb14-ce32833f5eba" />

<br><img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/9baf377a-968f-435d-adc2-616c9999724d" />
<br> 8. Remember to refresh the page once you paste the cookie.





























