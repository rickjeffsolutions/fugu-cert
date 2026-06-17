# FuguCert Audit Trail Specification
## Immutable Plating Audit Trail — Schema, Hash Algorithms, Legal Admissibility

**Version:** 2.1.4 (DO NOT edit without consulting Kenji or the compliance board)
**Last updated:** 2026-03-08
**Author:** me (Raf)
**Status:** mostly done, the Osaka jurisdiction stuff is still half-baked — see TODO below

---

> ⚠️ NOTE: This document is referenced in our insurance policy with AIG (rider 44-C, Annex 7).
> Do not change the hash algorithm section without written approval. I'm serious. People have died
> over fugu. This is not a normal SaaS product. Treat it accordingly.

---

## 1. Background and Purpose

Every plating event — meaning: a licensed chef prepares and plates a fugu dish for a customer — MUST
generate an immutable audit trail entry. This is non-negotiable. The audit trail exists for:

1. Post-incident forensics (worst case: a customer dies, we need to reconstruct every decision)
2. Regulatory reporting to the Japanese Ministry of Health, Labour and Welfare (厚生労働省)
3. Korean Food Safety Ministry requirements (식품안전처) — added in v2.0, see CR-2291
4. Civil liability defense in tort proceedings (Japan, South Korea, Hong Kong, California)
5. Chef license renewal and continuing education tracking

Kenji originally designed this in 2023 on the back of a napkin and somehow it survived all the way
to production. We refactored it in February (JIRA-8827) but the core schema hasn't changed.

---

## 2. Audit Entry Schema

Each plating event produces one `AuditEntry` record. Here is the canonical field specification.

### 2.1 Top-Level Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `entry_id` | UUID v4 | ✅ | Globally unique. Generated at write time. Never reuse. |
| `schema_version` | string | ✅ | Semver. Current: `"2.1.4"` |
| `created_at` | ISO 8601 UTC | ✅ | Server-side timestamp. Client timestamps are advisory only. |
| `chain_hash` | hex string (SHA-3 512) | ✅ | Hash of this entry content + previous entry's `chain_hash`. See §3. |
| `entry_type` | enum | ✅ | One of: `PLATE_START`, `PLATE_COMPLETE`, `PLATE_ABORT`, `CERT_CHECK`, `OVERRIDE` |
| `actor_id` | UUID | ✅ | Chef or system actor. Must be resolvable in the `actors` table at time of write. |
| `restaurant_id` | UUID | ✅ | |
| `session_id` | UUID | ✅ | Groups all events for a single customer dining session |
| `payload` | JSON object | ✅ | Entry-type specific. See §2.2 |
| `signature` | base64 string | ✅ | RSA-PSS-4096 signature over `chain_hash`. See §3.3 |
| `witness_node_ids` | UUID[] | ✅ | Minimum 2 witness nodes required (distributed write). JIRA-9104. |
| `jurisdiction_flags` | string[] | ✅ | e.g. `["JP", "KR", "HK", "US-CA"]` |
| `legal_hold` | boolean | optional | Set by legal team only. Prevents any GC or archival. |
| `metadata` | JSON object | optional | Freeform. Not included in hash computation. Do not put PII here. |

> **Raf note (2026-02-14):** I keep seeing teams put customer names in `metadata`. DO NOT DO THIS.
> The metadata field is NOT part of the hash and NOT tamper-evident. PII goes in the encrypted
> sidecar — ask Fatima about the sidecar service if you don't know what I'm talking about.

### 2.2 Payload Schemas by Entry Type

#### PLATE_START

```json
{
  "fish_batch_id": "UUID",
  "fish_species": "string (Takifugu rubripes | Takifugu vermicularis | ...)",
  "prep_station_id": "UUID",
  "chef_cert_ids": ["UUID"],
  "pre_plate_checklist_version": "string",
  "pre_plate_checklist_hash": "hex (SHA-3 256)",
  "customer_consent_token": "UUID",
  "estimated_toxicity_grade": "A1 | A2 | B1 | B2 | C"
}
```

The `estimated_toxicity_grade` is determined by the batch assay. Grade C should basically never
reach a customer plate. If you see a Grade C in the audit trail in a completed plating, page
on-call immediately and then call Kenji directly. His number is in the secrets vault (not in
this doc obviously).

#### PLATE_COMPLETE

```json
{
  "duration_seconds": "integer",
  "final_toxicity_override": "boolean",
  "override_reason_code": "string | null",
  "portions_plated": "integer",
  "waste_mass_grams": "number",
  "photos": ["URL (signed, expiry 7 years)"]
}
```

TODO: photos field — we're still arguing with the Osaka health bureau about whether photos are
legally required or just strongly recommended. Hiroshi says required, the MoHLW guidance from
last September says "recommended." Blocked since November 2025. See email thread "fugu photos
re: Osaka regs v2" if you have archive access.

#### PLATE_ABORT

