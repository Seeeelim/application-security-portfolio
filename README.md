# Application Security Portfolio

**Selim Harzallah** · Mobile and web penetration testing

During my cybersecurity internship, I assessed an Android app and a public website with a chatbot. I checked scanner results against decompiled code, device logs and HTTP responses. The two reports document what I could verify, the business impact of each finding and how I would check the fixes.

## Assessment reports

| Full report | Where to start | Quick read |
| --- | --- | --- |
| **[Android application · 17 pages](reports/android-assessment.pdf)** | Risk register p. 3 · Findings pp. 5–7 · Permissions p. 10 · Roadmap p. 17 | [1-page summary](reports/android-security-review.pdf) |
| **[Website and chatbot · 21 pages](reports/web-assessment.pdf)** | Risk register p. 5 · HTTP evidence p. 8 · Findings pp. 10–13 · Roadmap p. 20 | [1-page summary](reports/web-security-review.pdf) |

![Seven validated findings. Android had one High and two Medium. Web had three Medium and one Low/Medium.](assets/findings.svg)

## Evidence from the assessments

### Android · Where did the verification code go?

In JADX, I followed the SMS message from the receiver to two debug logging calls. **Line 90** reads the message. **Lines 94 and 95** pass the same string to the logger, even though the second label describes an extracted code.

[![JADX excerpt showing the message read and both debug calls on lines 90 to 95](assets/evidence/logging-excerpt.png)](assets/evidence/logging-excerpt.png)

Device logs confirmed the receiver started. I did not observe a live one-time password in those logs. I recommended removing both calls and checking release logs and diagnostic reports with a synthetic code.

<details>
<summary><strong>Android App Links</strong> · DNS and device verification results</summary>

The Android verification output showed state <code>1024</code> for multiple domains. One host also failed DNS resolution. This supported the App Links finding. The test did not demonstrate interception of a sensitive link.

![Android domain verification states and DNS failure with identifying fields removed](assets/evidence/android-links.png)

See F-02 on pages 6–7 of the Android report.

</details>

<details>
<summary><strong>Android permissions</strong> · Android Studio and MobSF screenshots</summary>

The merged manifest showed which permissions the application declared. I compared that list with MobSF’s classification of permissions that require special scrutiny.

![Android Studio merged manifest with declared permissions](assets/evidence/android-manifest.png)

![MobSF classifications for microphone, camera, phone state and Bluetooth permissions](assets/evidence/android-permissions.png)

I kept this as an observation. A declaration alone cannot establish whether a feature requests permission at runtime, whether the user grants it or whether an embedded component can use it.

See M-08 on pages 10–11 of the Android report.

</details>

### Web · What did the HTTP responses establish?

A persistence cookie exposed internal routing details and lacked the <code>Secure</code> flag. I recorded two findings because each requires a separate fix. An opaque value protects the routing details. The <code>Secure</code> flag restricts transmission to HTTPS. The available evidence did not show that this cookie granted access to a user account.

A different response illustrated why I kept technology identification separate from confirmed vulnerabilities.

[![HTTP response excerpt showing a Next.js cache hit](assets/evidence/http-excerpt.png)](assets/evidence/http-excerpt.png)

The cache header supported the framework identification. I still needed the deployed package inventory and configuration to assess whether a specific advisory applied. The routes I reviewed returned HTTP 401, and I did not establish an authorization bypass.

## Findings and recommended fixes

| ID | Finding | Severity | Recommended change |
| --- | --- | --- | --- |
| F-01 | Verification messages passed to debug logging | **High** | Remove sensitive logging and minimize message handling. |
| F-02 | Android App Links failed verification | Medium | Repair domain associations and remove obsolete hosts. |
| F-03 | The release manifest allowed cleartext traffic | Medium | Deny cleartext by default and review exceptions. |
| W-01 | A routing cookie disclosed backend details | Medium | Replace exposed routing data with an opaque value. |
| W-02 | A cookie lacked the Secure attribute | Medium | Require HTTPS for cookie transmission. |
| W-03 | The response lacked Content Security Policy | Medium | Test in report-only mode before enforcement. |
| W-05 | TLS 1.2 supported legacy cipher suites | Low / Medium | Retire older suites after compatibility testing. |

<details>
<summary><strong>Beyond the seven findings</strong> · 9 observations, 3 pending tests and 1 negative result</summary>

| Classification | Android | Website and chatbot |
| --- | --- | --- |
| Observations | Embedded WebViews, service configuration, permissions, telemetry and legacy cryptographic markers | Framework version, certificate lifecycle, technology fingerprints and public certificate records |
| Pending validation | Server-side throttling and phone number binding | Authenticated conversation and webhook authorization |
| Negative result | — | Manual chatbot input testing produced no confirmed security impact |

The Android review lacked complete visibility into the backend authentication requests. The web review lacked multiple authenticated identities. Those limits determined which questions stayed open.

</details>

## Methods and tools

| Review | Evidence sources |
| --- | --- |
| Android static analysis | MobSF, JADX, Apktool and the merged Android manifest |
| Runtime behavior | Android Studio emulator, physical device, ADB, logcat and Frida |
| Web and transport configuration | Qualys, Nmap, curl, Burp Suite and Wappalyzer |
| Asset inventory | Certificate Transparency records, subfinder, DNS and httpx |

---

The portfolio editions preserve the original finding IDs. Client names, system addresses, cookie values and other identifying details have been removed. Screenshots are redacted excerpts. Proposed retests describe how to verify remediation.
