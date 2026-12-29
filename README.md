# SCPL — Shared Copyleft Public License

**Version 1.0** · stable · version-locked · not on the SPDX License List

A copyleft license for works that are distributed as self-contained artifacts —
shader packs, resource packs, model packs, texture packs, and small tools — where
the thing being shared is a folder people drop in and use, not a library other
code links against.

The complete license text is in [LICENSE](./LICENSE). That file is the
authoritative text; nothing in this README adds to or subtracts from it.

---

## The three rules

Everything in SCPL reduces to these:

| Situation | What you must do |
|---|---|
| **You pass on an unmodified copy** | Keep the credit, the original source link, and the license text. That is all. No source code required. |
| **You publish a modified version** | The whole modified version goes out under SCPL 1.0, with its complete source, a notice that it was modified, and a description of what you changed. |
| **You modify it and keep it private** | Nothing. No obligation until you publish. |

There is no fourth rule, and no network clause.

---

## What this license deliberately does not do

- **No network / source-availability clause.** Running the work as a service is
  not distribution. A service that hands out copies for download *is*
  distribution, because it is providing copies (§1.7).
- **No linking concept, no file-level or module-level boundary.** The only
  trigger is copying a source file, or editing or rewriting one. Whether the
  result looks similar, behaves the same, or produces the same visual output is
  not the test (§1.6).
- **No "or any later version" mechanism.** Version 1.0 is the only version.
  A work under SCPL 1.0 stays under SCPL 1.0 (§10.3).
- **No effect on collections that merely include the work.** A modpack or bundle
  that ships an unmodified copy, or ships a modified copy as a separate
  identifiable component, does not become a derivative work. Only the modified
  copy itself is (§5.2).
- **No trap for configuration.** Editing settings, presets, or config files is
  not modifying the source, and needs nothing from you (§5).

---

## How to apply it to your own work

1. Copy [LICENSE](./LICENSE) into your repository, unchanged, as a file named
   `LICENSE`.
2. Put the Application Notice from the Appendix of the license — the four lines
   beginning `Copyright (c) [year] [copyright holder]` — into your source files
   or your distributed documentation. Replace the bracketed fields with your own
   information. This is the only thing you fill in.
3. Add a short license section to your own README. Say what people may do, what
   they must keep, and what happens if they don't. Keep it to one screen.

You do not need permission, an account, or a signature to use this license. It
is written to be adopted by anyone, and adopting it does not make your work
"official" or affiliated with the original author.

If you adopt it, you may replace the maintainer and contact lines in the META
block with your own. No operative term changes.

---

## Machine-readable identifier

Not on the SPDX License List, so no bare `SCPL` identifier exists. In package
manifests, build files, and SBOMs, write:

```
LicenseRef-SCPL-1.0
```

Writing `SCPL-1.0` on its own will be reported as an unknown license by
automated tools.

---

## Why a new license instead of an existing one

Each established option leaves a gap for this class of work. These are the
specific gaps, not general criticism:

| License | Gap for a self-contained artifact |
|---|---|
| MIT / Apache-2.0 | No copyleft at all. A repost with the credits stripped is fully permitted. |
| MPL-2.0 | File-level. A modified copy can be shipped alongside proprietary files, and the license says nothing about a bundle that includes the work. |
| LGPL-3.0 | Built around the linking boundary between a library and a program, which does not exist here. |
| GPL-3.0 | Strong, but §5's "mere aggregation" test is the same test that decides whether a pack containing the work is a derivative — so the answer depends on interpretation, not on the text. |
| AGPL-3.0 | Its distinguishing feature is the network clause, which has no application to an offline artifact. |
| CC BY-SA 4.0 | Not written for software; it has no source-code obligation, so a modified build can ship without its source. |

SCPL states the outcome for the three shapes directly — unmodified copy,
modified copy shipped separately, source merged into another work — instead of
leaving them to an aggregation test.

---

## Status

- **Current version:** 1.0. There is no 1.0.1, no 1.1, and no later version.
- **Not OSI-approved.** This license has not been submitted for or granted OSI
  certification, and it is not on the SPDX License List. It is a custom license,
  and you should treat it as one.
- **No warranty and no legal advice.** The license disclaims warranty in §11.
  Nothing in this repository is legal advice. If you are licensing something
  commercially significant, have a lawyer read it.

---

## Contact

Maintainer: **SuiYe_TR**
Interpretation questions: **SuiYe_Zhyan@outlook.com**

Forks that change the license text are not SCPL. If you need a different term,
write your own license and give it your own name.
