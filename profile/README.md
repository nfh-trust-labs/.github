<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nfh-trust-labs/.github/main/profile/assets/banner-dark.svg">
  <img alt="Trust Labs by NFH. Open infrastructure for verifiable trust between people, organisations and AI agents." src="https://raw.githubusercontent.com/nfh-trust-labs/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://dedi.global"><img alt="DeDi: dedi.global" src="https://img.shields.io/badge/DeDi-dedi.global-1a73e8?style=for-the-badge"></a>
  <a href="https://opencred.global"><img alt="OpenCred: opencred.global" src="https://img.shields.io/badge/OpenCred-opencred.global-34a853?style=for-the-badge"></a>
  <a href="https://github.com/LF-Decentralized-Trust-labs/decentralized-directory-protocol"><img alt="DeDi is an LF Decentralized Trust lab" src="https://img.shields.io/badge/LF%20Decentralized%20Trust-lab-0b3d91?style=for-the-badge"></a>
  <a href="https://nfh.global"><img alt="By Networks for Humanity" src="https://img.shields.io/badge/by-Networks%20for%20Humanity-24292f?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#products"><b>Products</b></a> ·
  <a href="#how-it-fits-together"><b>How it fits together</b></a> ·
  <a href="#start-here"><b>Start here</b></a> ·
  <a href="#repositories"><b>Repositories</b></a> ·
  <a href="#get-help"><b>Get help</b></a>
</p>

In an AI-native world, a convincing document or an official-looking website is no longer proof. **Trust Labs** builds the trust products of [Networks for Humanity (NFH)](https://nfh.global): open tools that let anyone check who published a piece of information and whether it is still valid, with cryptography instead of a phone call or a bespoke integration.

## Products

<table>
<tr>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/nfh-trust-labs/.github/main/profile/assets/dedi-logo.svg" width="64" alt="DeDi logo">

### DeDi: Decentralized Directory

An open protocol, and a public service at **[dedi.global](https://dedi.global)**, for directories that anyone can discover and verify: public keys, membership lists, revocation and sanctions lists, company registers.

- **Publish** at [publish.dedi.global](https://publish.dedi.global), or serve signed files from your own domain
- **Explore** at [explore.dedi.global](https://explore.dedi.global)
- **Query** `api.dedi.global/dedi/lookup/{namespace}/{registry}/{record}`
- **Read the spec:** [decentralized-directory-protocol](https://github.com/LF-Decentralized-Trust-labs/decentralized-directory-protocol)

<a href="https://github.com/nfh-trust-labs/dedi-cli/releases"><img alt="dedi-cli latest release" src="https://img.shields.io/github/v/release/nfh-trust-labs/dedi-cli?label=dedi-cli&color=1a73e8"></a>

</td>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/nfh-trust-labs/.github/main/profile/assets/opencred-logo.svg" width="64" alt="OpenCred logo">

### OpenCred: Verifiable Credentials

An open-source, local-first toolkit at **[opencred.global](https://opencred.global)** for issuing and verifying [W3C Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/). Issuer private keys never leave your machine.

- **Issue** from records you already hold: qualifications, work, health, income
- **Run** the desktop app, or the Docker server `ghcr.io/nfh-trust-labs/opencred/opencred-server`
- **Verify** signatures and revocation status, with keys and lists on DeDi or your own domain
- **Read the docs:** [opencred.gitbook.io/docs](https://opencred.gitbook.io/docs)

<a href="https://github.com/nfh-trust-labs/opencred-releases/releases"><img alt="OpenCred latest release" src="https://img.shields.io/github/v/release/nfh-trust-labs/opencred-releases?label=OpenCred&color=34a853"></a> <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-d29922">

</td>
</tr>
</table>

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nfh-trust-labs/.github/main/profile/assets/flow-dark.svg">
  <img alt="An issuer signs a credential with OpenCred and gives it to the holder, who shares it with a verifier or AI agent. The issuer publishes its keys and revocation list on DeDi, and the verifier looks them up there." src="https://raw.githubusercontent.com/nfh-trust-labs/.github/main/profile/assets/flow-light.svg" width="100%">
</picture>

The source signs the record, the person keeps it, and the next service checks it. No one has to integrate with anyone else's systems. DeDi is where the keys and status lists that make the check possible are published, and the same directory serves any other public list that needs to be verifiable.

## Start here

| | I want to… | Go to |
|:-:|---|---|
| 📇 | Publish a public-key list, member list or revocation list | [publish.dedi.global](https://publish.dedi.global) |
| 🌐 | Publish signed DeDi files from my own domain | [Publishing DeDi files](https://github.com/LF-Decentralized-Trust-labs/decentralized-directory-protocol/blob/main/docs/publishing-dedi-files.md), then sign and check them with [`dedi-cli`](https://github.com/nfh-trust-labs/dedi-cli) |
| 🔎 | Look up or check a DeDi record | [explore.dedi.global](https://explore.dedi.global) |
| 🪪 | Issue or verify a credential | [OpenCred documentation](https://opencred.gitbook.io/docs) |
| 🧩 | Reuse a credential schema | [`opencred-vc-schemas`](https://github.com/nfh-trust-labs/opencred-vc-schemas) |

## Repositories

| Repository | What it is | |
|---|---|---|
| **DeDi** | | |
| [dedi-cli](https://github.com/nfh-trust-labs/dedi-cli) | Generate Ed25519 keys, sign DeDi manifests and files, and verify them locally. | ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) |
| [dedi-community](https://github.com/nfh-trust-labs/dedi-community) | Feature requests, schema proposals and discussion for DeDi.global. | |
| [nfh-trust-labs.github.io](https://github.com/nfh-trust-labs/nfh-trust-labs.github.io) | The dedi.global website. | ![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white) |
| **OpenCred** | | |
| [opencred](https://github.com/nfh-trust-labs/opencred) | The desktop app and the Docker server. | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) |
| [opencred-releases](https://github.com/nfh-trust-labs/opencred-releases) | Installers for macOS and Linux, with SHA-256 checksums. | |
| [opencred-vc-schemas](https://github.com/nfh-trust-labs/opencred-vc-schemas) | JSON Schemas for the credentials OpenCred issues, plus pinned references to DIF, 1EdTech and W3C CCG schemas. | ![JSON Schema](https://img.shields.io/badge/JSON%20Schema-000000?logo=json&logoColor=white) |
| [opencred-website](https://github.com/nfh-trust-labs/opencred-website) | The OpenCred website. | ![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white) |

## Get help

| For | Where |
|---|---|
| Using DeDi.global: sign-in, publishing, domain verification, lookups | [Open an issue in fabric-support](https://github.com/Networks-for-Humanity/fabric-support/issues/new/choose). The Support button on publish.dedi.global leads there too. |
| Ideas for DeDi: features, new schemas | [dedi-community issues](https://github.com/nfh-trust-labs/dedi-community/issues) |
| OpenCred bugs and feature requests | [opencred-releases issues](https://github.com/nfh-trust-labs/opencred-releases/issues) |

---

<p align="center">
  <sub>Trust Labs is part of <a href="https://nfh.global">Networks for Humanity</a>. The DeDi protocol is a lab under <a href="https://www.lfdecentralizedtrust.org/">LF Decentralized Trust</a>.</sub>
</p>
