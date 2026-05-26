# IAM API Bible 📖

> **The Definitive API Reference for Identity & Access Management Professionals**

A production-focused reference covering **150+ endpoints** across the four most widely deployed IAM platforms — Microsoft Entra ID, Okta, Auth0, and Keycloak.

Built for IAM engineers, cloud security professionals, and DevOps teams who are tired of Googling endpoints mid-incident.

---

## 📥 Download

**[⬇ Download IAM_API_Bible_v2.pdf](./IAM_API_Bible_v2.pdf)**

25 pages · Free · No signup required

---

## 📋 What's Inside — 12 Chapters

| # | Chapter | What it covers |
|---|---------|----------------|
| 01 | **Auth & Token Management** | OAuth flows, client credentials, CLI auth |
| 02 | **User Lifecycle** | Create, update, disable, delete across all 4 platforms |
| 03 | **Group & Directory** | Groups, memberships, dynamic rules, org sync |
| 04 | **Role & Policy Management** | RBAC, role assignments, custom roles, PIM |
| 05 | **MFA & Conditional Access** | Factor enrollment, CA policies, Guardian |
| 06 | **Application / Client Management** | App registrations, clients, grants, secrets |
| 07 | **Audit, Logs & Monitoring** | Sign-ins, risk detections, SIEM guidance |
| 08 | **Session Management** | Revoke, inspect, incident containment |
| 09 | **Identity Governance** | Access packages, reviews, lifecycle workflows |
| 10 | **SCIM 2.0 Provisioning** | Cross-platform automated user lifecycle |
| 11 | **Real-World Recipes** | 6 copy-paste Python + cURL production scripts |
| 12 | **2026 Deprecation Watch** | EOL dates, migration code, action items |

---

## 🔍 Platforms Covered

| Platform | Coverage |
|----------|----------|
| **Microsoft Entra ID** | Graph API — users, groups, roles, MFA, CA policies, audit logs, identity governance |
| **Okta** | Users, groups, apps, factors, sessions, system log, group rules, OIE policies |
| **Auth0** | Management API v2, Authentication API, RBAC, organizations, actions migration |
| **Keycloak** | Admin REST API, realms, clients, tokens, events, organizations (26.x+) |
| **SCIM 2.0** | RFC 7643/7644 — cross-platform provisioning and deprovisioning |

---

## ⚡ Quick Preview — Sample Endpoints

```bash
# Microsoft Entra ID — Get all risky users
GET https://graph.microsoft.com/v1.0/identityProtection/riskyUsers

# Okta — Deactivate user
POST /api/v1/users/{userId}/lifecycle/deactivate

# Auth0 — Assign role to user
POST /api/v2/users/{id}/roles

# Keycloak — Kill all user sessions
POST /admin/realms/{realm}/users/{id}/logout

# SCIM — Disable user across any platform
PATCH /scim/v2/Users/{id}
Body: {"Operations": [{"op": "replace", "path": "active", "value": false}]}
```

---

## 🧪 Real-World Recipes Included

```python
# Recipe 3 — Contain a compromised user (Okta) — 4 API calls
UID = 'okta-user-id'

# 1. Kill all sessions
requests.delete(f'{BASE_URL}/users/{UID}/sessions', headers=headers)

# 2. Remove all MFA factors
for f in requests.get(f'{BASE_URL}/users/{UID}/factors', headers=headers).json():
    requests.delete(f'{BASE_URL}/users/{UID}/factors/{f["id"]}', headers=headers)

# 3. Suspend account
requests.post(f'{BASE_URL}/users/{UID}/lifecycle/suspend', headers=headers)

# 4. Trigger password reset
requests.post(f'{BASE_URL}/users/{UID}/lifecycle/resetPassword', headers=headers)
```

All 6 recipes are production-ready and copy-paste ready.

---

## ⚠️ 2026 Deprecation Watch

Critical EOL alerts included in the PDF — don't get caught off guard:

| Platform | Deprecated | EOL Date | Risk |
|----------|-----------|----------|------|
| Auth0 | Legacy Rules & Hooks | **Nov 18, 2026** | 🔴 CRITICAL |
| Auth0 | enabled_clients in Connections API | **Jul 13, 2026** | 🔴 HIGH |
| Entra ID | Graph /security/alerts (v1.0) | **Apr 10, 2026** | 🟠 HIGH |
| Okta | SSWS static API tokens | 2026 TBC | 🟡 MEDIUM |
| Okta | Classic Engine policies | 2026 TBC | 🟠 HIGH |

Migration code included for every item above.

---

## 📦 What's in This Repo

```
iam-api-bible/
├── README.md
└── IAM_API_Bible_v2.pdf     # The full reference — download and keep
```

---

## 🛠️ Tech Stack Referenced

`Microsoft Graph API` `Okta REST API` `Auth0 Management API v2` `Keycloak Admin REST API`
`SCIM 2.0` `OAuth 2.0` `OIDC` `JWT` `Zero Trust` `Python` `cURL` `Azure CLI` `kcadm.sh`

---

## 🗺️ Roadmap

- [ ] v3 — Add Ping Identity + CyberArk endpoints
- [ ] Postman Collection — all endpoints importable in one click
- [ ] n8n automation workflows for IAM operations
- [ ] Terraform + Pulumi IAM-as-code examples

---

## 👤 About

Built by **Nikunj Adatiya** — DevOps & IAM Engineer based in Amravati, India.

Specialising in Okta · Keycloak · GCP IAM · n8n Automation · Zero Trust architecture.

- 🔗 LinkedIn: [linkedin.com/in/nikunj-adatiya](https://www.linkedin.com/in/nikunj-a-3a5bb72ab/)
- 🛒 More resources: [niismfe.gumroad.com](https://niismfe.gumroad.com)

---

## 🤝 Contributing

Found an error? Know an endpoint that should be here?

Open an issue or submit a PR. IAM moves fast — community contributions keep this current.

---

## ⭐ If this saved you time

Give it a star — it helps other IAM engineers find it.

And if you want the **DevOps Command Bible** (300+ Linux, Docker, Kubernetes, AWS commands):
👉 [niismfe.gumroad.com/l/devops-command-bible](https://niismfe.gumroad.com/l/devops-command-bible)

---

## 📄 License

Free to use, share, and reference. Please credit the source if you repost.

---

<p align="center">
  <strong>Made with 🔐 for the IAM community</strong><br/>
  <em>Microsoft Entra ID · Okta · Auth0 · Keycloak · SCIM 2.0</em>
</p>
