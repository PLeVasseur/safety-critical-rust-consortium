---
sidebar_position: 3
title: Standards Library
---

# Standards Library

The [Rust Foundation](https://rustfoundation.org/) bought the standards listed below for the Safety-Critical Rust Consortium. They are stored on a Google Drive owned by the Foundation so consortium members can refer to them for active consortium work (such as coding guidelines, tooling, gap analyses, and liaison activities).

## Access

1. **Be a consortium member:** Access is limited to current members working on consortium activities. Not a member yet? See [how to join the consortium](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium#consortium-membership) before requesting access.
2. **Submit a request:** [Open a Standards Library access request](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/issues/new?template=standards_access.yml) and tell us what consortium work you need the standards for. You can pick industry bundles, individual one-off standards, or a mix (for example, Automotive plus DO-330), and optionally narrow multi-part standards (ISO 26262 or IEC 61508 CMV) to specific parts.
3. **Review and sharing:** A consortium standards administrator (currently [PLeVasseur](https://github.com/PLeVasseur) or [alexandruradovici](https://github.com/alexandruradovici)) will review your request, reply on your issue, and arrange sharing for the standards approved for your work.

### Usage terms

These terms reflect publisher license restrictions and consortium access policy:

- Access is **read-only in your browser**. Downloading, printing, taking screenshots, screen-sharing, reproducing verbatim text or tables, and redistributing are not allowed.
- Do not upload, paste, or expose standards content to **AI or LLM tools** (including browser AI assistants or extensions).
- Citing clause numbers and writing original analyses, mappings, or guidelines in your own words is permitted.
- Use the standards only for Safety-Critical Rust Consortium work and respect all applicable copyright and license terms. Access is subject to periodic review and will be removed when the approved work ends or when you are no longer a member; notify a consortium standards administrator if either changes.

### Google Drive account & privacy

You will need an email address that can sign in to Google Drive (a Google Workspace address, Gmail, or a Google account created with your existing work email).

:::note

GitHub issues are public, so all responses you enter in an issue (including name, organization, membership verification, consortium work description, and email if provided) will be visible to everyone — avoid private or confidential details. See our [Privacy Policy](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/PRIVACY.md). If you prefer not to post your Google Drive email publicly, leave the email field blank in the form and email your address (with a link to your issue) to `safety-critical-rust-consortium-contact [at] rustfoundation [dot] org`. You can also submit your entire request privately to that address — include your name, organization, membership verification, the standards you need and why, your Google Drive email, and a statement that you accept the usage terms above.

:::

## Available Standards

Each section below corresponds to a bundle or single-standard option in the request form.

### Cross-domain (Rust)

| Standard | Description | Publisher page |
| --- | --- | --- |
| SAE JA1020 (2026-03) | Safety and cybersecurity recommendations for the use of the Rust language in critical systems (cross-domain, including ISO 26262 and DO-178C / DO-332) | [SAE](https://www.sae.org/standards/ja1020_202603-safety-cybersecurity-recommendations-use-rust-language-critical-systems) |

### Automotive

| Standard | Description | Publisher page |
| --- | --- | --- |
| ISO 26262:2018 (Parts 1–10) | Road vehicles: functional safety (main automotive standard) | [ISO](https://www.iso.org/publication/PUB200262.html) |

### Aerospace

| Standard | Description | Publisher page |
| --- | --- | --- |
| DO-178C | Software considerations in airborne systems and equipment certification (main aerospace standard) | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcmqEAC) |
| DO-178C Errata | Errata for DO-178C | [RTCA](https://my.rtca.org/productdetails?id=a1B1R00000Lr0WqUAJ) |
| DO-248C | Supporting information for DO-178C and DO-278A | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcjlEAC) |
| DO-330 | Software tool qualification considerations | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcfkEAC) |
| DO-331 | Model-based development and verification supplement | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcfiEAC) |
| DO-332 | Object-oriented technology and related techniques supplement (incl. memory management) | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcfgEAC) |
| DO-333 | Formal methods supplement | [RTCA](https://my.rtca.org/productdetails?id=a1B36000001IcfeEAC) |

### Industrial (generic functional safety)

| Standard | Description | Publisher page |
| --- | --- | --- |
| IEC 61508:2010 CMV | Commented version of IEC 61508 Parts 1–7 | [IEC](https://webstore.iec.ch/en/publication/22273) |
| IEC TS 61508-3-1:2016 | Reuse of pre-existing software elements to implement all or part of a safety function | [IEC](https://webstore.iec.ch/en/publication/25410) |
| IEC TS 61508-3-2:2024 | Mathematical and logical techniques for establishing exact properties of software and its documentation | [IEC](https://webstore.iec.ch/en/publication/62902) |
| IEC TR 61508-3-3:2025 | Object-oriented software in safety-related systems | [IEC](https://webstore.iec.ch/en/publication/99554) |

### Medical

| Standard | Description | Publisher page |
| --- | --- | --- |
| IEC 62304:2006 | Medical device software: software life cycle processes (main medical standard) | [IEC](https://webstore.iec.ch/en/publication/6792) |
| IEC 62304:2006/AMD1:2015 | Amendment 1 to IEC 62304 | [IEC](https://webstore.iec.ch/en/publication/22790) |

### Railway

| Standard | Description | Publisher page |
| --- | --- | --- |
| BS EN 50716:2023 | Railway applications: requirements for software development | [BSI](https://knowledge.bsigroup.com/products/railway-applications-requirements-for-software-development) |

## Suggesting Additional Standards

If your work in the consortium requires a standard that is not listed here, [open a blank issue](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/issues/new?template=BLANK_ISSUE) or start a discussion in the consortium's [Zulip channel](https://rust-lang.zulipchat.com/#narrow/channel/445688-safety-critical-consortium).
