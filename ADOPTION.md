# Adopting AGPLNC 1.0 Draft 2

Read the [full draft](LICENSE) and get legal advice for your project
before changing its license. This guide illustrates the terms. It
cannot determine who owns a contribution or which rights apply to a
particular model, dataset or jurisdiction.

## Before release

1. Identify the files you own and the permissions you have for contributions.
   Keep independently licensed material and its notices separate. If rights
   are unclear, leave the existing license in place.
2. Copy the complete draft into your distribution. Keep the attribution for
   the license text. Use a separate project copyright line for your work.
   Pin the draft to your release. A link to a moving branch can change
   after you ship.
3. State exactly which files and revisions use the draft. Record excluded
   content such as artwork, documentation, dependencies and data.
4. Provide matching source. Build from the recipient's download in a clean
   environment and check that the instructions identify all dependencies.
   Repeat the download check after each deployment.
5. Preserve earlier grants. A [Draft 1](versions/1.0-draft.1/LICENSE)
   project needs authority to license the relevant work under Draft 2.
   Changing the version label alone cannot grant that authority.

## Example project notice

Replace the placeholders and adjust the scope to match your repository.

```text
Copyright (c) <year> <project copyright holder>
SPDX-License-Identifier: LicenseRef-AGPLNC-1.0-draft.2

The original software in src/ at revision <commit> is licensed under
AGPLNC 1.0 Draft 2. See LICENSE for the complete terms.
See THIRD-PARTY.md for separately licensed components and assets.
Corresponding Source: <stable URL for this exact revision>
```

The identifier is a custom license reference. Use it only with tools that
accept custom identifiers. Do not label the project AGPL-3.0-or-later.

## Distributing a build or running a server

**A paid download.** If you sell a binary, include the draft, notices
and a dated summary of material changes. Ship matching source or give
recipients a free download link. If you plan to retire the link and cannot
contact anonymous recipients, bundle the source from the beginning.
Section 3 requires supplying it to eligible recipients who relied on the
link before access ends.

**A modified game server.** A contractor changes a mod's scoring logic.
The operator opens the server to paying players. Under Section 4, a
visible menu link or a clearly announced `/source` command can give players
the modified mod, build scripts and dependency instructions for free.
During a rolling update, players on builds A and B each need the source
matching their build. A generic upstream homepage is insufficient. Replace
credentials and player records with documented placeholders. Unrelated
server plugins stay outside the offer.

**An excluded user joins.** Keep the same source command available.
Sections 4 and 7(d) allow the common download without checking each
player's affiliation. The download grants the excluded party no rights.
Preparing a private training feed for that party falls outside this
exception and is prohibited under Section 7(c) absent other permission.

## Deciding whether a group is excluded

1. Establish the training or commissioning link in Section 5. Public
   third-party material can enter through a base model or synthetic data.
   The group need not have trained on your particular project.
2. Check each possible trigger. Compare access policies and evidence
   for the same period. A single failed request does not demonstrate a
   research restriction. For selective access, compare the tasks users
   can complete, reliability, available tools and practical limits.
3. Check Section 6. For example, a public paid tier with an objective
   capacity queue alone does not establish selective access. A qualifying
   non-commercial preview has one 90-day window per model family.
4. Record dated evidence and the scope of the relationship. An employee
   working independently on a personal project and a cloud host serving
   unrelated customers do not inherit the exclusion through that work.
   An allegation alone cannot establish exclusion.

## Handling data and AI tools

**Converting a dataset.** A dataset contains a substantial portion of a
covered source file alongside independent records. Keep the attribution,
license identifier and other rights information through ingestion. Where
the new format cannot carry them and law permits, use an accompanying
record that maps each covered item to its notices. Send it with the data,
include the complete draft and identify the covered parts. Section 3
still applies to the embedded software. Section 7 does not bring the
independent records under this license.

**Sharing model weights.** Check whether a particular part of the weights
or output requires permission from the Work's rights holders. If it does,
pass on the applicable notices and terms for that part under Section 7.
Training alone neither proves that condition nor requires publishing the
weights. Releasing unrestricted weights under Section 6 is one possible
way to remove an exclusion trigger.

**Using an assistant.** An independent developer can send a function for
an explanation under Section 7(e), even to an excluded provider. Check
that the service limits processing to the session, deletes session copies
and keeps only legally required security and abuse logs for the required
period. A provider that retains prompts for product evaluation cannot rely
on that exception. If the provider secretly violates compliant terms and
settings, Section 7(e) protects a user who relied on them in good faith.
Once aware, the user cannot rely on that protection for further transfers.

For online material, review how your host communicates mining reservations
in machine-readable form under [Article 4(3) of Directive (EU) 2019/790](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A32019L0790).
Do not assume a license file alone implements that reservation everywhere.
Article 3 addresses a separate research exception. The notice duties in
Section 7(b) apply under the draft. Statutory rules such as
[17 U.S.C. § 1202](https://www.law.cornell.edu/uscode/text/17/1202)
have their own requirements.

## Restoring permissions

| Situation | Result under Section 8 |
| --- | --- |
| A non-excluded distributor accidentally omits source and fixes it before notice. | Stop the affected distribution and fully correct the omission for affected recipients. Permission resumes on cure without a waiting period. |
| A holder gives written notice of that unintentional breach before the fix. | Full cure within 30 days of first receiving that holder's qualifying notice restores its grant. A reminder about the same breach does not restart the clock. |
| The breach was intentional or the cure was late. | Obtain written reinstatement from the affected holder. |
| A group removes the last access restriction and documents the change publicly. | The group must sustain the publicly verifiable remedy for 30 consecutive days. Recurrence restarts the period. Section 8(a) has a separate rule for intermediaries. |

Keep the first notice, affected revisions, dates and evidence of correction.
Resolving one issue leaves any separate exclusion or termination in place.
