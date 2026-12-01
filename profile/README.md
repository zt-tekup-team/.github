<img src="https://raw.githubusercontent.com/zt-tekup-team/zero-trust-access-platform/main/assets/social-preview.png" alt="Zero Trust Access Platform" width="100%">

We are three students from TEK-UP University who built a working Zero Trust access platform in November 2026, using only free and open-source tools on our own PCs.

Each request to an internal app passes three checks: Keycloak verifies the user with SSO and MFA, OpenZiti verifies the device's cryptographic identity, and osquery, Wazuh and OPA check that the device is healthy. When Wazuh detects one of the five attack scenarios we built (stolen password, brute force, port scan, lateral movement, firewall turned off), a response engine cuts the user's access and notifies the admin's phone within seconds.

**Project:** [zero-trust-access-platform](https://github.com/zt-tekup-team/zero-trust-access-platform) (code, report, slides, evidence and [demo video](https://github.com/zt-tekup-team/zero-trust-access-platform/releases/tag/v1.0))

| Part | Member |
|---|---|
| Identity: Keycloak, MFA, SSO for Gitea, Grafana and Wiki.js | Jesser |
| Network and policy: OpenZiti, step-ca, OPA | [Yassine Louati](https://github.com/yassine-louati) |
| Monitoring and response: osquery, Wazuh, response engine, AI advisory | [Youssef Talbi](https://github.com/youssef-talbi) |