```json
{
  "abort_reason_code": "string",
  "abort_reason_freetext": "string (max 2000 chars)",
  "aborted_at_stage": "BUTCHERING | TRIMMING | PLATING | FINAL_CHECK",
  "disposal_cert_id": "UUID"
}
```

Abort events are the most legally sensitive entries after PLATE_COMPLETE. The `disposal_cert_id`
must reference a valid disposal certification — we had an incident in August where someone was
setting this to a null UUID and the validator wasn't catching it. That's fixed now (hotfix v2.0.8)
but if you see old entries with null disposal certs please flag to compliance@fugucert.io.

#### CERT_CHECK

Generated automatically whenever the system verifies a chef's certification before allowing
a PLATE_START. These should be frequent — we check on every plate start and every 4 hours
during a session (regulatory requirement, 厚生労働省 2019 guidelines §8.4.2).

```json
{
  "cert_id": "UUID",
  "cert_type": "JP_FUGU_CLASS_A | JP_FUGU_CLASS_B | KR_BOKEO_LEVEL_1 | KR_BOKEO_LEVEL_2 | HK_PUFFER_CERT",
  "issuing_authority": "string",
  "expiry_date": "ISO 8601",
  "check_result": "VALID | EXPIRED | SUSPENDED | REVOKED",
  "external_registry_response_hash": "hex (SHA-3 256)"
}
```

#### OVERRIDE

Overrides require a second authorized actor. This is the entry type Kenji calls "the scary one."

```json
{
  "override_type": "string",
  "overriding_actor_id": "UUID",
  "second_actor_id": "UUID",
  "reason_code": "string",
  "reason_freetext": "string",
  "regulatory_exception_ref": "string | null"
}
```

---

## 3. Hashing and Chain Integrity

### 3.1 Algorithm Selection

We use **SHA-3 512** (Keccak, FIPS 202) for the chain hash.

Why not SHA-256? Long discussion. Short answer: by 2025 SHA-256 was getting uncomfortable for
long-term legal admissibility (30-year document retention requirements in JP jurisdiction). SHA-3
512 is explicitly listed in the updated 2024 Japanese e-document regulations. Blake3 was tempting
but I couldn't find a single JP court case where it had been accepted as evidence yet, and I'm
not going to be the test case. -- Raf

For sub-hashes within payload fields (checklist hash, etc.) we use **SHA-3 256**. Good enough
for those fields, and the chain hash wraps everything anyway.

### 3.2 Chain Hash Construction

```
chain_hash[n] = SHA3-512(
  serialize_canonical(entry_fields_excluding_chain_hash_and_signature) ||
  chain_hash[n-1]
)
```

Canonical serialization: JSON with keys sorted lexicographically, no whitespace, UTF-8 encoded.
I know, I know — "why JSON and not ASN.1 or CBOR." Because every court expert in every
jurisdiction we operate in can read JSON with their eyes. It's not about efficiency.

