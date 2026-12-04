# Contributing to the DSX AI Factory Community Repository

Thank you for your interest in contributing. This repository publishes community
articles and hosts discussions about the open-source components of the NVIDIA DSX
AI Factory, along with small code samples that accompany them. Contributions are welcome from NVIDIA employees, partners, customers,
and the wider open-source community.

## What this repository is for

This repository is for **articles and discussion**, and for small code samples that
accompany them. It is not for product source code. The components themselves live in
their own repositories in the [`dsx-ai-factory`](https://github.com/dsx-ai-factory)
organization. See [Code samples](#code-samples) for what code may be added here.

Content that belongs here:

| Type | What it looks like |
| --- | --- |
| Component release post | What shipped, the problem it solves, major updates, what is next |
| Component or technology deep dive | The problem a component solves, how it works, architecture and technical detail |
| How-to | A step-by-step technical walkthrough, including versions, prerequisites, and commands |
| Success story | A customer, partner, or contributor showcase of what they built and the outcomes achieved |
| Event announcement or recap | Summary of NVIDIA event presence, announcements, and key takeaways |
| Exploratory post | Open-source philosophy, governance updates, how NVIDIA approaches a problem |
| Contributor spotlight | Who a contributor is, what they built, and what they learned |
| Code sample | A small, self-contained example that accompanies an article (see [Code samples](#code-samples)) |

The [`communities/`](communities/README.md) directory lists the open communities for DSX AI Factory
projects and how their meetings work. To add or update a community, see
[How this page is maintained](communities/README.md#how-this-page-is-maintained).

Content that does **not** belong here: product documentation, install and user
guides, bug reports against a component, or support requests. Those belong with
the relevant component project.

## How to propose an article

1. **Open an issue or a discussion** describing the topic and audience before you
   write. This avoids two people writing the same piece.
2. **Fork the repository and open a pull request** with your article.
3. **A maintainer reviews and merges.**

Small corrections — typos, broken links, outdated version numbers — do not need a
prior issue. Open a pull request directly.

## Before you open a pull request

- Confirm nothing in your contribution is confidential, embargoed, or pre-release.
  Everything merged here becomes public. If you are unsure whether something is
  announceable, ask before opening the pull request, not after.
- Confirm you have the right to submit the content under the license that applies to it
  (CC-BY-4.0 for documentation and assets, Apache-2.0 for source code).
- Confirm any third-party material you quote or adapt is attributed, and that its
  license permits the use.
- Confirm any screenshots, logos, or images you include are cleared for public use.
- Add the standard [license and trademark footer](#trademarks-and-logos) at the bottom
  of every documentation page.
- If you add a code-only file, include the [required header](#code-samples).

## Licensing and ownership of contributions

This repository is dual-licensed (see [LICENSE](LICENSE)):

| Material | License |
| --- | --- |
| Documentation, articles, and assets (images, diagrams, and similar) | [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/) |
| Source code, including code-only files | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

**You keep the copyright in what you write.** Signing off on a contribution does not
transfer ownership of your work to NVIDIA. It certifies that you have the right to
submit the contribution and that it is offered under the license that applies to the
contributed material: CC-BY-4.0 for documentation and assets, Apache-2.0 for source
code. Anyone may then reuse it under that license, with attribution. This is what the
Developer Certificate of Origin below establishes.

If a contribution mixes material, for example an article with an embedded code sample,
each part is licensed according to the table above.

If your employer holds the copyright in work you do, make sure you have permission to
contribute it under these terms before you sign off.

## Code samples

Most contributions here are articles. Small, self-contained code samples that
accompany an article may be added alongside it. Full projects belong in their own
repository in the [`dsx-ai-factory`](https://github.com/dsx-ai-factory) organization.

- **Code-only files** (scripts, configuration, and other source files) must start with
  the NVIDIA copyright notice and the SPDX license identifier. Adjust the comment syntax
  to the language. If a file begins with a shebang (`#!`), keep the shebang on the first
  line and put the header immediately after it:

  ```
  SPDX-FileCopyrightText: Copyright (c) <year> NVIDIA CORPORATION & AFFILIATES. All rights reserved.
  SPDX-License-Identifier: Apache-2.0
  ```

  This is a header convention. It applies to every code-only file regardless of who
  wrote it, and it does not transfer ownership of your contribution to NVIDIA.
- **Jupyter notebooks** (`.ipynb`) are JSON and cannot hold comment headers. Put the same
  two lines in the notebook's first Markdown cell instead.
- **Documentation files** (Markdown articles and similar) do not need a source-code
  header. They carry the footer described in the next section.
- Code that ships in a fenced block inside an article is part of the article and does
  not need a header.

## Trademarks and logos

Every article and other documentation page must end with the following footer, as the
last element of the page. The exceptions are `CODE_OF_CONDUCT.md`, which reproduces the
Contributor Covenant text, and `SECURITY.md`; both intentionally have no footer.

> Unless otherwise noted, documentation and assets are licensed under CC-BY-4.0, and source code under Apache-2.0. Contributors retain copyright in their contributions. Trademarks and logos remain the property of their respective owners; no trademark rights are granted.

Before you open a pull request:

- Add the footer above at the bottom of your page, verbatim. Do not alter the wording.
- Do not add an NVIDIA copyright reservation to your own documentation. Copyright stays
  with the contributor or their employer, and the footer states the license that
  applies. (Code-only files are the exception; see [Code samples](#code-samples).)
- Use a logo only if you have confirmed it is cleared for public use (see the
  checklist above). The footer grants no trademark rights.

Maintainers check for the footer during review.

## Signing Off Your Work

* We require that all contributors "sign-off" on their commits. This certifies that the contribution is your original work, or you have rights to submit it under the same license, or a compatible license.

  * Any contribution which contains commits that are not Signed-Off will not be accepted.

* To sign off on a commit you simply use the `--signoff` (or `-s`) option when committing your changes:
  ```bash
  $ git commit -s -m "Add cool feature."
  ```
  This will append the following to your commit message:
  ```
  Signed-off-by: Your Name <your@email.com>
  ```

* Full text of the DCO (https://developercertificate.org/):

  ```
    Developer Certificate of Origin
    Version 1.1

    Copyright (C) 2004, 2006 The Linux Foundation and its contributors.

    Everyone is permitted to copy and distribute verbatim copies of this
    license document, but changing it is not allowed.


    Developer's Certificate of Origin 1.1

    By making a contribution to this project, I certify that:

    (a) The contribution was created in whole or in part by me and I
        have the right to submit it under the open source license
        indicated in the file; or

    (b) The contribution is based upon previous work that, to the best
        of my knowledge, is covered under an appropriate open source
        license and I have the right under that license to submit that
        work with modifications, whether created in whole or in part
        by me, under the same open source license (unless I am
        permitted to submit under a different license), as indicated
        in the file; or

    (c) The contribution was provided directly to me by some other
        person who certified (a), (b) or (c) and I have not modified
        it.

    (d) I understand and agree that this project and the contribution
        are public and that a record of the contribution (including all
        personal information I submit with it, including my sign-off) is
        maintained indefinitely and may be redistributed consistent with
        this project or the open source license(s) involved.
  ```

## Code of conduct

Participation in this repository, including its Discussions, is governed by the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Questions

Open a discussion in the
[Discussions](https://github.com/dsx-ai-factory/community/discussions) area.

---

Unless otherwise noted, documentation and assets are licensed under CC-BY-4.0, and source code under Apache-2.0. Contributors retain copyright in their contributions. Trademarks and logos remain the property of their respective owners; no trademark rights are granted.
