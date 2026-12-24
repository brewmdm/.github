# BrewMDM

BrewMDM is an open-source MDM for Mac, iPhone and iPad that you run on your own infrastructure.

- **Enrol** organisation-owned devices with Automated Device Enrolment, and personal ones with a work account.
- **Configure** them with profiles and Declarative Device Management, and see what each device reports back.
- **Update** them by enforcing OS versions to a deadline.
- **Deliver software**: App Store apps, signed Mac packages and self-service.
- **Protect** them with recovery key escrow, compliance checks, Lost Mode and remote erase.
- **Manage Homebrew** on your Macs: inventory, signed policy, staged updates and vulnerability matching.

BrewMDM is pre-release. There is no public self-host download yet. See [brewmdm.app](https://brewmdm.app/) for
[what it does today](https://brewmdm.app/features/) and what is not ready.

## Repositories

The code lives in the [m7kni](https://github.com/m7kni) organisation. Repositories are listed here as they become public.

| Repository | What it is |
| --- | --- |
| [brewmdm-control-plane](https://github.com/m7kni/brewmdm-control-plane) | The BrewMDM server and web console: Apple device management and Homebrew management |
| [brewmdm-macos-agent](https://github.com/m7kni/brewmdm-macos-agent) | The Mac agent: Homebrew inventory, signed policy and controlled package changes |
| [brewmdm-linux-agent](https://github.com/m7kni/brewmdm-linux-agent) | A read-only agent that reports Homebrew packages on Linux |
| [brewmdm-agent-core](https://github.com/m7kni/brewmdm-agent-core) | The Swift package that both agents share |
| [brewmdm-protocol](https://github.com/m7kni/brewmdm-protocol) | The versioned message contract between the BrewMDM server and its Mac agent |
| [brewmdm-signing-service](https://github.com/m7kni/brewmdm-signing-service) | A Cloudflare Worker that signs Apple MDM push certificate requests with your own vendor certificate |
| [brewmdm-website](https://github.com/m7kni/brewmdm-website) | The source of [brewmdm.app](https://brewmdm.app/) |

BrewMDM is made by [M7KNI Ltd](https://m7kni.com/).