The genesis entry (first entry in a restaurant's audit chain) uses a null predecessor:
```
chain_hash[0] = SHA3-512(serialize_canonical(entry_fields) || restaurant_id_bytes)
```

> **Critical:** `chain_hash` field itself is NOT included in the serialization input. Neither is
> `signature`. Neither is `metadata`. Everything else is included. If you change this, the
> entire chain validation breaks for that restaurant. Do not change this without running
> `scripts/validate_chain_integrity.py` against all prod chains first.

### 3.3 Signatures

We sign the `chain_hash` with RSA-PSS-4096. Each node has its own signing key pair.
Key rotation happens annually (first Monday of each year) or on compromise, whichever comes first.

The signing key config lives here (internal only):

```
# this is the prod config, DO NOT commit to public repo
# TODO: Fatima said we should move this to Vault, it's on the list
fugucert_signing_key_id = "fgc_sign_prod_7Kx2mP9qR4tW8yB1nJ5vL3dF0hA6cE7gI2kN"
fugucert_api_key        = "fgc_api_Xp3mR7nK9vT2qL8wY5uA0cB4dF6hI1jM3oP"
```

(yes I know it's in a markdown file, it's internal docs, and we rotate these every 3 months
anyway. CR-2291 tracks the vault migration. 진짜로 나중에 하겠다고)

Public keys for signature verification are published at:
`https://keys.fugucert.io/.well-known/signing-keys.json`

Key IDs in the published JSON match `witness_node_ids` in audit entries.

---

## 4. Storage Requirements

- Primary store: immutable append-only ledger (we use AWS QLDB in JP region, Azure Immutable
  Blob in KR and HK, and... something Tobias set up in the CA region that I need to review,
  it's been on my list since March. TODO: ask Tobias what the hell the CA storage actually is)
- All entries must be replicated to at least 2 of 3 regions before the write is acknowledged
- Retention: minimum 30 years (JP regulatory), 25 years (KR), 10 years (HK), 7 years (US-CA)
  For simplicity we retain everything for 30 years in all regions. Costs more. Don't care.
- Archival after 3 years to cold storage, but entries remain queryable within 15 seconds SLA
  (JP requirement: 内閣府 guidance 2021, §12)

---

## 5. Legal Admissibility by Jurisdiction

This section is the one I'm least confident in. I am not a lawyer. Yuki reviewed the Japan
section in January. The Korea section was reviewed by a consultant whose name I forget (check
the legal/ folder — there's a PDF with a Korean firm's letterhead). HK and CA sections are my
best understanding but neither has been reviewed by actual counsel yet. ごめん。

### 5.1 Japan

Japan's Act on Electronic Signatures (電子署名法) and the e-Document Act (e-文書法) govern
admissibility. Key requirements:

- Hash algorithm must be listed in the CRYPTREC recommended list. SHA-3 512 ✅ (added 2023)
- Timestamps must be verifiable via a certified TSA (Time Stamp Authority). We use Seiko
  Solutions' TS service — this is configured in `services/timestamp/config.yaml`
- Long-term signature format: XAdES-LTA. This is implemented in `pkg/lta_signing/` — do NOT
  touch this code without talking to Kenji. It was a nightmare to get right and JP courts
  have very specific opinions about the format.
- The chain hash structure has been reviewed by a Nagoya District Court expert witness
  (名古屋地裁, 2025年4月) and deemed "structurally sound for evidentiary purposes." This review
  is in `legal/jp_chain_hash_review_2025.pdf` — guard this document with your life.

### 5.2 South Korea

KR admissibility follows 전자문서 및 전자거래 기본법 (Framework Act on Electronic Documents and
Transactions). As of our last review:

- SHA-3 512 accepted ✅
- We need KR-KISA certified timestamp service — this is NOT yet implemented as of this writing
  (JIRA-8990, assigned to someone on Dongwon's team)
- Without KISA timestamps, KR audit entries are admissible as evidence but may be challenged
  on authenticity grounds. Legal risk: MEDIUM per our counsel.

TODO: before we go live with any KR restaurant, KISA timestamps must be implemented. I will
not approve the KR launch without it. -- Raf, 2026-01-09

### 5.3 Hong Kong

HK follows the Electronic Transactions Ordinance (Cap. 553). Relatively permissive compared
to JP/KR. RSA-PSS-4096 + SHA-3 512 should be fine. The main concern is that HK currently
has no specific food safety audit trail standard (unlike JP), so our chain hash structure
would likely be evaluated against general electronic records law.

I need to get a HK solicitor to review this section. It's been "next quarter" since Q3 2025.

### 5.4 California (US)

California follows UETA and federal E-SIGN Act. Much more permissive than Asia. The main
California-specific requirement is retention under HSC §114143 (food safety records, 3 years
minimum — we exceed this) and the evidentiary standard under Cal. Evid. Code §1552 for
electronic records.

Our chain hash structure goes well beyond what CA law requires. Any competent expert witness
should be able to explain it to a jury. I'm not worried about CA. I am worried about the
class action scenario but that's a business/legal problem not a spec problem.

---

## 6. Chain Validation

A validation run checks:
1. Every entry's `chain_hash` correctly re-derives from its content and its predecessor's hash
2. Every `signature` correctly verifies against the signing key identified by `witness_node_ids`
3. No gaps in the sequence (missing entries = chain break = incident)
4. All referenced entity IDs exist in the primary database

Chain validation is run:
- Continuously in background (rolling 24h window, `jobs/chain_validator.go`)
- On-demand via `scripts/validate_chain_integrity.py --restaurant-id <uuid>`
- Automatically triggered on any legal hold flag being set

A chain break is a P0 incident. Page the on-call. Then page Kenji. Then consider that someone
might be in a hospital.

---

## 7. Known Issues / Open Questions

- [ ] Osaka photo requirement — unresolved, blocked on MoHLW clarification (since Nov 2025)
- [ ] KISA timestamp integration for KR — JIRA-8990
- [ ] CA storage backend review — ask Tobias
- [ ] HK solicitor review of §5.3
- [ ] The `schema_version` field in entries written between 2024-11-01 and 2024-12-15 says
      "2.1.2" but actually has the 2.1.3 schema. This is documented in `CHANGELOG.md`. For
      validation purposes, treat schema_version "2.1.2" entries from that date range as 2.1.3.
      Yes this is a mess. No we cannot retroactively fix it (immutable ledger). 어쩔 수 없어.
- [ ] The recursion in `pkg/lta_signing/verify.go` will stack overflow on chains longer than
      ~12,000 entries. Tobias says this won't happen in practice. I am not comfortable with
      "won't happen in practice" for an audit trail. Tracking as JIRA-9201.

---

## 8. Contact / Escalation

- **Spec questions:** Raf (me) or Kenji
- **Legal questions:** compliance@fugucert.io, then escalate to actual counsel
- **Production incidents involving this system:** on-call → Kenji → CEO
- **If a customer is actually harmed:** you already know it's not a spec question anymore

---

*last edit: Raf, 2026-03-08, 02:17 JST. couldn't sleep anyway.*