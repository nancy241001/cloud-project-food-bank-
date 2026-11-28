# Floci S3 export evidence

Captured: 2026-11-26 from private bucket `foodbank-inventory-exports`.

| Property | Sanitized actual result |
|---|---|
| Object key | `inventory/current-stock-1795696014833-actor-2.csv` |
| Content type | `text/csv; charset=utf-8` |
| Content length | `1067` bytes |
| Server-side encryption | `AES256` |
| Last modified | `2026-11-26T12:26:54Z` |

The object metadata check passed. The CSV body was not copied into evidence, so donor details and
other record content are not present here.

## Unsigned access investigation and retest

Tested on 2026-11-28 against the pinned Floci 2.4.0 image at
`http://127.0.0.1:4566`. Raw unsigned requests contained no credentials, `Authorization` header,
or signed query parameters. Response bodies were not printed or retained in this evidence.

### Inventory bucket configuration

Signed, read-only inspection showed:

- no bucket policy (`NoSuchBucketPolicy`), which provides no public allow;
- bucket ACL: owner canonical user `FULL_CONTROL` only;
- object ACL: owner canonical user `FULL_CONTROL` only; and
- Public Access Block: `BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, and
  `RestrictPublicBuckets` all `true`.

The bucket and object were therefore configured private. The initial unsigned object GET and
bucket-list GET nevertheless both returned `200` because the Compose configuration omitted
`FLOCI_SERVICES_S3_ENFORCE_AUTH`. Floci documents this setting as defaulting to `false`; its S3
authorization documentation states that policy and ACL evaluation for anonymous callers is active
when the setting is enabled. The running image reported version `2.4.0` and source revision
`9be236e2890c2042a6bb819f1a9228be996acd90`.

Implementation references:

- <https://github.com/floci-io/floci/blob/main/README.md#configuration>
- <https://github.com/floci-io/floci/blob/main/docs/services/s3.md#configuration>

### Controlled reproduction

An isolated synthetic bucket was created with owner-only ACLs and all four Public Access Block
settings enabled. With Floci's default S3 authorization setting, unsigned bucket listing and object
GET both returned `200`. After enabling `FLOCI_SERVICES_S3_ENFORCE_AUTH=true`, the same controlled
test returned `403` for both operations. The synthetic object and bucket were then deleted.

### Retest after configuration fix

`infra/floci/compose.yaml` now enables `FLOCI_SERVICES_S3_ENFORCE_AUTH=true`. The Floci container
was recreated without deleting its persistent data.

| Request | Before fix | After fix | Result |
|---|---:|---:|---|
| Unsigned GET of existing object `inventory/current-stock-1795696014833-actor-2.csv` | `200` | `403` | Access denied |
| Unsigned bucket list for `foodbank-inventory-exports` | `200` | `403` | Access denied |
| Signed owner HEAD of the existing object | Not applicable | `200` | Authorized access preserved |
| Signed owner bucket listing | Not applicable | `200` | Authorized access preserved; one object found |

The result verifies the intended private-access behavior in the corrected Floci configuration. It
does not replace an AWS production security review, but the earlier `200` responses are no longer
attributed generically to the emulator: they were caused by Floci's documented authorization flag
being left at its backward-compatible default.
