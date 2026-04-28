<!--
  ┌──────────────────────────────────────────────────────────────────┐
  │  If you're reading the source — yes, I comment my README too.    │
  │  Old habits from code review don't die easily.                   │
  └──────────────────────────────────────────────────────────────────┘
-->

<div align="center">

```
╔══════════════════════════════════════════════════════════════╗
║  shubham@azure:~$ ssh production                             ║
║  Authenticating via Zero Trust... (always, no exceptions)    ║
║                                                              ║
║  Welcome, Architect.                                         ║
║  Uptime: 99.9%  |  Coffee: Critical  |  Tech Debt: Nominal   ║
║                                                              ║
║  shubham@azure:~$ _                                          ║
╚══════════════════════════════════════════════════════════════╝
```

### Shubham Jiyani

**`Solution Architect · Azure Specialist · Data Security · Modernisation`**

*"Security isn't a feature. It's the tax you pay for skipping threat modelling in Sprint 1."*

&nbsp;

<a href="https://www.linkedin.com/in/shubham-jiyani/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
&nbsp;
<a href="https://github.com/sjiyani"><img src="https://img.shields.io/badge/GitHub-sjiyani-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
&nbsp;
<img src="https://komarev.com/ghpvc/?username=sjiyani&color=0078D4&style=flat-square&label=Profile+Views" alt="Profile Views"/>

</div>

---

## `$ cat /etc/shubham/whoami`

```yaml
name     : Shubham Jiyani
title    : Solution Architect
          # (the person who draws boxes and is later blamed for them)

domains  :
  - Azure Cloud Architecture     # landing zones, governance, CAF
  - Data Security & Compliance   # Zero Trust, GDPR, HIPAA, ISO 27001
  - Data Modernisation           # legacy → lakehouse, "it works in prod" TBD
  - Solution Design              # whiteboard diagrams that survive first contact with reality

philosophy: >
  The cloud is just someone else's hardware with better SLAs.
  My job is making sure you actually read those SLAs.

status   : currently_explaining_why_prod_is_not_staging
```

---

## `$ ls -la skills/`

> *These don't show in GitHub stats — they live in production instead.*

### ☁️ Cloud & Infrastructure

| Skill | Proficiency |
|---|---|
| Azure Architecture (CAF / WAF) | `████████████` Expert |
| Azure Networking (Hub-Spoke, Private Endpoints) | `████████████` Expert |
| Infrastructure as Code (Terraform / Bicep) | `██████████░░` Advanced |
| Azure Landing Zones & Governance | `██████████░░` Advanced |
| AKS / Container Apps | `████████░░░░` Proficient |

### 🔐 Data Security & Compliance

| Skill | Proficiency |
|---|---|
| Zero Trust Architecture | `████████████` Expert |
| Microsoft Purview (DLP, Sensitivity Labels) | `██████████░░` Advanced |
| Defender for Cloud / Entra ID | `██████████░░` Advanced |
| GDPR · HIPAA · ISO 27001 | `████████░░░░` Proficient |
| Threat Modelling & Blast Radius Analysis | `████████░░░░` Proficient |

### 📊 Data Modernisation

| Skill | Proficiency |
|---|---|
| Microsoft Fabric / Synapse Analytics | `██████████░░` Advanced |
| Azure Data Factory (ADF) | `██████████░░` Advanced |
| Lakehouse Architecture | `████████░░░░` Proficient |
| Real-time Streaming Pipelines | `████████░░░░` Proficient |

### 🛠️ Development

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET%20%2F%20C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Terraform-623CE4?style=flat-square&logo=terraform&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bicep-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
  <img src="https://img.shields.io/badge/REST%20%2F%20OpenAPI-009688?style=flat-square&logo=openapiinitiative&logoColor=white"/>
</p>

---

## `$ cat current_process.py`

```python
class SolutionArchitect:
    """
    Translates business requirements into Azure diagrams.
    Translates Azure diagrams into Terraform.
    Translates Terraform errors into Stack Overflow searches.
    """

    def __init__(self):
        self.coffee = float('inf')   # critical dependency
        self.tech_debt = 0           # aspirational

    def daily_loop(self):
        while self.coffee > 0:
            requirement = client.provide()            # arrives as PowerPoint slide
            architecture = self.design(requirement)   # becomes 47-box Visio diagram
            iac = self.write_terraform(architecture)  # plan looks fine

            if "terraform apply" and plan != reality:
                self.apply_again()                    # it always needs a second apply

            if client.asks("can we just use Excel?"):
                self.take_deep_breath()
                self.reschedule_meeting()

            self.deploy_to_prod()                     # what could go wrong
            self.set_alert_thresholds()               # too high, as always
            self.wait_for_3am_page()                  # it's tradition at this point
```

---

## `$ git log --oneline --philosophy`

> Things I've learned the hard way so you don't have to:

- **`a1b2c3`** `feat: Zero Trust isn't paranoia — it's engineering` · *"Trust nothing. Verify everything. Especially your own services."*
- **`d4e5f6`** `fix: The blast radius of a breach grows proportional to the laziness of the initial design`
- **`g7h8i9`** `docs: 'Just put it in the cloud' is not an architecture` · *it's a prayer*
- **`j1k2l3`** `chore: Data modernisation is 20% technology, 80% convincing people the old way was worse`
- **`m4n5o6`** `refactor: A diagram that needs explaining has already failed`
- **`p7q8r9`** `perf: Compliance is cheaper before you ship than after you breach`

---

## `$ ls -la /open-source/contributions/`

```
-rw-r--r--  data-breach-blast-radius/   github/awesome-copilot ★31.4k
            Pre-breach impact analysis skill — inventories sensitive data,
            calculates blast radius scores, estimates regulatory fines (GDPR/CCPA/HIPAA),
            and generates a hardening roadmap.
            → https://github.com/github/awesome-copilot
```

---

<div align="center">

```
╔════════════════════════════════════════════════════════════╗
║  "The best architecture is the one that works in prod.    ║
║   The second best is the one that survives first contact  ║
║   with actual users."                                     ║
║                                                           ║
║   shubham@azure:~$ logout                                 ║
╚════════════════════════════════════════════════════════════╝
```

</div>
