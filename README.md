# Project Analyzer

Project Analyzer is a planned native iPad app for running Python analysis jobs locally and exchanging jobs and results with ChatGPT through a secure internet relay.

## Goals

- Build a native iPadOS app distributed as an IPA.
- Embed standard CPython (not Pyodide).
- Execute analysis jobs on the iPad itself.
- Send jobs to the iPad and return results through an authenticated relay.
- Keep the project open source and minimize ongoing costs.

## Planned architecture

1. **iPad app:** Native Swift app with an embedded CPython runtime.
2. **Local execution:** A job queue runs approved analysis tasks on the iPad.
3. **Relay:** A separately hosted, authenticated service passes jobs and results between ChatGPT and the iPad.
4. **Build pipeline:** Automated iOS builds and release artifacts, subject to signing and runner limitations.

## Platform limitations

- iPadOS can suspend background apps. Continuous 24/7 execution is not guaranteed.
- JIT availability depends on the device, installation method, and runtime environment; it is not guaranteed by this project.
- A local loopback VPN does not, by itself, make an iPad service reachable from ChatGPT over the internet.
- Building and signing an IPA requires a valid Apple signing setup. Cloud builds do not remove that requirement.
- Embedded CPython and its native extensions must be tested on a real iPad before compatibility is claimed.

## Security

Never commit API keys, passwords, access tokens, signing certificates, private keys, provisioning profiles, or personal data. Store secrets outside the repository, such as in local ignored configuration or repository Actions secrets.

The relay must authenticate clients, validate incoming jobs, and avoid exposing arbitrary device access. The app should only execute explicitly supported analysis tasks.

## Development status

Repository setup stage. No working IPA, embedded interpreter, or end-to-end relay has been released yet.
