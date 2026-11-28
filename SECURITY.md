# Security Policy

## Supported versions

Only the latest release of Cablebay gets security fixes. Please update to the newest version from the [Releases page](https://github.com/nimasarabi/Cablebay/releases) before reporting.

| Version | Supported |
|---|---|
| 1.2 (latest) | ✅ |
| Older | ❌ |

## Reporting a vulnerability

Please **don't open a public issue** for security problems.

Instead, report it privately through GitHub: go to the repository's **Security** tab and click **Report a vulnerability**. Only I can see these reports.

Helpful things to include:

- What the problem is and what someone could do with it
- Steps to reproduce it
- Your macOS version and Cablebay version

Cablebay is a one-person project, so I can't promise a fixed timeline, but I'll reply as soon as I can and credit you in the release notes if you'd like.

## Scope

Things that are especially worth reporting:

- The **Mixer Stream** audio driver (`Driver/MixerStream.c`), which runs inside macOS's audio system
- The driver **installer and uninstaller**, which ask for an administrator password
- Anything that captures or sends audio somewhere it shouldn't

Cablebay doesn't collect data or connect to the internet.
