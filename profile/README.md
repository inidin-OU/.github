# inidin OÜ

**Open-source learning software for organisations, educators and independent learners.**

We develop **Academy**, a learning platform that brings courses, live teaching, practical exercises and AI-assisted learning together. Organisations can run their own installation, choose their AI providers and manage learning under their own identity.

[Explore the portal](https://github.com/inidin-OU/academy-portal) · [Read the documentation](https://github.com/inidin-OU/academy-portal/blob/main/docs/README.md) · [About inidin](https://www.i3-innovation.com/en) · [Get help](https://github.com/inidin-OU/.github/blob/main/SUPPORT.md)

## What you can build with Academy

- **Education and training:** publish courses, teach live classes, assess progress and issue certificates.
- **Workplace learning:** organise required training, recurring assignments and completion records.
- **Practical learning:** give learners isolated coding environments alongside their courses.
- **AI-assisted learning:** connect your organisation's providers for mentoring, learning support and course creation.
- **Your own learning service:** configure the installation's name, infrastructure, integrations and provider accounts.

The [feature guide](https://github.com/inidin-OU/academy-portal/blob/main/docs/features.md) explains the platform in detail. The [future features and known limits](https://github.com/inidin-OU/academy-portal/blob/main/docs/future-features.md) distinguish current capabilities from planned work.

## Our projects

| Project | Role in an installation | Public availability |
| --- | --- | --- |
| [**Academy Portal**](https://github.com/inidin-OU/academy-portal) | Learning experience, API, background services and documentation | Source available · public beta |
| [**Academy Admin**](https://github.com/inidin-OU/academy-admin) | Operations, support, content, AI configuration and finance | Source available · public beta |
| [**Academy Lab Node**](https://github.com/inidin-OU/academy-lab-node) | Isolated execution of learners' code and interactive lab sessions | Source available · public beta |
| [**Learning Companion**](https://github.com/inidin-OU/academy-learning-companion) | Companion app focused on local learning data and on-device AI | Project overview · application code not yet published |

### Academy Portal

The portal is the main application for learners, trainers and organisation administrators. It combines self-paced courses, live sessions, assessments and training records with AI assistance. It also provides the API, integrations and documentation that connect an installation to other systems.

Start here to evaluate the platform, understand its features or contribute to the learning experience.

[Features](https://github.com/inidin-OU/academy-portal/blob/main/docs/features.md) · [Architecture](https://github.com/inidin-OU/academy-portal/blob/main/docs/architecture.md) · [Local development](https://github.com/inidin-OU/academy-portal/blob/main/docs/development.md)

### Academy Admin

The admin console is for the team running an entire installation. It brings operations, support, course production, AI providers, finance and team roles into a separate application. Its sign-in and sessions are separate from the learner-facing portal; the applications coordinate through the database and platform jobs.

Start here if you will operate Academy or contribute to its management tools.

[Platform handbook](https://github.com/inidin-OU/academy-admin/blob/main/docs/handbooks/platform/README.md) · [Installation](https://github.com/inidin-OU/academy-admin/blob/main/docs/install.md)

### Academy Lab Node

Lab nodes run coding exercises and interactive sessions for the portal. Each run uses its own container under gVisor. Learner containers have no general network access; supported model requests use a controlled bridge through the portal. Nodes can connect over a private network or a WireGuard tunnel.

Start here to add practical programming environments to an existing installation.

[Installation and development](https://github.com/inidin-OU/academy-lab-node#readme) · [Connect a lab node](https://github.com/inidin-OU/academy-portal/blob/main/docs/operate/lab-nodes.md)

### Learning Companion

The companion project focuses on personal learning with local data and on-device AI, connected to an operator's Academy installation. Android, Windows and Linux are the target platforms described in the platform documentation.

The public repository currently contains the project overview and licence. Application code will be published separately when its release is approved; it is not yet a public app download or buildable source release.

[Project overview and availability](https://github.com/inidin-OU/academy-learning-companion#readme) · [Portal integration](https://github.com/inidin-OU/academy-portal/blob/main/docs/learning-app.md)

## How the projects work together

```mermaid
flowchart LR
  People["Learners and educators"] --> Portal["Academy Portal"]
  Portal --> Database[("Database")]
  Team["Platform team"] --> Admin["Academy Admin"]
  Admin -->|"Own schemas and platform jobs"| Database
  Portal -->|"Lab runs and sessions"| Lab["Academy Lab Node"]
  Companion["Learning Companion<br/>Application code not yet public"] -.->|"Client integration"| Portal
```

The portal and admin console have separate authentication. Lab nodes supply execution environments, while the companion is a client of the portal. The [project architecture and contribution flow](https://github.com/inidin-OU/academy-portal/blob/main/docs/open-source.md) explain the boundaries and how public contributions reach the source repositories.

## Get started

| Your goal | Start here |
| --- | --- |
| Evaluate Academy | [Feature guide](https://github.com/inidin-OU/academy-portal/blob/main/docs/features.md) |
| Use an installation | Ask its operator for the address and an account |
| Host your own platform | [Admin installation](https://github.com/inidin-OU/academy-admin/blob/main/docs/install.md) and [portal installation](https://github.com/inidin-OU/academy-portal/blob/main/docs/install.md); follow the order for your deployment mode |
| Build an integration | [Developer quickstart](https://github.com/inidin-OU/academy-portal/blob/main/docs/developers/quickstart.md) |
| Contribute | Read the target repository's contribution guide; [start with the portal](https://github.com/inidin-OU/academy-portal/blob/main/CONTRIBUTING.md) |

Each operator supplies their own identity, infrastructure, provider accounts, policies and prices. The public source includes no hosted operator configuration; offers remain unpublished until configured.

## Contribute and get help

Bug reports, documentation improvements, fixes and translations are welcome. Use the relevant repository's issue tracker for reproducible software defects and discuss larger changes before implementing them. Code contributions follow the repository's contribution guide and Developer Certificate of Origin sign-off.

For account access, billing or data questions, contact your installation's operator. For software questions and private reporting routes, see [Getting help](https://github.com/inidin-OU/.github/blob/main/SUPPORT.md) and our [Code of conduct](https://github.com/inidin-OU/.github/blob/main/CODE_OF_CONDUCT.md).

The Academy projects use **AGPL-3.0-only**, with component-specific exceptions documented in their repositories. Check each repository's licence for details.
