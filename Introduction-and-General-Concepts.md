Security is an important topic for any developer. In almost every application (except, perhaps, the one stored in this repository), security is important to maintaining its health and viability. The application in this repository is designed to show security flaws along with methods for fixing them. Some security concepts are applicable in many situations, and some of these are detailed below.

## Untrusted Data

Untrusted data is any data that is not verifiable, so therefore the intent may be malicious. Untrusted data can contain SQL Injection, XSS or malware binaries. Untrusted data includes the query string, form data, cookies, request headers, services consumed by the server, or even from data already in the database.

## Defense in Depth

There is no such thing as an un-hackable system. As such, it is a good idea to apply as many layers of defense as you can to protect your system. If one defense fails, this way the next layer of defense can still protect the system. Often choosing which layers of defense should be applied to the system can be a trade-off between different factors, such as security vs. usability or security vs. available resources. The right balance will be application specific, and should be identified as the application is being built.

## Whitelisting vs. Blacklisting

When validating data, always use a whitelist instead of a blacklist. Whitelists mean that you validate the data against a list of known good values, while a blacklist is a list of known bad values. The problem with a blacklist is that attackers will find a new attack vector and circumvent the protections that you have set up. With a whitelist, you know that every value that passes through will be a valid, non-malicious one.

## Assume the Client is Compromised

Apart from XSS, a lot of the security vulnerabilities in a system happen on the server. Attacks are often automated and the attacker usually circumvents the front end completely to launch attacks at the server. An example is that an attacker can use Fiddler to construct and send requests, or to proxy traffic so they can alter requests to and responses from the server. As such, the server should always assume that the client has been compromised, and should not make any assumptions about the data being sent back.

## "Security through Obscurity" Isn't Secure

[xkcd comic about Obscurity](https://xkcd.com/1105/)

Just because you can't see something on the front end does not mean that it is not accessible on the server. All access controls should be handled on the client from a usability standpoint, but the server should also verify all of the data entering the system, and all access to endpoints.