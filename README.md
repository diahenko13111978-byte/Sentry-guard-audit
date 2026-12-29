​Sentry Guard Audit
​A fault-tolerant security gateway for Android with Zero Trust architecture and Fail-Closed policy.
​Architecture
​Input Isolation (com.sentryguard.ime): Hardened context for input processing.
​Signal Gateway (SignalProcessor): HMAC-SHA256 integrity and authenticity verification.
​Worker Node Manager: Isolated task execution and access control.
​Security
​The Fail-Closed policy ensures system lockdown upon verification failure. Contact information for vulnerability reporting is available in SECURITY.md.
