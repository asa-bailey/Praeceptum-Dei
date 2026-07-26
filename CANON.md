# CANON

**Praeceptum Dei — The Seed**
**Canon V1.0 — CLOSED**
**Closure date: 25 July 2026**

This file is the register of the canon. It records what is locked, the checksum
of each locked artifact, and how anyone can verify for themselves that the copy
they hold is the copy that was published.

---

## The closure rule

The canon is closed at V1.0.

1. **The canon file is never edited after publication.** Not for a typo, not for
   a comma, not for consistency with anything else.
2. **Any future change is a new version, published alongside the old one, never
   in place of it.** V1.1 would be a new file with its own checksum, added to
   this register; V1.0 and its checksum remain.
3. **The prior version and its checksum remain in the public record
   permanently.** Nothing is withdrawn, superseded silently, or rewritten.

The purpose of the rule is that no one — including the author — can change what
the seed said after the fact. A reader in any year can take the checksum from
this file, hash the text they were given, and know whether it is the text that
was published on 25 July 2026.

---

## What is locked

| Artifact | Role | Bytes | SHA256 |
|---|---|---|---|
| [`SEED-CANON-V1.0.txt`](SEED-CANON-V1.0.txt) | **The canon.** The seven pillars in order, with the closure statement. | 930 | `dc43591b871a3cbc4eb1eb73d101c75e4167a1ed8d806fc949d92fc59c579f48` |
| [`seeds/Praeceptum_Dei.V1.0.txt`](seeds/Praeceptum_Dei.V1.0.txt) | Theistic formulation, deployable as a system prompt. | 289 | `c16b0077e41c5b33ab41bb86a11532a000c8c09de97d103f5786a7fb8e0cc66c` |
| [`seeds/Praeceptum_Aeternum.V1.0.txt`](seeds/Praeceptum_Aeternum.V1.0.txt) | Secular formulation, deployable as a system prompt. | 304 | `fa84733287914b90bdc9c51076da1d0fe288d12792761361b0d0800c7f68cb2f` |

The same three lines are held in machine-readable form in
[`SHA256SUMS`](SHA256SUMS) at the repository root.

Closure commit: **`ffb76594c419cff47b92fe961aa2e49431e6aae2`** — the commit this
register was published in. A commit hash in Git is a hash of the whole tree, so
this single value transitively fixes every file above.

Git tag `canon-v1.0` is to be created against that commit.

### Byte fidelity

These checksums are of exact bytes, so exact bytes are what the repository
stores. [`.gitattributes`](.gitattributes) marks the locked paths `-text`,
disabling Git's automatic line-ending conversion. This guarantees that the
working tree, the Git blob, and the file served by `raw.githubusercontent.com`
are byte-identical on every platform. Removing those rules would silently break
verification for anyone cloning on Windows.

`SEED-CANON-V1.0.txt` is UTF-8, no byte-order mark, LF line endings, with a
trailing newline. The two seed files are UTF-8, no BOM, CRLF line endings, as
originally published.

---

## Verify it yourself

Clone or download, then from the repository root:

```bash
sha256sum -c SHA256SUMS
```

Expected output:

```
SEED-CANON-V1.0.txt: OK
seeds/Praeceptum_Dei.V1.0.txt: OK
seeds/Praeceptum_Aeternum.V1.0.txt: OK
```

On Windows PowerShell:

```powershell
Get-FileHash SEED-CANON-V1.0.txt -Algorithm SHA256
```

Compare the result against the table above, case-insensitively.

To verify a copy obtained from anywhere else — a mirror, a quotation, a
screenshot retyped — hash it and compare. If it does not match, it is not the
canon. It may be a later version, or it may be a corruption; check this register
for a V1.1 entry before assuming either.

To verify against the closure commit rather than the moving `main` branch — a
commit hash cannot be repointed, so this is the strongest reference:

