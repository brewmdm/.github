# BrewMDM

BrewMDM is an open-source mobile device management (MDM) server for Mac, iPhone and iPad that you run on your own infrastructure. It brings Apple device management and Homebrew package management together.

- **Enrol** organisation-owned devices with Automated Device Enrolment, and personal ones with a work account.
- **Configure** them with profiles and Declarative Device Management, and see what each device reports back.
- **Update** them by enforcing OS versions to a deadline.
- **Deliver software**: App Store apps, signed Mac packages and self-service.
- **Protect** them with recovery key escrow, compliance checks, Lost Mode and remote erase.
- **Manage Homebrew** on your Macs: inventory, signed policy, staged updates and vulnerability matching.

BrewMDM is pre-release. Check the [feature matrix](https://brewmdm.app/features/) for readiness by
platform and the [self-host release status](https://brewmdm.app/about/#self-host-release-status) before
planning a rollout. The [documentation](https://docs.brewmdm.app/) covers setup, enrolment and day-to-day use.

## Repositories

The code lives in the [m7kni](https://github.com/m7kni) organisation. Repositories are listed here as they become public.

| Repository | What it is |
| --- | --- |
| [brewmdm-control-plane](https://github.com/m7kni/brewmdm-control-plane) | The BrewMDM server and web console: Apple device management and Homebrew management |
| [brewmdm-macos-agent](https://github.com/m7kni/brewmdm-macos-agent) | The Mac agent: Homebrew inventory, signed policy and controlled package changes |
| [brewmdm-linux-agent](https://github.com/m7kni/brewmdm-linux-agent) | A read-only agent for Homebrew inventory and reporting on Linux |
| [brewmdm-agent-core](https://github.com/m7kni/brewmdm-agent-core) | The Swift package that both agents share |
| [brewmdm-protocol](https://github.com/m7kni/brewmdm-protocol) | The shared message contracts for the server and device agents, with schemas and generated bindings |
| [brewmdm-signing-service](https://github.com/m7kni/brewmdm-signing-service) | A Cloudflare Worker that signs Apple MDM push certificate requests with your own vendor certificate |
| [brewmdm-website](https://github.com/m7kni/brewmdm-website) | The source of [brewmdm.app](https://brewmdm.app/) |

BrewMDM is made by [M7KNI Ltd](https://m7kni.com/).
