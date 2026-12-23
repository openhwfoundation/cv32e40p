# Contributing
New motivated Contributors are always welcome.
If you are new to open-source projects, please have a look at the Eclipse Foundation's [How To Contribute](https://www.eclipse.org/contribute/) page.

**Please note** that the CV32E40P, CV32E40X and CV32E40S will be integrated into single Eclipse project to be called [CVE4](https://github.com/openhwfoundation/programs/tree/master/Project-Descriptions-and-Plans/CVE4) in early 2027, and this will have a material impact on how (or whether) new Issues and Pull-Requests for this repository are handled.

Contributors are encouraged, but not required to be a [member](https://openhwfoundation.org/membership/become-a-member/) of the OpenHW Foundation.

Start by having a look at the **README**, and review open [Issues](https://github.com/openhwgroup/cv32e40p/issues) with a "Good First Issue" label.
Please note that the CV32E40P is stable and well verified and in general we will not accept a PR that is
[not backward compatible](https://docs.openhwgroup.org/projects/cv32e40p-user-manual/en/cv32e40p_v1.8.3/core_versions.html#non-backward-compatibility) with earlier releases.

## Contributor Agreement
OpenHW is part of the [Eclipse Foundation](https://www.eclipse.org/) and all contributors must be covered by the terms of the
[Eclipse Contributor Agreement](https://www.eclipse.org/legal/ECA.php) (for individuals) **or** the
[Eclipse Member Committer and Contributor Agreement](https://www.eclipse.org/legal/committer_process/EclipseMemberCommitterAgreement.pdf) (for employees of Member companies).
The ECA/MCCA provides a legal framework for a Contributor's technical contributions to the OpenHW Foundation,
including provisions for grant of copyright license and a Developer Certificate of Origin on contributions merged into OpenHW Foundation repositories.

## Licensing
CV32E40P is an open source project, using permissive licensing, and we accept most well known permissive licenses.
The default license for this repository is [Solderpad v0.51](https://solderpad.org/licenses/SHL-0.51/),
and our preferred license for new contributions is [Solderpad v2.1](https://solderpad.org/licenses/SHL-2.1/).
If you are submitting a new file that does not yet have a copyright header, _and your are legally able to do so_, please add an [SPDX](https://spdx.dev/) header.  The example below assigns a Solderpad-2.1 license to your contribution - if you do not wish to use that license or version, we will accept most permissive licenses.

```
// Copyright (c) <year> <organization>
// SPDX-License-Identifier: Apache-2.0 WITH SHL-2.1
```
In the above header, "organization" should either be your employer, your institution or yourself:
- If you are being paid to make a contribution on behalf of an employer, then the copyright will be held by your employer.
- If an educational institution is supporting your contribution (for example, by providing access to computer and/or tools), then the copyright should be assigned to your educational institution.
- Otherwise, you may assign the copyright to yourself.  You may use your full name or email address as you see fit.

## Adding/Updating Copyright and License Headers

Although the repository includes a [LICENSE](https://github.com/openhwfoundation/cv32e40p/blob/master/LICENSE) file,
it is essential to include appropriate copyright and license headers in individual files, as they can be copied and used outside of the repository context.

When contributing, please adhere to these rules:
- **Add headers**: Include a copyright and license header in all new files, as well as in updated files that currently lack one.
- **Do not alter licenses**: Do not change an existing license in files (for instance, Solderpad to another license) or a license version (for instance, Solderpad 0.51 to 2.1).
- **Preserve copyright history**: Do not remove or replace existing copyright owners.
- You may add additional copyright owners (typically your organization) when you contribute significant changes, such as a major feature or a substantial performance increase.
- In the copyright line, specify the year when the copyright was added with the `20xx` format. Do not update this year for subsequent modifications.
- You are encouraged to use the [SPDX](https://spdx.dev/) header (see below).

In the example below, the first two lines add a new copyright and updated license to an existing copyright and license:

```
// Copyright (c) <year> <organization>
// SPDX-License-Identifier: Apache-2.0 WITH SHL-2.1
// Copyright 2018 ETH Zurich and University of Bologna.
// Copyright and related rights are licensed under the Solderpad Hardware
// License, Version 0.51 (the "License"); you may not use this file except in
// compliance with the License.
// ...remainder of original license header from ETHZ and UniBo.
```
Detailed information about intellectual property and headers can be found in the [Eclipse Foundation Project Handbook](https://www.eclipse.org/projects/handbook/#ip-copyright-headers).

If you have questions about licenses and headers, get in touch with the project team!

### Bug fixing

Bug fixes are always welcome. You can open a GitHub issue.
Better: in addition to the issue, solve the bug and create a pull request.
Ideally, your pull request will include a testcase that illustrates the bug.

### Use of AI

We understand that some developers are assisted by large language models to help write code.
However, AI-generated code shall always be reviewed and endorsed **by the human contributor** before submitting the pull request.
The review by the human contributor shall be as thorough as if they had written the code themselves. Notably the human contributor shall understand and explain all generated code and assess the relevance of comments.

Contributions through code/documentation (pull requests) or feedback (issues) are highly appreciated, but keep in mind that each contribution has a cost for the project, as reviewers will spend time discussing the contributions.
For more information on this topic, see the:
- [Eclipse Foundation's Generative Artificial Intelligence Usage Guidelines for Eclipse Committers](https://www.eclipse.org/projects/handbook/#ai)
- [LLVM Project's AI Tool Policy](https://llvm.org/docs/AIToolPolicy.html#extractive-contributions)

Note that **automated pull requests, directly generated by large language models or AI coding assistants, are not permitted in this repository**.
Such contributions will be closed without review.

## The Mechanics

1. From GitHub: [fork](https://help.github.com/articles/fork-a-repo/) the [cv32e40p](https://github.com/openhwgroup/cv32e40p) repository
2. Clone repository: `git clone https://github.com/[your_github_username]/cv32e40p`
3. Create your feature branch: `git checkout -b <my_branch>.`<br> Please uniquify your branch name.  See the [Git Cheats](https://github.com/openhwgroup/core-v-verif/blob/master/GitCheats.md)
for a useful nominclature.
4. Make your edits...
5. Commit your changes: `git commit -m 'Add some feature' -s`<br>Note: **-s**, is optional.
6. Push feature branch: `git push origin <my_branch>`
7. From GitHub: submit a pull request
