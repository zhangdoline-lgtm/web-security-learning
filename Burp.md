## Burp Suite:
It is probably the best tool use in web security. it helps me capture my http requests and responses.
Burp Suite is a web application security testing platform developed by PortSwigger. It helps security researchers and penetration testers inspect, analyse and test HTTP and HTTPS traffic between a browser and a web application.

It is commonly used to identify web vulnerabilities such as:
- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
- Authentication vulnerabilities
- Access Control vulnerabilities
- Other web application security weaknesses.

## 2. Important Features of Burp Suite

### A. Proxy
Allows testers to intercept and inspect HTTP requests and responses between a browser and a web server.

### B. Repeater
Allows testers to modify and resend HTTP requests to observe how an application responds.

### C. Intruder
Helps automate customised HTTP requests for authorised security testing.

### D. Decoder
Helps encode and decode different data formats, such as URL encoding and Base64.

### E. Comparer
Compares two pieces of data to identify differences.

### F. Scanner
In supported Burp Suite editions, helps automatically detect certain web vulnerabilities.

## 3. How Burp Suite Works

1. A user visits a website using a configured browser.
2. The browser sends an HTTP or HTTPS request.
3. Burp Proxy intercepts the request when interception is enabled.
4. The tester examines or modifies the request.
5. The request is forwarded to the web server.
6. The server sends a response.
7. Burp allows the tester to inspect the response.

## 4. Important Terms

| Term | Meaning |
|---|---|
| HTTP | Protocol used for communication between browsers and servers. |
| HTTPS | Secure, encrypted version of HTTP. |
| Request | Information sent from a client to a server. |
| Response | Information returned by a server. |
| Headers | Additional information included in requests and responses. |
| Cookies | Small pieces of data used by websites, often for session management. |
| Parameters | Values supplied to an application through requests. |

## 5. Why Burp Suite Is Important in Bug Bounty

Burp Suite helps bug hunters:

- Inspect application behaviour.
- Identify potentially vulnerable inputs.
- Analyse authentication and session handling.
- Test application responses.
- Investigate suspected vulnerabilities.
- Prepare evidence for vulnerability reports.

## 6. Key Takeaway

Burp Suite is one of the important tools used in web application penetration testing. I understand its features, especially Proxy and Repeater, this provides a strong foundation for investigating vulnerabilities such as SQL Injection, XSS and authentication weaknesses.

**Learning status:** Beginner
