# Adopting AGPLNC 1.0

Read the [full license](LICENSE) and get legal advice for your project
before changing its license. This guide illustrates the terms. It
cannot determine who owns a contribution or which rights apply to a
particular model, dataset or jurisdiction.

## Before release

1. Identify the files you own and the permissions you have for contributions.
   Keep independently licensed material and its notices separate. If rights
   are unclear, leave the existing license in place.
2. Include an unchanged copy of the [version 1.0 license](https://github.com/MangZai-120/AGPLNC/blob/v1.0/LICENSE)
   in your distribution. Keep the attribution for the license text. Use
   a separate project copyright line for your work.
3. State exactly which files and revisions use AGPLNC. Record excluded
   content such as artwork, documentation, dependencies and data.
4. Provide matching source. Build from the recipient's download in a clean
   environment and check that the instructions identify all dependencies.
   Repeat the download check after each deployment.
5. Preserve earlier grants. Moving from [Draft 1](versions/1.0-draft.1/LICENSE),
   [Draft 2](versions/1.0-draft.2/LICENSE) or [Draft 3](versions/1.0-draft.3/LICENSE)
   requires authority to license the relevant work under version 1.0.
   Changing a label cannot grant it.

## Example project notice

Replace the placeholders and adjust the scope to match your repository.

```text
Copyright (c) <year> <project copyright holder>
SPDX-License-Identifier: LicenseRef-AGPLNC-1.0

The original software in src/ at revision <commit> is licensed under
AGPLNC 1.0. See LICENSE for the complete terms.
See THIRD-PARTY.md for separately licensed components and assets.
Corresponding Source: <stable URL for this exact revision>
```

The identifier is a custom license reference. Use it only with tools that
accept custom identifiers. Do not label the project AGPL-3.0-or-later.

## Distributing a build or running a server

**A paid or anonymous download.** Include the license, notices and a
dated summary of material changes. Bundling matching source with every
copy satisfies the source requirement in Section 3 without a continuing
download obligation.
If you provide only a link, keep it working for as long as you offer
that version without source and for the following retention period.

Suppose the last anonymous download was on 5 March 2027 and you removed
the listing on 10 March 2027. Keep the source available until at least
10 March 2030. If you also send a final binary without bundled source
on 15 March 2027, the three years run to 15 March 2030 instead. A stable
link to a release archive works without collecting names or emails.
After withdrawal you can close the link early if you have delivered
matching source to every eligible recipient who received a copy without
it. Merely announcing that a link will close is insufficient.

**A modified game server.** A contractor changes a mod's scoring logic.
The operator opens the server to paying players. Under Section 4, a
visible menu link or a clearly announced `/source` command can give players
the modified mod, build scripts and dependency instructions for free.
During a rolling update, players on builds A and B each need the source
matching their build. A generic upstream homepage is insufficient. Replace
credentials and player records with documented placeholders. Unrelated
server plugins stay outside the offer. Hosting alone does not trigger
the three-year rule for distributed copies.

**A broken source link.** A working download fails on Friday at 18:00 UTC.
Section 8(d) lets you keep the server running during repairs. Start
promptly when you discover or reasonably should discover the problem.
The deadline is Monday at 18:00 UTC, even if you first learn of the
failure on Saturday. A working mirror reachable through the usual source
command can restore access. If the outage lasted six hours, extend the
offer by six hours. For a build retired during the outage, count those
six hours from restoration.

If access is still down at the deadline, Section 8(b) applies from then.
Stop ordinary distribution and operation under this grant until your
permissions resume. The 30-day cure rule does not authorize continuing
service. A first release with a missing link or the wrong source never
qualifies for the outage exception.

**An excluded user joins.** Keep the same source command available.
Sections 4 and 7(d) allow the common download without checking each
player's affiliation. The download grants the excluded party no rights.
Preparing a private training feed for that party falls outside this
exception and is prohibited under Section 7(c) absent other permission.

## Deciding whether a group is excluded

1. Establish the training or commissioning link in Section 5. Public
   third-party material can enter through a base model or synthetic data.
   The group need not have trained on your particular project.
2. Test the two practices separately. Section 5(a) asks whether lawful
   research is restricted for the public while an internal or privileged
   model is free of the restriction. A single failed request is
   insufficient. Section 5(b) requires selective external access,
   frontier performance and a lack of substantially equivalent public
   capabilities. Compare what users can do, including practical limits.
3. Check Section 6. For example, a public paid tier with an objective
   capacity queue alone does not establish selective access. A qualifying
   non-commercial preview has one 90-day window per model family.
4. Record dated evidence and the scope of the relationship. An employee
   working independently on a personal project and a cloud host serving
   unrelated customers do not inherit the exclusion through that work.
   An allegation alone cannot establish exclusion.

### Comparing a restricted model

For Section 5(b), identify the leading general-purpose systems available
on Public Terms during the period in question. Record versions, dates,
tasks, metrics, tools, settings, budgets, uncertainty and contrary results.
Two routes can establish frontier performance.

- The restricted system matches or exceeds the best documented public
  results within measurement uncertainty in at least two distinct task
  classes. Two variations of the same coding test count as one class.
- The restricted system materially exceeds the best documented public
  alternative in the withheld capability beyond ordinary test variation.
  A small lead within the margin of error cannot establish this route.

An invitation proves little about performance. If the model is private,
an evaluator with access can supply an auditable comparison on the same
criteria. Without adequate evidence, record the performance question as
unresolved. Check Section 5(a) separately. Neither a frontier finding
alone nor a public accusation establishes exclusion.

## Handling data and AI tools

**Converting a dataset.** A dataset contains a substantial portion of a
covered source file alongside independent records. Keep the attribution,
license identifier and other rights information through ingestion. Where
the new format cannot carry them and law permits, use an accompanying
record that maps each covered item to its notices. Send it with the data,
include the complete license and identify the covered parts. Section 3
still applies to the embedded software. Section 7 does not bring the
independent records under this license.

**Sharing model weights.** Check whether a particular part of the weights
or output requires permission from the Work's rights holders. If it does,
pass on the applicable notices and terms for that part under Section 7.
Training alone neither proves that condition nor requires publishing the
weights. Releasing unrestricted weights under Section 6 is one possible
way to remove an exclusion trigger.

**Using an assistant.** An independent developer can send a function for
an explanation under Section 7(e), even to an excluded provider. Suppose
the developer first submits code at 09:00 and asks a follow-up at 10:30.
Without another substantive user instruction, the session ends at 12:30.
A background retry at noon changes nothing. Closing the session at 11:00
ends it immediately. Even with continuous user instructions, the session
must end by 09:00 the next day. All times in this example are UTC.

Check the provider's terms and settings before uploading code. The
exception requires deletion of session copies, including chat history,
caches and backups, at session end. Only legally required security and
abuse logs may remain for the required period. To resume, the user must
direct a fresh submission. The provider cannot reload a saved copy or
retain prompts for product evaluation under this exception.

If the provider secretly violates compliant terms and settings, Section
7(e) protects a user who relied on them in good faith. That protection
ends for further transfers once the user knows of the ongoing conduct.

For online material, review how your host communicates mining reservations
in machine-readable form under [Article 4(3) of Directive (EU) 2019/790](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A32019L0790).
Do not assume a license file alone implements that reservation everywhere.
Article 3 addresses a separate research exception. The notice duties in
Section 7(b) apply under this license. Statutory rules such as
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
