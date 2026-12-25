# Adopting Draft 1

Use this checklist only after reviewing the [full draft](LICENSE).
Obtain legal advice for your project before changing its license.

1. Identify the files you own and the permissions you have for contributions.
   Keep independently licensed material and its notices separate. If rights
   are unclear, leave the existing license in place.
2. Copy the complete draft into your distribution. Keep the attribution for
   the license text. Use a separate project copyright line for your work.
3. State exactly which files and revisions use the draft. Record excluded
   content such as artwork, documentation, dependencies and data.
4. Provide matching source and test the download from a recipient's account.
   Repeat the check after each deployment. Keep a copy of the exact draft.
5. Preserve earlier grants. Changing the license of a future revision does
   not cancel permissions already granted for older copies.

## Example project notice

Replace the placeholders and adjust the scope to match your repository.

```text
Copyright (c) <year> <project copyright holder>
SPDX-License-Identifier: LicenseRef-AGPLNC-1.0-draft.1

The original software in src/ at revision <commit> is licensed under
AGPLNC 1.0 Draft 1. See LICENSE for the complete terms.
See THIRD-PARTY.md for separately licensed components and assets.
Corresponding Source: <stable URL for this exact revision>
```

The identifier is a custom license reference. Use it only with tools that
accept custom identifiers. Do not label the project AGPL-3.0-or-later.

## Example deployment

A game server operator changes a covered mod's scoring logic and lets
players connect. The operator can charge for entry. A visible source link
in the server menu or a clearly announced source command can direct players
to a free download of the modified mod, its build scripts and dependency
instructions. A generic link to the upstream homepage is insufficient.
Keep authentication keys and player records out of the source bundle.

## Example AI tool use

An independent developer sends a function to a hosted assistant for an
explanation. The Section 7 exception permits session-bound inference,
temporary prompt caching and legally required security and abuse logging.
It does not authorize the provider to add that function to a training set.
If the provider keeps prompts for other purposes, the developer cannot
rely on this exception alone.
