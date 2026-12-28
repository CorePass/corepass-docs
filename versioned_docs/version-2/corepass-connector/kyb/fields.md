---
title: KYB fields
sidebar_label: Field reference
sidebar_position: 8
description: Every business data field you can name in a KYB data request, with its pricing tier. Company facts, documents, verification state, screening, directors, beneficial owners, other parties and declared fields.
---

Name these fields in the `fields` / `optionalFields` of a [data request](./data-requests.md), up to **200** per request. Every name starts with `BUSINESS_`. You can also send a field's bare 64-character SHA3-256 hash in place of its name.

The **tier** decides the price. See the [price per tier](./pricing-billing.md#tiers).

:::tip The live list is authoritative
The current names and tiers are always available from [`GET /api/v1/kyb/pricing`](./pricing-billing.md#tiers). The response of a data request tells you more about each field you named: `subjectType`, `naturalPersonPii` and `answerable`.
:::

| Group | Who it is about | Entitlements |
| --- | --- | --- |
| [Company facts](#company-facts), [documents](#company-documents), [verification state](#verification-state), [screening](#screening) | The business | `kyb:data-request` |
| [Directors](#directors-pii) | Natural persons | `kyb:data-request` **and `kyb:pii`** |
| [Beneficial owners](#ubos-pii) | Natural persons | `kyb:data-request` **and `kyb:pii`** |
| [Other associated parties](#parties-pii) | Persons and companies linked to the business | `kyb:data-request` **and `kyb:pii`** |
| [Declared company fields](#declared-fields) | The business, as it described itself | `kyb:data-request` |

:::note Personal data without `kyb:pii`
`kyb:pii` covers the fields about directors, owners and other parties. Some company fields can still identify a person, for example the email address of a sole trader or a shareholder registry. Handle them with the same care.
:::

## Provenance {#provenance}

Every released value carries a `provenance`. Read it before you rely on the value:

| `provenance` | Meaning |
| --- | --- |
| `VERIFIED_BY_REGISTRY` | Confirmed against the company registry. The **only** value that means registry-confirmed. |
| `DECLARED_TO_PROVIDER` | Stated during the verification process, not confirmed by a registry. |
| `DECLARED_BY_APPLICANT` | The business's own statement. |
| `OFFICER_CORRECTED` | Corrected by a CorePass compliance officer. |
| `ATTESTED_BY_SERVICE` | CorePass's own finding, such as the verification state. |
| `PLATFORM` | A fact about the CorePass platform, such as a wallet address. |

A field without `DECLARED` in its name is not automatically registry-confirmed. The provenance decides.

## Company facts

| Area | Tier | Fields |
| --- | --- | --- |
| Identity | A | `BUSINESS_LEGAL_NAME`, `BUSINESS_TRADE_NAME`, `BUSINESS_REGISTRATION_NUMBER`, `BUSINESS_COMPANY_TYPE`, `BUSINESS_COMPANY_TYPE_NORMALIZED`, `BUSINESS_LEGAL_FORM`, `BUSINESS_LEGAL_FORM_NORMALIZED` |
| Identity | B | `BUSINESS_ADDITIONAL_REGISTRATION_NUMBERS` |
| Incorporation | A | `BUSINESS_INCORPORATION_COUNTRY`, `BUSINESS_INCORPORATION_DATE` |
| Incorporation | B | `BUSINESS_OPERATION_START_DATE` |
| Tax | B | `BUSINESS_TAX_ID`, `BUSINESS_VAT_NUMBER` |
| Addresses | A | `BUSINESS_ADDRESS_STREET`, `BUSINESS_ADDRESS_SUB_STREET`, `BUSINESS_ADDRESS_CITY`, `BUSINESS_ADDRESS_STATE`, `BUSINESS_ADDRESS_ZIP_CODE`, `BUSINESS_ADDRESS_COUNTRY` |
| Addresses | B | `BUSINESS_LEGAL_ADDRESS`, `BUSINESS_POSTAL_ADDRESS`, `BUSINESS_TRADE_ADDRESS` |
| Contact | B | `BUSINESS_WEBSITE`, `BUSINESS_EMAIL`, `BUSINESS_PHONE` |
| Activity and size | B | `BUSINESS_INDUSTRY_CODE`, `BUSINESS_INDUSTRY_DESCRIPTION`, `BUSINESS_REGISTERED_CAPITAL`, `BUSINESS_EMPLOYEES_NUMBER`, `BUSINESS_AFFILIATED_COMPANIES` |
| Licence | B | `BUSINESS_LICENSE_NUMBER`, `BUSINESS_LICENSE_ISSUED_ON`, `BUSINESS_LICENSE_VALID_UNTIL` |
| Registry | A | `BUSINESS_REGISTRY_STATUS`, `BUSINESS_REGISTRY_STATUS_COMMENT`, `BUSINESS_REGISTRY_REVOCATION_COMMENT`, `BUSINESS_REGISTRY_SOURCE`, `BUSINESS_REGISTRY_SOURCE_URL`, `BUSINESS_REGISTRY_LAST_UPDATED` |
| CorePass identifiers | FREE | `BUSINESS_WALLET_ADDRESS`, `BUSINESS_CNS_DOMAIN` |

`BUSINESS_CNS_DOMAIN` can't be answered yet. A request that names it reports `answerable: false` for it.

## Company documents {#company-documents}

The first group returns the **verification verdict** about a document, not the file. All are tier `C2`:

`BUSINESS_INCORPORATION_DOCUMENT`, `BUSINESS_REGISTRY_EXTRACT_DOCUMENT`, `BUSINESS_ARTICLES_OF_ASSOCIATION_DOCUMENT`, `BUSINESS_SHAREHOLDER_REGISTRY_DOCUMENT`, `BUSINESS_PROOF_OF_ADDRESS_DOCUMENT`, `BUSINESS_DIRECTORS_REGISTRY_DOCUMENT`, `BUSINESS_GOOD_STANDING_CERT_DOCUMENT`, `BUSINESS_INCUMBENCY_CERT_DOCUMENT`, `BUSINESS_INFORMATION_STATEMENT_DOCUMENT`, `BUSINESS_PARTNERSHIP_AGREEMENT_DOCUMENT`, `BUSINESS_POWER_OF_ATTORNEY_DOCUMENT`, `BUSINESS_PROOF_OF_NATURE_OF_BUSINESS_DOCUMENT`, `BUSINESS_REGULATORY_LICENSE_DOCUMENT`, `BUSINESS_SELF_DECLARATION_FORM_DOCUMENT`, `BUSINESS_TRADE_LICENSE_DOCUMENT`, `BUSINESS_TRUST_AGREEMENT_DOCUMENT`, `BUSINESS_TRANSPARENCY_REGISTRY_EXTRACT_DOCUMENT`.

The second group returns a **link to the file**, which you [fetch with your API key](./data-requests.md#fetch-a-document). All are tier `C2`:

`BUSINESS_INCORPORATION_DOCUMENT_IMAGE_URL`, `BUSINESS_REGISTRY_EXTRACT_DOCUMENT_IMAGE_URL`, `BUSINESS_ARTICLES_OF_ASSOCIATION_DOCUMENT_IMAGE_URL`, `BUSINESS_SHAREHOLDER_REGISTRY_DOCUMENT_IMAGE_URL`, `BUSINESS_PROOF_OF_ADDRESS_DOCUMENT_IMAGE_URL`.

## Verification state {#verification-state}

CorePass's own findings about the business. All are tier `C`:

`BUSINESS_REGISTRY_CHECKED_AT`, `BUSINESS_VERIFICATION_STATUS`, `BUSINESS_VERIFICATION_LEVEL`, `BUSINESS_VERIFIED_AT`, `BUSINESS_VERIFICATION_EXPIRES_AT`, `BUSINESS_REGISTRY_ANSWER`, `BUSINESS_VERIFIED`, `BUSINESS_PROVIDER_REVIEW_ANSWER`, `BUSINESS_PROVIDER_REJECT_TYPE`, `BUSINESS_PROVIDER_REJECT_LABELS`, `BUSINESS_PROVIDER_REVIEW_STATUS`, `BUSINESS_PROVIDER_MODERATION_COMMENT`, `BUSINESS_COMPANY_DATA_STEP_VERDICT`, `BUSINESS_COMPANY_DOCUMENTS_STEP_VERDICT`, `BUSINESS_COMPANY_BENEFICIARIES_STEP_VERDICT`, `BUSINESS_PROVIDER_RISK_LABELS`.

## Screening {#screening}

| Field | Tier | Price (CHF) |
| --- | --- | ---: |
| `BUSINESS_SANCTIONS_SCREENING` | `E_SANCTIONS` | 8.00 |
| `BUSINESS_PEP_SCREENING` | `E_PEP` | 8.00 |
| `BUSINESS_ADVERSE_MEDIA_SCREENING` | `E_ADVERSE_MEDIA` | 10.00 |
| `BUSINESS_AML_VERDICT` | `E_AML_VERDICT` | 5.00 |
| `BUSINESS_AML_DETAIL` | `E_AML_DETAIL` | 20.00 |
| `BUSINESS_ONGOING_MONITORING` | `E_MONITORING` | 10.00 |

A field without a result is not released and not charged.

## Directors (PII) {#directors-pii}

Natural persons. **Requires `kyb:pii`.** All are tier `D`. Each director answers separately. See [Multiple people answering one field](./webhooks.md#multiple-people-answering-one-field).

`BUSINESS_DIRECTOR_NAME`, `BUSINESS_DIRECTOR_FIRST_NAME`, `BUSINESS_DIRECTOR_LAST_NAME`, `BUSINESS_DIRECTOR_DOB`, `BUSINESS_DIRECTOR_NATIONALITY`, `BUSINESS_DIRECTOR_COUNTRY`, `BUSINESS_DIRECTOR_POSITION`, `BUSINESS_DIRECTOR_EMAIL`, `BUSINESS_DIRECTOR_PHONE`, `BUSINESS_DIRECTOR_VERIFICATION_STATUS`, `BUSINESS_DIRECTOR_ROLE`, `BUSINESS_DIRECTOR_STATUS`, `BUSINESS_DIRECTOR_APPOINTED_ON`, `BUSINESS_DIRECTOR_CORRESPONDENCE_ADDRESS`, `BUSINESS_DIRECTOR_MIDDLE_NAME`, `BUSINESS_DIRECTOR_ID_NUMBER`, `BUSINESS_DIRECTOR_POSITION_HELD`, `BUSINESS_DIRECTOR_TYPE`, `BUSINESS_DIRECTOR_DIRECT_OWNERSHIP_PERCENTAGE`.

As declared by the business:

`BUSINESS_DECLARED_DIRECTOR_FIRST_NAME`, `BUSINESS_DECLARED_DIRECTOR_LAST_NAME`, `BUSINESS_DECLARED_DIRECTOR_DOB`, `BUSINESS_DECLARED_DIRECTOR_NATIONALITY`, `BUSINESS_DECLARED_DIRECTOR_COUNTRY`, `BUSINESS_DECLARED_DIRECTOR_POSITION`, `BUSINESS_DECLARED_DIRECTOR_EMAIL`, `BUSINESS_DECLARED_DIRECTOR_PHONE`, `BUSINESS_DECLARED_DIRECTOR_MIDDLE_NAME`, `BUSINESS_DECLARED_DIRECTOR_TIN`, `BUSINESS_DECLARED_DIRECTOR_TAX_RESIDENCE_COUNTRY`.

## Beneficial owners / UBOs (PII) {#ubos-pii}

Natural persons. **Requires `kyb:pii`.** All are tier `D`.

`BUSINESS_UBO_NAME`, `BUSINESS_UBO_FIRST_NAME`, `BUSINESS_UBO_LAST_NAME`, `BUSINESS_UBO_DOB`, `BUSINESS_UBO_NATIONALITY`, `BUSINESS_UBO_COUNTRY`, `BUSINESS_UBO_EMAIL`, `BUSINESS_UBO_PHONE`, `BUSINESS_UBO_DIRECT_OWNERSHIP_PERCENTAGE`, `BUSINESS_UBO_INDIRECT_OWNERSHIP_PERCENTAGE`, `BUSINESS_UBO_NATURE_OF_CONTROL`, `BUSINESS_UBO_VERIFICATION_STATUS`, `BUSINESS_UBO_TYPE`, `BUSINESS_UBO_BENEFICIAL_OWNERSHIP_PERCENTAGE`, `BUSINESS_UBO_DEGREE_OF_SEPARATION`, `BUSINESS_UBO_STATUS`, `BUSINESS_UBO_NOTIFIED_ON`, `BUSINESS_UBO_CORRESPONDENCE_ADDRESS`, `BUSINESS_UBO_MIDDLE_NAME`, `BUSINESS_UBO_SHARE_AMOUNT`, `BUSINESS_UBO_ID_NUMBER`, `BUSINESS_UBO_POSITION_HELD`, `BUSINESS_UBO_ROLE`, `BUSINESS_UBO_OCCUPATION`, `BUSINESS_UBO_APPOINTED_ON`.

As declared by the business:

`BUSINESS_DECLARED_UBO_FIRST_NAME`, `BUSINESS_DECLARED_UBO_LAST_NAME`, `BUSINESS_DECLARED_UBO_DOB`, `BUSINESS_DECLARED_UBO_NATIONALITY`, `BUSINESS_DECLARED_UBO_COUNTRY`, `BUSINESS_DECLARED_UBO_EMAIL`, `BUSINESS_DECLARED_UBO_PHONE`, `BUSINESS_DECLARED_UBO_DIRECT_OWNERSHIP_PERCENTAGE`, `BUSINESS_DECLARED_UBO_MIDDLE_NAME`, `BUSINESS_DECLARED_UBO_ROLES`, `BUSINESS_DECLARED_UBO_TIN`, `BUSINESS_DECLARED_UBO_TAX_RESIDENCE_COUNTRY`.

## Other associated parties (PII) {#parties-pii}

People and companies linked to the business in another role, such as shareholders or representatives. **Requires `kyb:pii`.** All are tier `D`. Their `subject_type` is `PARTY`.

`BUSINESS_PARTY_ROLES`, `BUSINESS_PARTY_VERIFICATION_STATUS`, `BUSINESS_PARTY_REJECT_LABELS`, `BUSINESS_PARTY_ENTITY_TYPE`, `BUSINESS_PARTY_IN_REGISTRY`.

As declared by the business:

`BUSINESS_DECLARED_PARTY_ROLES`, `BUSINESS_DECLARED_PARTY_FIRST_NAME`, `BUSINESS_DECLARED_PARTY_MIDDLE_NAME`, `BUSINESS_DECLARED_PARTY_LAST_NAME`, `BUSINESS_DECLARED_PARTY_DOB`, `BUSINESS_DECLARED_PARTY_NATIONALITY`, `BUSINESS_DECLARED_PARTY_COUNTRY`, `BUSINESS_DECLARED_PARTY_EMAIL`, `BUSINESS_DECLARED_PARTY_PHONE`, `BUSINESS_DECLARED_PARTY_SHARE_SIZE`, `BUSINESS_DECLARED_PARTY_TIN`, `BUSINESS_DECLARED_PARTY_TAX_RESIDENCE_COUNTRY`, `BUSINESS_DECLARED_PARTY_COMPANY_NAME`, `BUSINESS_DECLARED_PARTY_REGISTRATION_NUMBER`, `BUSINESS_DECLARED_PARTY_ADDRESS`.

## Declared company fields {#declared-fields}

Stated by the business itself and **never independently verified**. Use them when you want the business's own statement rather than a registry fact.

| Area | Tier | Fields |
| --- | --- | --- |
| Company | A | `BUSINESS_DECLARED_LEGAL_NAME`, `BUSINESS_DECLARED_TRADE_NAME`, `BUSINESS_DECLARED_REGISTRATION_NUMBER`, `BUSINESS_DECLARED_INCORPORATION_COUNTRY`, `BUSINESS_DECLARED_INCORPORATION_DATE`, `BUSINESS_DECLARED_COMPANY_TYPE`, `BUSINESS_DECLARED_REGISTRATION_LOCATION`, `BUSINESS_DECLARED_LEI_CODE`, `BUSINESS_DECLARED_APPLICANT_POSITION` |
| Company | B | `BUSINESS_DECLARED_CONTROL_SCHEME`, `BUSINESS_DECLARED_TAX_ID` |
| Addresses | A | `BUSINESS_DECLARED_ADDRESS_STREET`, `BUSINESS_DECLARED_ADDRESS_SUB_STREET`, `BUSINESS_DECLARED_ADDRESS_CITY`, `BUSINESS_DECLARED_ADDRESS_STATE`, `BUSINESS_DECLARED_ADDRESS_ZIP_CODE`, `BUSINESS_DECLARED_ADDRESS_COUNTRY` |
| Addresses | B | `BUSINESS_DECLARED_LEGAL_ADDRESS`, `BUSINESS_DECLARED_POSTAL_ADDRESS` |
| Contact | B | `BUSINESS_DECLARED_WEBSITE`, `BUSINESS_DECLARED_EMAIL`, `BUSINESS_DECLARED_PHONE` |
| Statements about missing data | A | `BUSINESS_DECLARED_NO_UBOS`, `BUSINESS_DECLARED_NO_SHAREHOLDERS`, `BUSINESS_DECLARED_SKIPPED_PARTY_TYPES`, `BUSINESS_DECLARED_NO_DOCUMENTS` |

## Retired names {#retired-names}

These names were removed and are rejected with `422 retired_field`: `BUSINESS_REGISTRATION_LOCATION`, `BUSINESS_CONTROL_SCHEME`, `BUSINESS_LEI_CODE`, `BUSINESS_DECLARED_DIRECTOR_NAME`, `BUSINESS_DECLARED_UBO_NAME`, `BUSINESS_DECLARED_UBO_INDIRECT_OWNERSHIP_PERCENTAGE`, `BUSINESS_DECLARED_UBO_NATURE_OF_CONTROL`. Where a `BUSINESS_DECLARED_*` counterpart exists, use that.
