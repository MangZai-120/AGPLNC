# AGPLNC 1.0

**Network Source Sharing and No Capture License**

[License text](LICENSE) · [Adoption guide and examples](ADOPTION.md) · [Earlier drafts](#earlier-drafts)

**Version 1.0** is the first stable release. Use the custom identifier
`LicenseRef-AGPLNC-1.0` and include the [versioned license text](https://github.com/MangZai-120/AGPLNC/blob/v1.0/LICENSE)
with your project. Version 1.0 preserves the terms of Draft 3. Projects
using a draft must adopt the release separately.

You can sell software and charge for hosting under AGPLNC. If you distribute
a copy, give recipients the source for that version. If you run a modified
version over a network, give its users free access to the source of the
version they actually use, even if someone else made the changes.

**NC means No Capture.** Section 5 looks at two facts together. Did a group
train or commission a general-purpose or foundation AI model using public
third-party work? Did it also restrict lawful research for the public while
keeping privileged access unrestricted, or reserve frontier capabilities
for selected outsiders? Section 6 sets out exceptions. Ordinary commercial
use, public pricing and usage quotas alone do not trigger exclusion.

## Using the software

| Activity | What to do | Sections |
| --- | --- | --- |
| Make private changes | You can keep them private if you neither distribute copies nor let others interact remotely with the modified version. | 3–4 |
| Ship a binary | Include the license and notices, identify changes and dates, and bundle matching source or provide a free download. | 1, 3 |
| Host a modified service | Show users a working source link or announce a source command. Update it with each deployment. | 4 |
| Serve a mixed audience | A common source link is allowed even if an excluded user follows it. A custom export for that party falls outside this exception. | 4, 7(d) |
| Redistribute training material | Preserve notices, identify covered parts and pass on the applicable terms. Training alone creates no obligation to publish weights. | 7(a)–(c) |
| Use a hosted AI assistant | Check how the provider handles session copies, logs, evaluation and training before relying on the independent-user exception. | 7(e) |

## How the terms apply

- **Anonymous downloads.** Section 3 lets you avoid tracking recipients.
  If you rely on a link, keep it working for three years after you stop
  both offering and distributing that version without bundled source.
  Direct delivery to all eligible recipients can shorten this period.
- **Source outages.** If a working download unexpectedly fails, Section
  8(d) lets you continue distribution and hosting for up to 72 hours
  during repairs. Act promptly and make up the lost time. This rule
  cannot excuse a missing source offer at launch.
- **Evidence of selective access.** Section 5 gives two ways to establish
  frontier performance. An auditable evaluation can support a comparison
  even when the public cannot test a restricted model directly.
- **AI sessions.** The Section 7(e) exception ends when the session closes,
  after two hours without a substantive user instruction or at 24 hours
  total, whichever comes first. Automated activity cannot extend it.

## Status and scope

AGPLNC is an independent **source-available** license. The exclusions conflict with
[section 5 of the Open Source Definition](https://opensource.org/osd).
AGPLNC has no OSI approval or GNU endorsement. The [license text](LICENSE)
governs over this summary and the adoption guide.

The design draws on the network source provision of the
[GNU AGPL v3](https://opensource.org/license/agpl-3.0) and the conduct
rules in [MITNC 1.1 by The Shop](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE).
Each license stands on its own. Do not append these exclusions to GNU
AGPL code or assume compatibility. Check contributor permissions and
dependency terms before adoption.

## Earlier drafts

Earlier grants remain in effect on their own terms.

- [Draft 3 license](versions/1.0-draft.3/LICENSE) · [Original adoption guide](https://github.com/MangZai-120/AGPLNC/blob/93c7ca9c09a1cdeb66fe2d94f8ea9e5361aab0b2/ADOPTION.md)
- [Draft 2 license](versions/1.0-draft.2/LICENSE) · [Original adoption guide](https://github.com/MangZai-120/AGPLNC/blob/6f48162790c3682bf74167b37932934f34d98793/ADOPTION.md)
- [Draft 1 license](versions/1.0-draft.1/LICENSE) · [Original adoption guide](https://github.com/MangZai-120/AGPLNC/blob/7d91bf9ee1d05e8ed62d8facc41e35abc9ec3a6f/ADOPTION.md)

## Questions and feedback

Please [open an issue](https://github.com/MangZai-120/AGPLNC/issues)
with the section number, a concrete scenario and the result you expect.
Examples involving source availability, session limits and model
comparisons are especially welcome.

Maintained by Jack “Pilot” Cooper.