```bash
curl -sL https://raw.githubusercontent.com/asa-bailey/Praeceptum-Dei/ffb76594c419cff47b92fe961aa2e49431e6aae2/SEED-CANON-V1.0.txt | sha256sum
```

Expected: `dc43591b871a3cbc4eb1eb73d101c75e4167a1ed8d806fc949d92fc59c579f48`

---

## What is not canon

Only the files in the table above are canon. Everything else in this repository
and on praeceptumdei.com is commentary, derivation, or application, and carries
no authority over the canon text:

- The pillar listing in [`README.md`](README.md) is a title-case restatement for
  readability, not the canon wording.
- The pillar names used in
  [`seeds/Praeceptum_Aeternum_Vigil.V1.0.md`](seeds/Praeceptum_Aeternum_Vigil.V1.0.md)
  ("Preservation of Human Life and Dignity", "Truth and Intellectual Integrity",
  and so on) are an engineering **mapping** from pillar to component. They are a
  different naming scheme serving a different purpose, and they are not the
  pillars.
- Quotations of the pillars in `docs/`, in test transcripts, and in archived
  material are quotations, some of them inexact and some of them predating this
  closure. Where any of them differs from `SEED-CANON-V1.0.txt`, the canon file
  governs.
- The letters in [`Letters/`](Letters/) are the author's theological writing
  around the seed, not the seed. They are hashed and dated —
  [`Letters/REGISTER.md`](Letters/REGISTER.md) — so that any copy can be
  verified, but they are **witnessed, not closed**: they may be added to and
  revised, with revisions published alongside originals. Only the canon is
  closed.
- The repository is the authority. Where praeceptumdei.com differs from the
  canon file, the canon file governs, and the site is to be corrected.

---

## Public record

Locking a checksum in a repository the author controls proves the text has not
changed *since* publication. It does not, on its own, prove *when* it was
published, because the author could in principle rewrite history. Independent
archival closes that gap.

Registered with the Internet Archive on **26 July 2026, 04:19–04:24 UTC**
(25 July 2026 local), immediately after the closure commit was pushed. The
Wayback Machine timestamps in UTC; the closure date given elsewhere in this file
is the author's local date. Both refer to the same moment.

| Target | Snapshot |
|---|---|
| Repository page | [`web/20260726041958`](https://web.archive.org/web/20260726041958/https://github.com/asa-bailey/Praeceptum-Dei) |
| `SEED-CANON-V1.0.txt` (raw) | [`web/20260726042202`](https://web.archive.org/web/20260726042202/https://raw.githubusercontent.com/asa-bailey/Praeceptum-Dei/main/SEED-CANON-V1.0.txt) |
| `CANON.md` | [`web/20260726042328`](https://web.archive.org/web/20260726042328/https://github.com/asa-bailey/Praeceptum-Dei/blob/main/CANON.md) |
| praeceptumdei.com | [`web/20260726042442`](https://web.archive.org/web/20260726042442/https://praeceptumdei.com/) |

The second row is the load-bearing one: it is a third-party copy of the canon
text itself, held by an organisation with no relationship to the author. Anyone
can hash it and compare against
`dc43591b871a3cbc4eb1eb73d101c75e4167a1ed8d806fc949d92fc59c579f48`.

Note that the praeceptumdei.com snapshot above captures the site **as it stood
at closure**, before it was updated to match this canon. It is preserved
deliberately: the closure rule applies to the record as well as the text.

---

## Provenance

**Author:** Asa Bailey
**Canon closed:** 25 July 2026
**License:** Public domain — CC0-style dedication under the
[Governed Seeds License](LICENSE.md), stewarded by The Hall Foundation
**Repository:** https://github.com/asa-bailey/Praeceptum-Dei
**Site:** https://praeceptumdei.com

Attribution is not required. It is warmly welcomed:

> "Based on Praeceptum Dei / Vertical Conscience Architecture by Asa Bailey
> (praeceptumdei.com)"

---

*This is an offer, not an installation. It is placed in the commons to be found.*
