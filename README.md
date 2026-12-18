# Application Security Portfolio

During my cybersecurity internship, I assessed an Android app and a public website. I checked scanner results against application code, device logs and HTTP responses, then recommended fixes for the issues I could verify.

![Seven validated findings. Android had one High and two Medium. Web had three Medium and one Low/Medium.](assets/findings.svg)

## Case studies

Each one-page report includes the evidence behind the risk ratings, recommended fixes and a proposed retest.

| Report | Scope | Selected tools |
| --- | --- | --- |
| **[Android assessment (PDF)](reports/android-security-review.pdf)** | Verification messages, App Links and network policy | MobSF, JADX, Apktool, ADB, Frida |
| **[Web assessment (PDF)](reports/web-security-review.pdf)** | Routing cookies, browser security headers and TLS | Qualys, Nmap, curl, Burp Suite |

## How I assessed risk

### Android · Could a verification code reach the logs?

In JADX, I traced the full SMS message, including the one-time password, to a debug logging call. Device logs confirmed that the receiver started, but they contained no live code during testing.

I prioritized removing the logging call because diagnostic records could expose a valid code. To verify the fix, I would use a synthetic code and check both device logs and diagnostic reports for the code and the full message.

### Web · What did the routing cookie reveal?

A load balancer’s cookie exposed internal routing details and lacked the `Secure` flag. I recorded two findings because each required a different fix. An opaque cookie value would hide the routing details. The `Secure` flag would restrict transmission to HTTPS.

I limited the impact assessment to information disclosure and potential transmission over HTTP. Nothing in the evidence showed that this cookie could grant access to a user account.

---

**Selim Harzallah** · These summaries omit client names, system identifiers and raw testing data.
