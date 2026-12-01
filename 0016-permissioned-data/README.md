# 0016 Atproto Spaces

*This proposal describes the beta release of Atproto Spaces. It is intended for production use but has seen limited deployment. Details may still change as we get feedback from initial production deployments, though we'll aim to keep changes backwards compatible.*

For discussion, head to the [community forum](https://discourse.atmosphere.community/c/wg/privatedatawg/16).

For a friendlier introduction to the problem space and deeper analysis of design decisions made along the way, see the [permissioned data diary](https://dholms.leaflet.pub/) blog posts and specifically [Reintroducing Spaces](https://dholms.leaflet.pub/3mu3p3ldwrc26).

Lexicons and a reference implementation can be viewed in the [atproto](https://github.com/bluesky-social/atproto) repo.

## Introduction

[AT Protocol](https://atproto.com) (atproto) is a foundation for building social applications on shared, user-owned data.

In the public broadcast protocol, users publish records into a repository on their PDS, and applications crawl those repositories to build views. Records are signed, redistributable, and universally addressable, with authority resting in the DID that publishes a record.

This document specifies **atproto spaces**, an additional data and sync protocol for data with an access perimeter. The protocol serves modalities such as:

- **Personal data**: bookmarks, mutes, drafts
- **Gated content**: paid newsletters, subscriber-only posts
- **Socially shared**: private posts, stories
- **Groups**: private forums, communities, group chats

Atproto spaces share the abstract shape of public broadcast. They retain DID-based authority, per-user repositories, lexicon-typed records, and the general flow of applications crawling PDSes to build views. However, they have their own repository format, sync mechanism, addressing scheme, and resolution path. Public broadcast is built for open distribution (signed, archival, rebroadcastable) while atproto spaces are built for party-to-party transmission within an access boundary.

Atproto spaces provide **access control, not confidentiality**. They are [not end-to-end encrypted](https://dholms.leaflet.pub/3meluqcwky22a). Services (both PDSes and authorized applications) can read the data they handle, which is required for server-side features such as search, indexing, notifications, aggregation, and moderation. E2EE is a separate concern that may be layered on top by an application and is out of scope in this proposal.

### Relationship to public broadcast

| | Public broadcast | Atproto spaces |
|---|---|---|
| Unit of data | Record in a repo | Record in a space repo |
| Repo scope | One repo per user | One space repo per (user, space) |
| Record authority | User DID | User DID |
| Addressed under | User DID | Space authority DID |
| Commit | Merkle Search Tree root | LtHash set-hash digest |
| Commit authenticity | Signature | HMAC |
| Addressing | Traditional `at://` URI | `at:space/` URI |
| Access | Public | Gated by space credential |

### Terminology

- **Space**: an authorization and sync boundary for a set of records, identified by an `(authority, type, skey)` triple.
- **Space repo**: one user's records within one space, with a cryptographic commit, hosted on that user's PDS.
- **Repo host**: a service that stores and serves users' space repos.
- **Space host**: a service that answers for a space as a whole, issuing credentials, enumerating writers, and routing notifications.
- **Space authority**: the DID at the root of a space, which resolves to the space host and the key material for issuing credentials.
- **Space credential**: a token issued by the space authority that grants read access to a space, bound to a key held by the application it was issued to.
- **Delegation token**: a token issued by a user's PDS that an application exchanges with a space authority for a space credential.
- **Client attestation**: a token signed by an application's own client authentication key, proving the application's identity to a space authority. Required only when a space gates on client app identity.
- **Syncer**: an application that keeps its own copy of a space in sync by pulling from repo hosts.

A PDS fulfills both the roles of a **repo host** and a **space host**. However, these roles are discussed separately because they do not necessarily need to be filled by a PDS. A space repo or a space may be hosted by any service that implements the [required APIs](#xrpc-api).

## Spaces

A **space** is an authorization and sync boundary representing a shared social context. A space may include many different types of records from many users. The space does not colocate records on a single network host. Instead, each user stores their own records for a given space in a [space repo](#space-repos) on their own repo host. A space is the aggregation of these per-user repos across the network: an application presenting a space pulls each member's repo from its host, assembles the view, and applies access control to requesting users.

Each space is identified by three values:

1. **space authority**: a DID, the root of authority for the space
2. **space type**: an NSID describing the modality of the space
3. **space key** (`skey`): a string distinguishing spaces of the same space type under the same space authority

Reading or syncing a space requires a **space credential** signed by the declared signing key of the space authority and [bound to a key](#credential-key-binding) held by the application. The space authority decides whether to issue one based on the requesting user and client application. The protocol does not define how that decision is made and carries no member list (see [Access Control](#access-control)). Spaces scale from a single user's personal data (e.g. bookmarks) to communities of millions of users.

### Addressing

A record in a space is addressed by a URI with a fixed `at:space/` prefix:

```
at:space/{spaceDid}/{spaceType}/{skey}/{authorDid}/{collection}/{rkey}
```

| Component | Type | Description |
|---|---|---|
| `spaceDid` | DID | Space authority DID |
| `spaceType` | NSID | Space type |
| `skey` | string | Space key |
| `authorDid` | DID | DID of the record's author |
| `collection` | NSID | Record collection |
| `rkey` | string | Record key |

`spaceDid` and `authorDid` must be DIDs. Unlike the authority of a public `at://` URI, neither may be a handle.

Space URIs reuse the `at` scheme, with a `space/` prefix in place of the `//` authority. Public broacast URIs may later move to a matching form (e.g. `at:global/`) at the discretion of the [IETF working group](https://datatracker.ietf.org/group/atp/about/), but public `at://` URIs will remain supported indefinitely. There is no `at://` form of a space URI.

A space URI references either a **space** (segments through `skey`) or a **record in a space** (all segments through `rkey`). No other lengths are currently valid, e.g. a URI ending at `spaceDid` or `collection`.

```
Space:  at:space/{spaceDid}/{spaceType}/{skey}
Record: at:space/{spaceDid}/{spaceType}/{skey}/{authorDid}/{collection}/{rkey}
```

Both forms are valid under the existing `at-uri` Lexicon string format. A new `space-ref` format is defined for references to just a space (includes segments up to `skey` and no more).

### Space authority

A space's **authority** is the DID at the root of the space and the issuer of its [credentials](#access-control). It may be a user's own DID as for personal data such as bookmarks or mutes. Or it may be a dedicated DID which lets a shared space transfer between users independently of any individual account.

A space authority is resolved like any other atproto account. Its `#atproto_pds` service endpoint is the space host, and its `#atproto` key signs the space's credentials and any service auth it sends as the authority.

### Space type

A space's **type** is an NSID that names its modality and resolves to a [space type declaration](#space-type-declarations). It identifies the kind of data a space holds before any network resolution, much as a collection NSID does in public atproto. Because a type names a concrete modality, every space is some specific kind of space rather than a generic container.

The type is also the **OAuth consent boundary**. Access is granted to a user by type, e.g. "access to your AtmoBoards forums" (see [OAuth scopes](#oauth-scopes)).

### Space type declarations

A space type NSID resolves to a **space type declaration**: a Lexicon definition with `"type": "space"`.

```json
{
  "lexicon": 1,
  "id": "com.atmoboards.forum",
  "defs": {
    "main": {
      "type": "space",
      "description": "A discussion forum",
      "key": "any",
      "title": "AtmoBoards Forum",
      "title:lang": { "es": "Foro AtmoBoards", "ja": "AtmoBoards 掲示板" },
      "collections": ["com.atmoboards.thread", "com.atmoboards.reply", "org.example.reaction"]
    }
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | `"space"` | yes | Marks this as a space type declaration. Must be the `main` definition. |
| `description` | string | no | Description of the space type for developers. Not shown to users. |
| `key` | string | yes | Specifies the recommended space key type (similar to [record key types](https://atproto.com/specs/record-key#record-key-type-tid)) |
| `title` | string | no | Short human-readable name for the space type, shown to users on consent screens. At most 64 characters. |
| `title:lang` | map<lang, string> | no | Localized `title` values by language code. |
| `collections` | array of NSID | yes | Collections clients should expect in a space of this type. |

The `collections` field is the default `collection` set for a [`space:` permission](#oauth-scopes) for spaces of this type. This can impact which records can be read and written to by default, though clients may request broader permissions beyond this set. The `collections` field may *not* include a wildcard (`*`). As shown in the example above, the `collections` field may contain record types from any NSID domain, not only those under the same domain authority as the space type NSID.

Note that all spaces may contain records of any type (any collection), not only those listed in the space type declaration.

Space type declarations can be updated, and the default collection changes will be reflected in existing client OAuth sessions. See [OAuth Scopes](#oauth-scopes) section below.

### Space key (skey)

The **space key** (`skey`) is a string distinguishing spaces of the same type under the same authority, analogous to a record key (`rkey`): a slug, a TID, a cryptographic identifier, or a reserved string such as `self`. Maximum length 512 bytes with the same syntax requirements as an `rkey`.

## Access control

Reading a space is gated by a **space credential** issued by the space authority.

The authority can base its decision on two signed assertions:

- **which user** is being acted for: established by a **delegation token** minted by the user's PDS
- **which application** is acting: established by a **client attestation** signed by the application itself

A space authority may require either assertion, both, or neither. The authority MUST NOT reject a request solely because it includes a valid assertion that the space does not require. Spaces may offer public access by requiring neither (e.g. a [`memberspace`](#memberspace) with `publicRead`), though syncing applications must still obtain a space credential.

An application requests a credential by presenting any required assertions to the space authority. The authority decides whether to issue the credential. The protocol does not define the decision procedure; it is determined by the space's [`policy`](#space-policy) (for the policies every PDS supports, see [Baseline policies](#baseline-policies)).

These requirements are generally communicated at the application layer, but may also be discoverable from the error type returned when a required assertion is missing.

### Credential key binding

A credential provides access to a whole space. As a bearer token, a credential would become a shared secret: any repo host given a credential in order to serve one repo could turn around and replay it against every other repo host in the space, to sync a repo that it should not necessarily have access to. Therefore, each space credential is bound at issuance to a key held by the syncer, and each request using the credential carries a signature made by that key over both the credential and its audience DID.

The construction uses [HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421) alongside the `cnf.kid` confirmation method defined by [RFC 7800](https://www.rfc-editor.org/rfc/rfc7800#section-3.4). The application supplies a P-256 `did:key` when [authorizing space sync](#authorizing-space-sync). The space authority places it in the space credential as `cnf.kid`, and each service receiving the credential verifies that the accompanying HTTP Message Signature is made by that key.

The application should generate a new keypair each time it requests a new space credential. The private key need only be retained for the lifetime of the space credential and should be discarded when the credential expires or is deleted.

Signatures use the `ecdsa-p256-sha256` algorithm defined by [RFC 9421 Section 3.3.4](https://www.rfc-editor.org/rfc/rfc9421#section-3.3.4). If an `alg` parameter is present, it MUST be `ecdsa-p256-sha256`. The signature value is the 64-octet concatenation `r || s`, with each integer encoded as a zero-padded 32-octet big-endian value. This is the same binary encoding used by atproto commit signatures. Unlike atproto commit signatures, low-S normalization is not required, and verifiers MUST accept both low-S and high-S signatures.

### Delegation token

A **delegation token** proves that an application is acting on a user's behalf when it asks an authority for a space credential. The user's PDS mints it, requested through [`com.atproto.space.getDelegationToken`](#xrpc-api). It asserts only the delegation from user to application. Whether the user is a member of the space is the authority's determination, and the delegation token says nothing about it. The token is single-use, short-lived (default 60 seconds), and addressed (`aud`) to the space authority.

A client app session can only request a delegation token for a space it has been authorized to access. The application must hold a covering [`space:` OAuth scope](#oauth-scopes) (specifically a `read` grant, which confers access to `getDelegationToken`).

A delegation token is structurally similar to an atproto [service auth token](https://atproto.com/specs/xrpc), but it differs in a few ways that make it its own credential class rather than an interchangeable one:
- The `typ` field in the header is set to `atproto-space-delegation+jwt`.
- It does not include an `lxm` claim.
- It is bound to a target space through the `sub` claim.

Example JWT header and payload (before base64url encoding and signing):

```json
{
  "typ": "atproto-space-delegation+jwt",
  "alg": "ES256K", // or ES256
  "kid": "#atproto" // Key Identifier - MUST be "#atproto"
}
{
  "iss": "did:example:user_did", // User DID
  "sub": "at:space/did:example:space_did/com.example.space_type/space_key", // Space being requested
  "aud": "did:example:space_did#atproto_pds", // Space host (service fragment of the authority DID)
  "iat": 1738368000, // Issued-at (unix seconds)
  "exp": 1738368060, // iat + 60 (60 seconds)
  "jti": "f47ac10b58cc4372a5670e02b2c3d479" // random nonce
}
```

The delegation token asserts only the user-to-app delegation; it says nothing about which application is acting. App identity is established independently by the [client attestation](#client-attestation), which the authority verifies itself. When a space requires both, they are presented together but signed by different parties and evaluated independently.

The signature for the delegation token is computed using the regular JWT process, using the account's signing key. For more details, see the [Inter-Service Authentication](https://atproto.com/specs/xrpc#inter-service-authentication-jwt) section of the AT Protocol spec.

### Client attestation

A **client attestation** is a short-lived, single-use JWT that the application presents to the space authority (alongside the delegation token, if any) to identify itself, when the space requires it. It is structurally a `private_key_jwt` [client assertion](https://atproto.com/specs/oauth), the same shape an atproto confidential client already presents to its authorization server, but addressed to the space authority rather than to the PDS.

```json
{
  "typ": "atproto-client-attestation+jwt",
  "alg": "ES256",
  "kid": "key-1" // Key id from the client's published JWKS
}
{
  "iss": "https://app.example.com/client-metadata.json", // The client_id
  "sub": "https://app.example.com/client-metadata.json", // The client_id (== iss)
  "aud": "did:example:space_did#atproto_pds", // Space host being asked for a credential
  "iat": 1738368000, // Issued-at (unix seconds)
  "exp": 1738368060, // short-lived
  "jti": "b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8" // random nonce, replay protection
}
```

The authority verifies the attestation by resolving `iss` (the `client_id`) to the client's `client-metadata.json`, fetching its published JWKS (`jwks` or `jwks_uri`), and verifying the signature against the key in that JWKS identified by the attestation's `kid`.

### Space credential

A **space credential** is the token an application presents to a repo host to read a repo in a space. The authority mints it on request, in exchange for whichever [assertions](#access-control) the space requires, through [`com.atproto.space.authorizeSpaceSync`](#xrpc-api). It is short-lived (default 10 minutes, maximum 60 minutes) and signed by the [space authority's](#space-authority) signing key, so any repo host can verify it against the authority's key without contacting the authority.

A space credential is multi-use. A single credential is intended to be reused across every repo host serving a repo in the space as well as against a given host for repeated requests, until it expires.

A space credential resembles a [space delegation token](#delegation-token), differing in these ways:

- The `typ` field in the header is set to `atproto-space-credential+jwt`.
- It is signed by the space authority rather than the user.
- It has no `aud`: it is presented to any repo host serving a repo in the space, not to a single recipient.
- It carries a `cnf.kid` claim, binding it to a key held by the application.

Example JWT header and payload (before base64url encoding and signing):

```json
{
  "typ": "atproto-space-credential+jwt",
  "alg": "ES256K", // or ES256
  "kid": "#atproto" // Key Identifier - MUST be "#atproto"
}
{
  "iss": "did:example:space_did", // Space authority DID
  "sub": "at:space/did:example:space_did/com.example.space_type/space_key", // Space the credential reads
  "cnf": {
    "kid": "did:key:zDna..." // did:key identifying the bound key
  },
  "iat": 1738368000, // Issued-at (unix seconds)
  "exp": 1738368600, // iat + 600 (10 minutes)
  "jti": "9f8e7d6c5b4a3210fedcba9876543210" // random unique identifier, used for revocation
}
```

The signature for the space credential is computed using the regular JWT process, using the space authority's signing key.

#### Authorizing space sync

An application gets a space credential by calling `authorizeSpaceSync` on the space host, and calls it again to reauthorize before the credential expires. The key to bind, along with any delegation token and client attestation, is passed in the request body:

```json
{
  "space": "at:space/did:example:space_did/com.example.space_type/space_key",
  "credentialKey": "did:key:zDna...", // required, P-256 did:key to bind the credential to
  "delegationToken": "eyJ...", // optional, when the space requires it
  "clientAttestation": "eyJ...", // optional, when the space requires it
  "notify": { // optional, to register for write notifications
    "endpoint": "https://syncer.example.com",
    "token": "kq7Vx2Rj9mPzL4wN8tBcY1hF6sDgE3aQoU5iZ0nKpWe"
  }
}
```

On authorization, the space host uses `credentialKey` as the space credential's `cnf.kid`. If `notify` is included, the space host also registers that endpoint for [write notifications](#registering-for-notifications).

The response contains the `credential` and the space's current `spaceRev`.

#### Presenting a space credential

When using the space credential to make authorized requests, the space credential is presented in `Authorization` using the `Atproto-Space-Credential` scheme alongside an HTTP Message Signature over both the `Authorization` header and the `Atproto-Space-Audience` header:

```http
Authorization: Atproto-Space-Credential <space-credential>
Atproto-Space-Audience: did:plc:repoOwner
Signature-Input: sig=("authorization" "atproto-space-audience");tag="atproto-space-credential"
Signature: sig=:wNmSUA...:
```

When syncing a repository, `Atproto-Space-Audience` is the DID of the account that the repo belongs to. If the space credential is being used to make a request against the space host, then `Atproto-Space-Audience` is the space authority DID.

A host receiving a space credential MUST validate the authorization token and HTTP Message Signature, including:

- require an `Authorization` header using the `Atproto-Space-Credential` scheme and an `Atproto-Space-Audience` header
- validate the space credential, including its type, issuer, signature, subject space, and expiration
- require exactly one signature with `tag` set to `atproto-space-credential`
- require its covered component list to be exactly `("authorization" "atproto-space-audience")`, in that order
- if the signature has a `keyid` parameter, require it to equal the space credential's `cnf.kid`
- require the space credential's `cnf.kid` to be a P-256 `did:key`
- verify the signature against `cnf.kid` using `ecdsa-p256-sha256`
- verify that `Atproto-Space-Audience` equals the audience DID derived from the request

The host finds the signature by its `tag` rather than its label, since intermediaries may relabel signatures. Any other signature parameters are ignored.

The signature does not bind the HTTP method or URI. It MAY be reused with the same authorization token and audience DID until the token expires. Replay against the same audience is allowed.

As with any HTTP authentication scheme, a host recognizes the `Atproto-Space-Credential` scheme regardless of case (e.g. `atproto-space-credential` is also accepted). This applies only to recognizing the scheme. The signature base is always computed over the `Authorization` field value exactly as received, with no case normalization.

### Credential flow

Steps 1–2 may be skipped when no delegation token is needed.

```
┌──────┐          ┌────────────┐          ┌─────────────┐          ┌─────────────────┐
│ User │          │ User's PDS │          │ Application │          │ Space Authority │
└───┬──┘          └──────┬─────┘          └──────┬──────┘          └────────┬────────┘
    │                    │                       │                          │
    ├── OAuth consent ───►                       │                          │
    │                    ├───── OAuth token ─────►                          │
    │                    │                       │                          │
    │                    ◄─ getDelegationToken ──┤                          │
    │                    ├── delegation token ───►                          │
    │                    │                       │   authorizeSpaceSync     │
    │                    │                       ├─(token [+ attestation])─►│
    │                    │                       │◄──── space credential ───┤
```

1. The user authorizes the application via OAuth.
2. The application calls `com.atproto.space.getDelegationToken` on the user's PDS, receiving a delegation token.
3. The application requests a credential from the space authority via `com.atproto.space.authorizeSpaceSync`, supplying the key to bind the credential to, and a delegation token and client attestation as required by the space.
4. The authority verifies what it received and, on authorization, returns a space credential bound to the supplied key.
5. The application reads the repo from each member's repo host with the credential and an [HTTP Message Signature](#presenting-a-space-credential) addressed to the repo owner DID.

An application serving several users of a space does not necessarily need to maintain a space credential for each user. It may obtain its credential using any one user's session. If the space requires a delegation token and the application loses all OAuth sessions for that space, it can no longer reauthorize. How an application decides which of its users may see a space is discussed under [Access control in applications](#access-control-in-applications).

### Credential expiration and revocation

Short expiration is the primary revocation mechanism for space credentials. When an authority stops authorizing an application, or the application no longer has any authorized user's session available for a space that requires a delegation token, it can no longer reauthorize and its outstanding credentials expire after their remaining lifetime (generally 10 minutes).

For cases that call for faster revocation, an authority MAY send `com.atproto.space.notifyCredentialsRevoked` to repo hosts serving repos in the space. The notification identifies one or more outstanding credentials by `jti`. A repo host MUST reject a credential whose `jti` has been revoked for that space and retain the revocation for at least 60 minutes, after which no credential with that `jti` can remain valid. The method is authenticated with service auth from the space authority addressed to the DID of an account whose repo the receiving host serves.

For large spaces with many participants, revocation is more costly and less necessary. For smaller spaces, revocation may be more important but also fanout is less costly. The authority is in the best position to make this determination. Therefore, it is both the authority's responsibility and prerogative to fan out revocations. Revocation is idempotent so that the authority may safely retry delivery without creating another stored entry.

## Space repos

A **space repo** is one account's set of records within one space, generally stored on that user's own PDS. A user has one space repo per space it participates in. Abstractly, a space repo offers a similar interface to a public [atproto repository](https://atproto.com/specs/repository): a key/value mapping where keys are path names (a collection NSID and an rkey) and values are CBOR-encoded records. PDSes expose a CRUD interface for interacting with a user's space repos.

Each space repo is summarized by a **commit**, which lets a syncer check whether its copy matches the source without resyncing the whole repo. The commit (`com.atproto.space.defs#commit`) contains:

| Field | Type | Description |
|---|---|---|
| `ver` | integer | commit format version, currently `1` |
| `repo` | string | author DID of the repo |
| `space` | string | space URI (`at:space/authority/type/skey`) |
| `rev` | string | commit revision (TID) |
| `data` | bytes | `sha256` of the [LtHash state](#commit-digest) (32 bytes) |

### Repo lifecycle

A user's space repo is automatically created when they first write a record to that space. No separate repo-creation operation is needed. When the space authority is another DID, the user's PDS does not need to check whether the space exists before accepting the write. If the user is also the space authority (the space authority DID is the user's own DID), the space must already exist.

There is no space repo deletion operation. Instead, an empty space repo and a nonexistent one are treated as equivalent. Space repos are cleared rather than deleted because the repo needs to stay around in the writer set, and the host needs to answer sync requests with a valid commit showing that the records are gone.

A space repo can be cleared all at once with `com.atproto.space.clearRecords`. The host deletes every record, other than any [published](#publishing-to-readers) configuration records in the authority's repo, and advances the repo to a new `rev`. The empty LtHash state is all zeroes, so an empty repo's `data` is always `e5a00aa9991ac8a5ee3109844d84a55583bd20572ad3ffcd42792f3c36b183ad`. The host then simply clears the operation log and sends a [write notification](#write-notifications) to the space host.

Writing a record to the space again recreates the repo under the same rules above. Clearing a repo does not delete the space itself (see [Space deletion](#space-deletion)).

A repo host MAY garbage collect an empty space repo, discarding its commit and any other remaining state. This may happen as routine cleanup or during [account migration](#account-migration), where empty repos need not be carried over to the new host. The host SHOULD wait at least 72 hrs before collecting a cleared repo, to give the clear time to propagate to the space host and to syncers. Once collected, the host responds to requests for the repo as if it never existed, and syncers treat this the same as an empty repo. No write notification is sent on garbage collection.

### Commit digest

The digest in a commit is computed from a **set hash** over the records a repo currently contains. It is independent of write/delete order, so two repos with the same records always produce the same digest. Adding or removing a record is a single cheap operation, so a repo host maintains the set hash incrementally on each write.

The construction is [LtHash](https://eprint.iacr.org/2019/227), a homomorphic hash built on a lattice problem (and thus quantum-secure). A record is added to or removed from the digest with a single addition or subtraction rather than a recomputation over the whole repo.

The state is a fixed 2048-byte buffer, interpreted as 1024 little-endian unsigned 16-bit lanes.

Each record in the repo maps to one element, the UTF-8 bytes of `{collection}/{rkey}/{record_cid}`. As with the public repository, the components are currently limited to ASCII, so the encoding (though specified as UTF-8) is a no-op.

`record_cid` is the [DASL CID](https://dasl.ing/cid.html) of the record's encoded bytes, using the [DRISL](https://dasl.ing/drisl.html) codec, rendered as a string.

To **add** an element:

1. Expand the element to 2048 bytes with BLAKE3 in XOF (extendable-output) mode.
2. Read those bytes as 1024 little-endian `uint16` lanes.
3. Add each lane into the corresponding state lane, modulo 65536 (2^16, i.e. with wraparound)

To **remove** an element, perform the same process, but subtract its lanes instead (modulo 65536).

Both operations are commutative, so the state depends only on the current set of records, not the order of writes. The empty repo's state is all zeroes.

The commit's `data` is `sha256(state)`, a 32-byte digest of the 2048-byte buffer. The repo host maintains the full state. Only the digest is carried in a commit.

### Commit authenticity

Atproto roots authority in DIDs rather than network locations. Space repos therefore need a way to verify data against a key published in the author's DID document.

Unlike public broadcast data, permissioned data should not carry proof of authorship that survives a leak outside its access boundary, so space repos do not use signatures. Instead, the syncer and repo host establish an ephemeral shared secret, and the host uses it to compute a MAC (Message Authentication Code) over the commit or record. The syncer checks the MAC with the same secret. Since the syncer could have computed that MAC itself, it is unable to prove anything to anyone else.

MACs are not part of the serialized repo data. Instead, the host returns them as [HTTP headers](#requesting-a-mac) on its responses.

#### KEM key

Each account with space repos publishes a P-256 key in its DID document's `verificationMethod` array. The key is used to establish shared secrets using a **key encapsulation mechanism (KEM)**, hence the `#atproto_kem` name.

The entry MUST have:

- `id`: `{authorDid}#atproto_kem`
- `controller`: the author's DID
- `type`: `Multikey`
- `publicKeyMultibase`: the public key in [atproto multikey encoding](https://atproto.com/specs/did)

The repo host holds the private key. This should be a dedicated keypair rather than a reuse of the `#atproto` signing key.

#### Shared secret

For each request, the syncer and repo host need a fresh secret. The syncer derives one from the author's KEM public key and a new ephemeral keypair, and sends the ephemeral public key to the repo host. The repo host derives the same secret from the ephemeral public key and the author's KEM private key.

This uses the [secret export](https://www.rfc-editor.org/rfc/rfc9180#section-6.2) feature of HPKE ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)), a standard usually used to encrypt messages to a public key. Only the export feature is used here, so nothing is encrypted. The ciphersuite is DHKEM(P-256, HKDF-SHA256) with HKDF-SHA256 and the Export-only AEAD:

```
// HPKE base mode, with KEM 0x0010, KDF 0x0001, and AEAD 0xFFFF.
// info is a fixed label tying the secret to this protocol.

// on the syncer
enc, shared_secret = SendExportBase(author_public_key, info="atproto-mac", exporter_context="", L=32)

// on the repo host
shared_secret = ReceiveExportBase(enc, author_private_key, info="atproto-mac", exporter_context="", L=32)
```

With this ciphersuite, HPKE's `enc` is the syncer's ephemeral P-256 public key. The syncer sends it as the `keyid` of its [MAC request](#requesting-a-mac), encoded as a `did:key`. Note that HPKE encodes `enc` as an uncompressed point, while `did:key` uses the compressed form.

The syncer should derive a new `shared_secret` for every request, including retries and each page of a paginated response. The repo host does not enforce this. The repo host derives its copy after authorizing the request.

Implementers who would rather not depend on an HPKE library can follow the equivalent ECDH and HKDF steps in the [appendix](#appendix-shared-secret-without-hpke).

This KEM is not post-quantum secure. A future version may swap in a post-quantum KEM such as ML-KEM.

#### Requesting a MAC

Methods that return a [commit](#commit-mac) or a single [record](#record-mac) require a MAC when called with a space credential. MACs are [HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421) using the `hmac-sha256` algorithm defined by [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421#section-3.3.3), keyed with `shared_secret`. If an `alg` parameter is present, it MUST be `hmac-sha256`.

The syncer requests a MAC with an `Accept-Signature` header:

```http
Accept-Signature: mac=("atproto-space-commit";sf);keyid="did:key:zDna...";tag="atproto-space-commit"
```

`keyid` is the syncer's ephemeral P-256 public key as a `did:key`. `tag` identifies the MAC profile, which determines the covered header. The request may also include `alg`, but no other parameters.

The host ignores any requested signatures with other tags. It returns an error if `Accept-Signature` is missing or malformed, contains more than one request with the profile's tag, requests other parameters, or has an invalid key. Otherwise, it responds with the covered header and a signature using the requested label and parameters, and lists `Accept-Signature` in `Vary`:

```http
Atproto-Space-Commit: ver=1, repo="did:example:alice", space="at:space/did:example:forum/com.atmoboards.forum/general", rev="3mwcj3b6uak2f", data=:q3J0...=:
Signature-Input: mac=("atproto-space-commit";sf);keyid="did:key:zDna...";tag="atproto-space-commit"
Signature: mac=:AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8=:
Vary: Accept-Signature
```

Covered headers are [Structured Field Dictionaries](https://www.rfc-editor.org/rfc/rfc9651#section-3.2) and are signed with the `sf` flag, which indicates they must be normalized prior to signing.

The syncer checks the MAC the same way a host checks a [space credential's signature](#presenting-a-space-credential). It requires exactly one signature with the profile's `tag`, covering exactly the profile's header. If the signature has a `keyid`, it must match the request. If verification fails, syncers should refresh the author's DID document before retrying with a new keypair.

#### Commit MAC

`getLatestCommit`, `getRepo`, and `listRepoOps` responses carry a [commit](#space-repos). They use the `atproto-space-commit` profile, which covers an `Atproto-Space-Commit` header containing the commit's fields, as shown above.

The syncer checks that the header matches the commit in the response body, and that `repo` and `space` match the requested repo.

#### Record MAC

`getRecord` responses use the `atproto-space-record` profile, which covers an `Atproto-Space-Record` header containing the record's full [URI](#addressing) and CID. The syncer requests it with:

```http
Accept-Signature: mac=("atproto-space-record";sf);keyid="did:key:zDna...";tag="atproto-space-record"
```

And the host responds with:

```http
Atproto-Space-Record: uri="at:space/did:example:forum/com.atmoboards.forum/general/did:example:alice/com.atmoboards.thread/3mwcj3b6uak2f", cid="bafyrei..."
Signature-Input: mac=("atproto-space-record";sf);keyid="did:key:zDna...";tag="atproto-space-record"
Signature: mac=:ICEiIyQlJicoKSorLC0uLzAxMjM0NTY3ODk6Ozw9Pj8=:
Vary: Accept-Signature
```

The syncer checks that the URI matches the request, computes the CID of the returned record, and checks that it matches the header's CID.

### Repo serialization

A space repo is serialized as a [STAR file](https://dasl.ing/star.html). It is served by [`com.atproto.space.getRepo`](#xrpc-api) and is the transport for [full-state recovery](#full-state-recovery). Blobs are not included and are fetched separately via [`getBlob`](#blob-sync).

STAR is an archive format with a metadata header followed by a sequence of key/value pairs. The `atproto-space-repo` profile defined here uses record paths as keys and encoded records as values.

A STAR file takes the following form:
```
|-------- header --------| |------------------------- data (records) ---------------------------| | end |
[ magic | len | metadata ] [ 1 | len | path | len | record ] [ 1 | len | path | len | record ]... [  0  ]
```

The magic bytes are `0x2A 0x6C 0x01 0x00`. Each `len` is an unsigned varint giving the byte length of the following item. Each pair is preceded by a `0x01` byte, and the archive ends with a `0x00` byte. Framing and parsing follow STAR's rules.

The profile's metadata is a [DRISL](https://dasl.ing/drisl.html) map containing `$type` set to `atproto-space-repo` and all fields of the [commit](#space-repos). The commit's MAC is carried in the response's [HTTP signature](#requesting-a-mac), not in the metadata.

Here is an example metadata object for a space repo:
```json
{
  "$type": "atproto-space-repo",
  "ver": 1,                    // commit format version
  "repo": "did:example:alice", // author DID of the repo
  "space": "at:space/did:example:forum/com.atmoboards.forum/general",
  "rev": "3mwcj3b6uak2f",      // commit revision (TID)
  "data": 0x...                // 32-byte SHA-256 digest of the LtHash state
}
```

The body contains every record in the repo:

- Each key is the UTF-8 encoding of a valid record path, `{collection}/{rkey}`
- Each value is the record's canonical DRISL encoding
- Records MUST appear in strict lexicographic order of the key bytes, with no duplicate keys.

Pairs continue until the end byte (`0x00`); an empty repo has none. A consumer can reconstruct and verify the snapshot as a stream:

1. Validate the metadata, including `$type` and the commit version, and check that `repo` and `space` match the requested repo. Verify the [commit MAC](#commit-mac) and check that its header matches the metadata. The commit's `rev` and `data` are then trusted.
2. Starting with an empty [set hash](#commit-digest), read each path/record pair, validate the path and record encoding, compute the record's CID, and fold `{collection}/{rkey}/{record_cid}` into the running set hash.
3. Once every record has been streamed, compare `sha256(state)` against the commit's `data`. Only a match establishes that the complete repo has been received.

Readers MUST reject the entire archive on a parse error, non-canonical metadata, a duplicate or out-of-order key, a MAC mismatch, or a digest mismatch.

#### Archive limits

As an operational best practice, the STAR profiles in this proposal (`atproto-space-repo` and [`atproto-space-meta`](#space-meta-archive)) observe the following size limits, which may be raised over time:

- Metadata: 64 KiB (65,536 bytes)
- Each key: 4 KiB (4,096 bytes)
- Each value: 1 MiB (1,048,576 bytes)

These are overall caps, separate from the syntax rules for keys and values. A valid record path, for example, is well under 4 KiB. Readers may reject an archive that exceeds them.

## Sync

Data records are distributed similarly to public broadcast data: accounts publish records in repos on their hosts, and application services build views by aggregating records from multiple accounts. One major difference is that there are no relays that provide a collated firehose for the whole network. Instead, space hosts facilitate synchronization at the space level by aggregating metadata for all repositories which have made authorized writes to the space. Applications can enumerate repositories in a space and receive update notifications from the space host, and then fetch the repo data itself from repo hosts.

### Incremental sync

A syncer keeps its own copy of a repo and, alongside it, its own running [set hash](#commit-digest) over that copy. This is the same digest that the repo host maintains. When the two digests agree, the syncer knows that their copy is exactly up-to-date with the hosted repo. If there is a disagreement, then the syncer knows their copy is behind or corrupted.

To advance, a syncer calls `com.atproto.space.listRepoOps` with a `since` revision. A repo host keeps an **operation log** of recent writes to each repo and returns the operations after `since`. Each entry is `{ rev (TID), collection, rkey, cid, prev }`. The field `cid` is null for a delete and `prev` is null for a create. Multiple records may be mutated atomically, and this is captured by entries sharing a `rev`. The syncer applies each operation to its copy and updates its running set hash accordingly.

By default `listRepoOps` inlines each created or updated record's value alongside its operation, so a syncer advances in a single call without a `getRecord` round-trip per write. Only the current value for a path is inlined. If a record has been updated or deleted by a later operation, the host omits the intermediate (now stale) values. A syncer may set `excludeValues` to receive only the operation metadata (for example, to drive selective `getRecord` calls).

Every oplog response must include the member's current [commit](#space-repos). After applying the last page (the one without a `cursor`), the syncer verifies the response MAC and compares the commit's `data` against its own running set hash. If they match, the syncer is fully in sync. If they do not, the syncer has diverged and must fall back to a recovery process.

Sync is self-healing because its correctness rests on the set hash comparison rather than on receiving every operation. A missed operation is detected on a subsequent sync. A total disjunction in repository history is also recognizable, and is recovered from by syncing the repository contents in their entirety.

The oplog is a transport optimization rather than a committed data structure. Its contents and history are not guaranteed, and a repo host may compact or drop it, retaining only a backfill window. It is also reset on account migration, as a new repo host begins its oplog afresh and does not inherit the prior host's history. In any such case, a syncer that cannot find its `since` revision falls back to [full-state recovery](#full-state-recovery), which does not depend on the oplog.

### Full-state recovery

When a syncer cannot proceed incrementally, it fetches the whole repo as a [STAR archive](#repo-serialization) from `com.atproto.space.getRepo`. After verifying the archive, it updates its local copy to match, including removing records absent from the recovered state.

For the narrower case of *healing* a copy that has only slightly diverged, a syncer may prefer to avoid transferring the whole repo. It can fetch the latest commit through `com.atproto.space.getLatestCommit`, enumerate the repo's structure (paths → CIDs) with `com.atproto.space.listRecords` using `excludeValues`, diff that lightweight listing against its local copy, and fetch just the differing records with `com.atproto.space.getRecord`. This trades the single `getRepo` round-trip for a smaller total transfer when most of the repo is already held.

### Blob sync

Blobs referenced by records in a space are stored on the authoring repo's host and fetched via `com.atproto.space.getBlob` with the relevant space credential.

A syncer may discover which blobs a repo references through `com.atproto.space.listBlobs` or by discovering blob refs in synced records.

### Write notifications

Write notifications inform syncers that a repo has been updated, so they can pull promptly instead of continuously polling for updates. A write notification contains no record data, and states only that a given repo in a given space has reached a new `repoRev` and `data`, or has been removed from the writer set.

When an account writes to a space repo, their PDS sends a `com.atproto.space.notifyRepoUpdate` containing the updated repo's `repoRev` and `data` to the space host associated with the space authority (unless the authority is the repo account itself). Notification between repo hosts and space hosts is automatic and does not require registration. The space host should reject write notifications for repos which are not authorized to write to the space. Repo hosts are responsible for reliably updating the space host with the latest repo state, and should retry network failures and transient HTTP statuses with exponential backoff, but stop on permanent HTTP errors. These calls are authenticated using service auth from the writer's DID, addressed to the space authority's DID. The space host is not expected to verify the integrity or authenticity of the repo `data`. Similar to public repository synchronization, the repo revision (`repoRev`) is a timestamp identifier (TID) which must increase monotonically (updates with a lower or equal revision should be ignored), and must not correspond to a future timestamp (beyond a short clock skew window).

When the space host receives a valid write notification, it records the repo's new state, and then sends a `com.atproto.space.notifySpaceUpdate` to all registered syncers. The space host is only responsible for reasonable-effort delivery of this synchronization hop. The space host sequences updates with a separate revision (TID) for the overall space, and indicates the current and previous space revision in each notification. Syncers can detect missed notifications from a gap in space revisions, or from the current space revision returned on each [authorization](#authorizing-space-sync), and request a list of all repos in the space updated "since" an earlier space revision using the `com.atproto.space.listWriters` endpoint. Syncers can use the same endpoint to catch up after downtime. If the last space revision a syncer saw is more than 72 hrs old, entries it missed may have been [garbage collected](#the-sync-boundary-writer-set), so it should instead list the whole writer set and drop any repo that is missing or removed.

When a syncer receives a valid write notification, it performs repo sync directly with the relevant repo host, not through the space host. The space host (if distinct from the repo host) never hosts or distributes record data, only repo update metadata.

The space authority controls which writers it tracks and which write notifications it sends, and may exclude or rate-limit them for any reason, including spam or other abuse.

#### Registering for notifications

A syncer registers for notifications when [authorizing space sync](#authorizing-space-sync) by including a `notify` object with an `endpoint` and a `token`, and subsequently receives notifications for all repos in the space and for changes to the space itself, such as its [deletion](#space-deletion).

The `endpoint` is a base HTTPS URL that XRPC methods can be called against. The space host calls `com.atproto.space.confirmRegistration` and `notifySpaceUpdate` on that endpoint, including the token in each request body.

The `token` is an opaque secret. A simple implementation is to base64-encode 32 randomly generated bytes. The syncer should use a different token for each space, keep it stable across authorizations, and reject requests with a token it doesn't recognize. Notifications are only prompts, and the syncer confirms everything with the repo host or space host, so a leaked token can do no more than make a syncer check for updates unnecessarily.

A registration is identified by its `endpoint` and `token` together, so a request with a different token creates a separate registration rather than replacing an existing one. Each authorization carrying the same pair renews the registration.

Before creating a new registration, the space host calls `confirmRegistration` on the endpoint with the token, the space, and a random `challenge`. The syncer checks that it issued that token for that space and echoes back the `challenge`. If this fails, the space host rejects the request.

A registration stays active while the credential from its latest authorization is valid. Once that credential expires, the registration lapses. On the next update to the space, however long after, the space host sends the lapsed registration a `notifySpaceUpdate` saying that its registration has expired, in place of the update. It sends nothing more, other than a [deletion](#space-deletion) notice, until the syncer reauthorizes. The space host is responsible for reliably delivering the expiry notice, and should retry network failures and transient HTTP statuses with exponential backoff for at least 72 hrs. If delivery fails, it may drop the registration.

To unregister, a syncer stops reauthorizing and rejects the expiry notice. The space host should also drop a registration early if it [revokes](#credential-expiration-and-revocation) the credential from its latest authorization, or denies the syncer access when it reauthorizes with that registration.

### The sync boundary (writer set)

Syncing an individual repo requires the syncer to know that the repo exists. To sync a space in full, or to begin syncing a space for the first time, an application requires the set of accounts whose repos hold data in the space. This **writer set** is retrieved from the space authority via `com.atproto.space.listWriters`.

Because it receives updates from every repository in the space, the authority can easily maintain a complete and current record of which repos hold data in the space. Alongside each account, `listWriters` returns that repo's current `repoRev` and `data`.

The writer set is a simple fetch and carries no commit or history. It enumerates accounts that have **written at least one record** into the space, not the broader set of accounts that are merely *allowed* to write (which the authority may not even track) nor those that may only read it. Accounts that may read the space are never enumerated at the protocol-level, though applications may choose to enumerate them through records published in the space.

The writer set is what the authority *claims*, and is not itself authoritative for any repo's contents. It is current as far as the authority's notifications have kept it. A listed account's repo host is the source of truth for whether that repo actually holds data. A syncer treats the writer set as the starting point for discovery and confirms each repo by syncing it directly from its host.

Inclusion in the writer set is necessary but not sufficient. A syncer does not treat a repo outside the writer set as part of the space, but applications may still exclude repos that are included in the writer set based on application semantics.

Similar to a repo host garbage collecting empty space repos, the authority MAY garbage collect empty and removed repos from the writer set. It SHOULD wait at least 72 hrs first, and no notification is sent for collection.

The authority can drop an account from the writer set if that account loses write access. This can be explicitly requested with `com.atproto.space.removeWriter`. Removals are sequenced like writes, and sent to syncers through `notifySpaceUpdate` and `listWriters`. A removed account can be re-added to the writer set later if they make an authorized write to the space.

## Space deletion

A space may be deleted by its authority. The authority stops issuing credentials for the space and deletes its own repo in the space, along with all of its records.

The authority then notifies every syncer [registered](#registering-for-notifications) for the space of the deletion with `com.atproto.space.notifySpaceUpdate`, including those whose registrations have lapsed. The authority is responsible for reliably delivering this notification to each registered syncer, with the same rigor as an expiry notice.

On this notification, a **syncer** reauthorizes. The authority should answer `authorizeSpaceSync` for a deleted space with an explicit `SpaceDeleted` error, regardless of the request's authorization. The syncer should then delete every copy of the space's data it holds, both the repos it pulled and any derived state, as it is no longer authorized to retain them. A syncer that misses the notification learns the space is gone the next time it reauthorizes. A request that fails for any other reason says nothing about the space, and the syncer retains its copy.

To support this, the authority SHOULD retain a record of the deletion until each syncer that was registered for notifications at the time of deletion has either been successfully notified or had its registration dropped. This gives any syncer that missed the notification the opportunity to reauthorize and learn of the deletion.

If the space authority's account is deleted, all spaces under that authority are deleted with it. Syncers learn of this through the authority's account events, as with any other [account deletion](#account-lifecycle).

Members' repo hosts are not notified on deletion. A member's records are the member's own data, and deletion of the space does not entitle the authority to delete all data in it. The records simply become unreadable to everyone but the member's own account. The space's deletion may be surfaced by the application which can aid the user in cleaning up no longer used data.

An authority MAY recreate a deleted space with the same space type and `skey`. If a member still has records under that space, they become readable again under the recreated space's policy.

## Moderation

Moderation of content and behavior in spaces builds on similar mechanisms as the public broadcast protocol: a combination of infrastructure takedowns and labels as a composable annotation layer. Every service in the network is able to, and must, moderate the data it hosts and serves according to its legal requirements, terms of service, and community guidelines.

One obvious difference is that space data is not always public, and therefore a moderation service cannot observe a space it has not been admitted to. A moderation service functions as just another reader. A moderation service must hold a space credential like any other syncer, which means the space authority has admitted it under the same [access control](#access-control) rules.

One basic moderation mechanism which is specific to spaces is that space authorities can exclude individual accounts from participating. For restricted access spaces this includes both reading and writing content; for public-access spaces it only means preventing inclusion in the sync writer set.

The protocol does not specify a universal moderation reporting interface.

### Label Records

Labels on space data are similar to public data labels, but use a different synchronization mechanism.

Space labels are records written into a space repository by the label authority account. Labels on space records must be published into the same space that the subject record is in: labels referencing records across space boundaries must be ignored. Synchronizing services index label records the same as any other space data, and then use the usual atproto label HTTP headers to determine which labels to hydrate in API responses.

The label record type is `com.atproto.label.record` with fields:

- `uri` (string, URI format, required): subject of the label
- `cid` (string, CID format, optional): version of the subject
- `val` (string, required): label value, with the same syntax restrictions and best practices as public labels
- `cts` (string, datetime format, required): "created at" timestamp
- `exp` (string, datetime format, optional): "expires at" timestamp

Label records are authenticated and contextualized by the repository they appear in. They are not individually signed, and have fewer fields than full label objects. If there are multiple labels with the same `(uri, cid, val)` tuple in the same repository, indexing services should use the most recent label and ignore the rest. They can determine age using the created at timestamp (`cts`).

Labeling services must have their account included in the space's writer set for labels they publish to be synced. Space authorities are implicitly included in the [writer set](#the-sync-boundary-writer-set), and can always publish label records. As a convention, space authorities may publish `!takedown` labels to remove content from their spaces, and synchronizing services and client apps should respect such takedown labels.

Application modalities building on spaces may define declaration records to provide additional context about labels and labeling services. The protocol does not define a universal declaration type.

How label records that reference overall accounts should work is an open question. For now space types may define their own behaviors. The specification may be updated in the future to clarify default behaviors.

Labeling services should not publish regular public labels (using `com.atproto.label.subscribeLabels`) for records that reside in non-public spaces, as this leaks metadata about otherwise-private data.

For now the label record mechanism must only be used with space data. A natural extension of label records would be to use them with public repository data. The details of this have not been specified, and any such records written today may be invalidated or have semantics shifted when specification happens. We strongly recommend holding off on experimentation until this is designed in an interoperable way, possibly when the atproto labeling system is brought to the IETF working group.

### Takedowns

All services in the network are responsible for some degree of infrastructure moderation. Many interventions are possible in theory, but we recommend the following capabilities as a baseline.

Account hosting service operators (eg, PDS):

- account takedown: impacts all spaces and space repositories
- blob takedown: same mechanism for individual public blobs should work with space blobs

Space repo sync response errors from repo hosts should have the same error names as for public repo sync responses: `RepoTakendown` for takendown accounts, `RepoDeactivated` for temporarily deactivated accounts, etc.

Space host operators (eg, PDS or group host):

- account takedown of space authorities: should impact all spaces

App service operators (aka, AppViews):

- account takedown: should include all public repo data, all space repo data, and any spaces the account is authority of
- space takedown: ability to take down a specific space from a specific authority
- content takedown: ability to take down individual pieces of content, eg individual records


## OAuth scopes

A user grants an application access to spaces through a `space:` OAuth scope. The scope identifies a set of spaces by their `(authority, spaceType, skey)` identifier and states what the grant permits within them.

```
space:<spaceType>[?authority=<did>][&skey=<skey>][&collection=<nsid>...][&action=<action>...][&manage=<op>...]
```

| Parameter | Position | Multiple | Default | Values |
|---|---|---|---|---|
| `spaceType` | positional (required) | no | N/A | a space-type NSID, or `*` for any type |
| `authority` | query | no | `self` | a space authority DID, `self` for the granting user's own DID, or `*` for any authority |
| `skey` | query | no | `*` | a space key (1–512 chars), or `*` for any key |
| `collection` | query | yes | the space type lexicons declared `collections` | a record collection NSID, or `*` for any |
| `action` | query | yes | `read`, `create`, `update`, `delete` | `read_self`, `read`, `create`, `update`, `delete` |
| `manage` | query | yes | _(none)_ | `create`, `update`, `delete` |

`authority`, `spaceType`, and `skey` select **which spaces** the grant covers, matching the `{spaceDid}/{spaceType}/{skey}` segments of a space URI. `action` (and `collection`) govern operations on the **records** in those spaces. `manage` governs operations on the **spaces themselves**.

`authority` defaults to `self`, the granting user's own DID, so a bare `space:<spaceType>` grant covers only the user's own spaces of that type. Reaching spaces under other authorities (e.g. a shared forum anchored on an app or another user) requires naming that authority, or `authority=*` for any.

Similar to permission set declarations (`permission-set` lexicon schemas), space type declarations can be updated at a later point, and the updated `collections` set will apply to any existing client OAuth sessions using the default set. This allows lexicon designers to introduce new record types without requiring users to go through a re-authorization flow.

### Read access

Read access is all-or-nothing at the space boundary. There is no partial, per-record, per-collection, or per-author read grant.

A `read` grant confers two things:

- access to the read and sync methods (`com.atproto.space.getRecord`, `listRecords`, `getBlob`, `listBlobs`, `getLatestCommit`, `getRepo`, `listRepoOps`) on the holder's own PDS, sufficient to read the holder's own repo in the space
- access to `com.atproto.space.getDelegationToken` for that space, which an application exchanges for a space credential to read any repo in the space

`read_self` is the narrower grant. It confers access to the same read and sync methods, but only for the holder's **own** repo in the space, and it does **not** grant `getDelegationToken`. An application holding only `read_self` can read its user's own records but cannot reach the rest of the space. `read` implies `read_self`.

A **space credential** grants whole-space read/sync access directly, so the read and sync methods accept **either** a covering OAuth scope or a space credential. Write methods accept only an OAuth credential, since a write is attributed to the authoring user.

### Matching

A request is authorized by a grant when its target space matches the grant's `(authority, spaceType, skey)` (each component equal to the grant's value or covered by its `*`) and the grant permits the requested operation, per the rules below. An `authority` of `self` matches only the space whose authority is the granting user's own DID and is resolved to that DID at grant time.

**Record operations** are governed by `action`:

- `read` covers every repo in the space and ignores `collection` since read access is all-or-nothing
- `read_self` covers only the holder's own repo and similarly ignores `collection`. A `read` grant also satisfies a `read_self` request.
- `create`, `update`, and `delete` act on a specific record, so they are additionally constrained by `collection`

Omitting `action` grants `read`, `create`, `update`, and `delete` (`read` is inclusive of `read_self`).

Omitting `collection` defaults it to the `collections` declared by the space type's [declaration](#space-type-declarations). A bare `space:com.atmoboards.forum` grant therefore permits writing the forum's own record types, the same way a bare `repo:` scope permits writing the collections it names. An application may narrow this by listing a subset of collections, or widen it with `collection=*`. When `spaceType` is `*` there is no declaration to draw from, so the default is empty and the grant confers no write targets unless provided.

This default follows the same dynamic-update semantics as a [permission set](https://atproto.com/specs/permission). It is resolved from the declaration as it stands when the grant is evaluated, not frozen at consent time. If the space type's declaration later adds a collection to `collections`, existing bare grants widen to include it once the change propagates, subject to the caching/rollout window of the authorization server that resolves the declaration. An application that does not want its authorized collection set to move with the declaration should enumerate collections explicitly rather than rely on the default.

**Space management operations** are governed by `manage`, which takes the same `create`/`update`/`delete` verbs applied to the space itself rather than to its records. `manage` ignores `collection`. It is omitted by default, so an ordinary record-access grant confers no administrative capability.

The `manage` verbs map onto the policy-agnostic lifecycle methods (`com.atproto.space.createSpace`, `updateSpace`, `deleteSpace`) as well as any administrative methods the space's [`policy`](#space-policy) defines. For example, on a `memberspace` space, `manage=update` authorizes `updateSpace` as well as `com.atproto.memberspace.putMembers` and `removeMembers`. `manage=update` also authorizes `com.atproto.space.removeWriter` under every policy.

`manage=create` authorizes creating a space of the given `spaceType` under the given authority. It concerns a space that does not yet exist, so scoping it to a concrete `skey` is unusual. It is typically granted with `skey=*` ("this app may create spaces of this type").

### Examples

- `space:com.example.bookmarks`: the user's own bookmarks space, with read access and write access to the collections its declaration lists. `authority` defaults to `self`, so this is the typical grant for personal data.
- `space:com.atmoboards.forum?authority=*`: every `com.atmoboards.forum` space the user is in under any authority, with read access for the entire space and write access to the collections the forum's declaration lists (`com.atmoboards.thread`, `com.atmoboards.reply`, `org.example.reaction`). This is the typical grant for a forum client, which reads forums hosted by others.
- `space:com.atmoboards.forum?authority=*&action=read`: the same spaces, read-only. No `collection` is needed because `read` is not constrained by collection.
- `space:com.atmoboards.forum?authority=*&action=read_self`: read-only, and only the user's own repo in those forums. Suitable for a personal export or backup tool that should not see other members' posts.
- `space:com.atmoboards.forum?authority=*&collection=*`: read access plus write access to every collection, not only the declared ones.
- `space:com.atmoboards.forum?authority=did:plc:abc123&skey=default&collection=com.atmoboards.thread&action=create&action=update`: create and update `com.atmoboards.thread` records in the forum keyed `default` under authority `did:plc:abc123`.
- `space:com.atmoboards.forum?authority=*&action=read_self&manage=update&manage=delete`: administer the user's forums (update and delete the spaces), with read access to the user's own repo only, and no record-write access.
- `space:com.atmoboards.forum?authority=*&manage=update&manage=delete`: administer the user's forums (update and delete the spaces), with full read/write access to records in the space.
- `space:*?authority=did:plc:abc123`: read every space under authority `did:plc:abc123`, any type.

### Consent

A `space:` scope is presented to the user on the OAuth consent screen and requires user-legible text. Each space `type` resolves to a [space type declaration](#space-type-declarations). The consent screen then displays the declaration's `title` (e.g. "AtmoBoards Forum") in place of the raw NSID, falling back to the NSID if no `title` is set.

If a particular `authority` DID is specified in a scope, it should be presented to the user as the bidirectionally linked handle associated with the DID. If no handle bidirectionally validates, it should be shown as unverified (e.g. `handle.invalid`), with the DID available to inspect. An `authority` of `self` refers to the user's own account and needs no such presentation.

A scope may request wildcard access on both `authority` and `spaceType`. This is a very broad grant, and as such the consent screen should present such a scope with a prominent warning.

### Permission sets

Space permissions can also be bundled, usually with more user-friendly verbiage, into a [permission set](https://atproto.com/specs/permission).

```json
{
  "type": "permission-set",
  "title": "AtmoBoards",
  "detail": "Read and post in your AtmoBoards forums",
  "permissions": [
    {
      "type": "permission",
      "resource": "space",
      "spaceType": "com.atmoboards.forum",
      "authority": "*",
      "collection": ["com.atmoboards.thread", "com.atmoboards.reply"],
      "action": ["read", "create"]
    },
  ]
}
```

Within a permission, `"type": "permission"` is the entry discriminator, `"resource": "space"` selects the space resource, and the remaining fields carry the same parameters as the `space:` scope string: `spaceType`, `authority`, `skey`, `collection`, `action`, and `manage`.

A set permission must name a concrete space type. In other words, the `spaceType` parameter may **not** be a wildcard inside a permission set. The other parameters may still be wildcards, including `authority` and `collection`. A cross-type grant (`spaceType=*`) is expressible only as a standalone `space:` scope requested directly.

When expressing space resources in a permission set, the `spaceType` must follow the [Namespace Authority](https://atproto.com/specs/permission#namespace-authority) requirements associated with permission sets. However, the collection parameter may be a wildcard or list collections under a different namespace authority than the space and the permission set.

### Legacy sessions

Spaces are designed for use with OAuth and [atproto permissions](https://atproto.com/specs/permission). A PDS may also accept legacy sessions created with the full account password on space methods. A PDS should not accept sessions created with an app password. This keeps [account migration](#account-migration) working, including for takendown accounts, as well as CLI tools for account repair. Applications SHOULD NOT rely on this, and asking a user for their account password to access their spaces is an anti-pattern. Support is expected to be deprecated once alternatives such as PDS API tokens and more featureful account management interfaces are available.

## XRPC API

All protocol XRPC methods for atproto spaces are currently defined under the `com.atproto.space` namespace.

These methods fall into a few loose groups:
- **Repo** methods concern an account's [space repo](#space-repos), and are implemented by a repo host.
- **Host** methods concern a space as a whole, and are implemented by a space host.
- **PDS** methods are a required set of baseline PDS methods that applications can build against.
- **Syncer** methods concern real-time notifications of updates to a space, and are implemented by a syncer.

This grouping describes kinds of methods, not separate services. A single service (e.g. a PDS) is usually both a repo host for its accounts and a space host for the spaces anchored on it.

| Method | Role | Type | Auth | Description |
|---|---|---|---|---|
| `authorizeSpaceSync` | host | procedure | none (delegation token and client attestation included in request body) | Authorize syncing a space, returning a new space credential and the current space revision, and optionally registering for write notifications. |
| `listWriters` | host | query | space credential | List the known repos that hold data in a space, with each repo's current `repoRev` and commit `data`. |
| `removeWriter` | host | procedure | OAuth (`manage=update`) | Remove an account from a space's [writer set](#the-sync-boundary-writer-set). |
| `getRecord` | repo | query | OAuth / space credential | Fetch a single record's value. |
| `listRecords` | repo | query | OAuth / space credential | List the records in a repo, inlining record values by default. Set `excludeValues` for a metadata-only listing. |
| `getBlob` | repo | query | OAuth / space credential | Fetch a blob by CID. |
| `listBlobs` | repo | query | OAuth / space credential | List the blob CIDs referenced by records in a repo. |
| `getLatestCommit` | repo | query | OAuth / space credential | The current [commit](#space-repos) for a repo. |
| `getRepo` | repo | query | OAuth / space credential | Download a whole repo as a [STAR archive](#repo-serialization) for full-state backfill. |
| `listRepoOps` | repo | query | OAuth / space credential | Primary sync mechanism. A repo's [operation log](#incremental-sync) since a given revision, inlining record values by default. Set `excludeValues` for metadata-only entries. |
| `getDelegationToken` | pds | query | OAuth | Mint a [delegation token](#delegation-token) for a space. Served by the requesting user's PDS. |
| `createRecord` | pds | procedure | OAuth | Create a record in the caller's repo in the specified space. |
| `putRecord` | pds | procedure | OAuth | Create or update a record. |
| `deleteRecord` | pds | procedure | OAuth | Delete a record. |
| `applyWrites` | pds | procedure | OAuth | Apply a batch of creates, updates, and deletes to one repo atomically. |
| `clearRecords` | pds | procedure | OAuth | Delete every record in the caller's repo in the specified space. |
| `importRepo` | pds | procedure | OAuth (`read`, plus `create`, `update` and `delete` with `collection=*`) | Import a space repo from a [STAR archive](#repo-serialization) during [account migration](#account-migration). |
| `listSpaces` | pds | query | OAuth (`read_self`) | The spaces the caller holds a repo in or is the authority of. Can be filtered by space type and authority, and the grant must cover the filter, so an unfiltered listing needs `space:*?authority=*`. |
| `createSpace` | pds | procedure | OAuth (`manage=create`) | Create a space with a given [`policy`](#space-policy); caller becomes the authority. |
| `updateSpace` | pds | procedure | OAuth (`manage=update`) | Replace a space's [`policy`](#space-policy). |
| `deleteSpace` | pds | procedure | OAuth (`manage=delete`) | Delete a space. |
| `getSpace` | host | query | OAuth `read_self` | Describe a space: its identity and current [`policy`](#space-policy). |
| `exportSpaceMeta` | host | query | OAuth `read_self` | Download a space's host-side state as a [space meta archive](#space-meta-archive). |
| `importSpaceMeta` | pds | procedure | OAuth (`manage=create` and `manage=update`) | Import a space from a [space meta archive](#space-meta-archive) during [account migration](#account-migration). |
| `notifyRepoUpdate` | host | procedure | service auth | Notify the space host that a repo advanced, with its current `repoRev` and `data`. Sent by a repo host. |
| `notifySpaceUpdate` | syncer | procedure | none (notify token in request body) | Notify a syncer of an update to a space: a repo advancing or being removed from the writer set (with the space's current and previous revision), a change to the space itself such as deletion, or that the syncer's registration has expired. Sent by the space host to registered syncers. |
| `confirmRegistration` | syncer | procedure | none (notify token in request body) | Confirm a new notification registration by echoing back a `challenge`. Called by the space host before registering. |
| `notifyCredentialsRevoked` | repo | procedure | service auth | Notify a repo host that the authority has revoked one or more space credentials, identified by `jti`. |

## Space policy

The protocol does not specify how a space is configured, how an authority decides who may read it, or which writers it tracks and notifies syncers of. Those are the concern of the space's **policy**.

Each policy defines a `policy` object, identified by its `$type`, that configures a space under that policy.

```json
{
  "$type": "com.atproto.memberspace.policy",
  "publicRead": false,
  "publicWrite": false
}
```

A space is created, updated, and deleted through a small set of policy-agnostic methods under `com.atproto.space`. Both `createSpace` and `updateSpace` take the full `policy` object, including its configuration, and MUST fail with an `UnsupportedPolicy` error if the host does not implement the requested policy. `updateSpace` replaces the `policy` object wholesale. If the new policy has the same `$type` as the current one, this is a configuration change.

If the `$type` differs, the space migrates to a new policy. Generally, state from the previous policy (such as a `memberspace` member list) should be discarded, and migrating back to the previous policy should not restore it. The space's writer set may be re-evaluated, but applications should not expect this, and applications remain responsible for [removing any writers](#the-sync-boundary-writer-set) from the writer set.

Each policy defines its own access rules, configuration, and any additional XRPC methods. By convention, these methods live in the same namespace as the policy (e.g. `com.atproto.memberspace.*`).

Under every policy, the space authority's own account is always authorized as a user, for both reading and writing, without appearing on a member list or being approved by a managing app.

A PDS MUST support the three [baseline policies](#baseline-policies), so that a management surface is available on every account. It MAY support additional policies.

## Baseline policies

Every PDS MUST support a set of three baseline policies. Each is anchored on the creating user's own DID.

| Policy | How user access is decided |
|---|---|
| [`com.atproto.personalspace.policy`](#personalspace) | Only the space authority's own account has access. |
| [`com.atproto.memberspace.policy`](#memberspace) | Checked against a member list maintained by the PDS. |
| [`com.atproto.managedspace.policy`](#managedspace) | Delegated to an external managing app. |

These policies are neither the only permitted ones nor privileged ones. They are simply the ones every PDS is required to support. Other policies are full protocol participants, and may be implemented by a PDS or by a bespoke space host.

In each baseline policy, reading and writing are independent permissions. Read access controls whether a space credential is minted. Write access controls whether the authority tracks the writer in `listWriters` and notifies syncers of their writes. It does not prevent an account from writing records into its own space repo, and applications remain responsible for deciding which records to include in their views.

### Publishing to readers

By default, a space's policy and member list are visible only to the authority, through `getSpace` and `listMembers`. However, sometimes this configuration should be visible to readers or applications as well.

For this, `memberspace` and `managedspace` carry a `publishPolicy` flag, and `memberspace` also carries `publishMembers`. When a flag is set, the authority's PDS publishes that state as records in the authority's own repo in the space, where they sync to readers like any other record.

| Flag | Collection | Record key | Value |
|---|---|---|---|
| `publishPolicy` | `com.atproto.space.policy` | `self` | `policy`: the current policy object |
| `publishMembers` | `com.atproto.memberspace.member` | the member's DID | `read`, `write` |

The config remains the source of truth for access, and records are a copy. It is the PDS's responsibility to keep the two in sync. For instance, when a client calls `putMembers` on a space with a published member list, the PDS should both update the configuration and publish a record in the space. The PDS should reject direct writes of these records through repo CRUD methods, and [`clearRecords`](#repo-lifecycle) leaves them in place in the authority's repo. Since any member is technically capable of writing records of these types to their own repo, readers should only treat them as authoritative in the authority's repo.

Note that even if a member list isn't published, members that have written to the space can still be enumerated through the [writer set](#the-sync-boundary-writer-set).

### `personalspace`

`com.atproto.personalspace.policy` is for personal data, such as bookmarks, mutes, or drafts. Only the space authority's own account (through the apps it authorizes) is authorized to read, and the authority tracks no other writers.

`personalspace` has no configuration fields and defines no methods of its own.

### `memberspace`

`com.atproto.memberspace.policy` governs access via a member list.

| Field | Values | Description |
|---|---|---|
| `publicRead` | boolean (default false) | Authorize anyone to read, rather than only members. No [delegation token](#delegation-token) is required. |
| `publicWrite` | boolean (default false) | Track and notify syncers of any user's writes, rather than only members'. |
| `allowedApps` | array of OAuth client IDs (optional) | The apps the authority authorizes. Any app when omitted. |
| `publishPolicy` | boolean (default false) | [Publish](#publishing-to-readers) the policy to readers. |
| `publishMembers` | boolean (default false) | [Publish](#publishing-to-readers) the member list to readers. |

When `publicRead` is set, the authority does not require a delegation token to read. It issues a space credential to any requester, so an application such as a syncer can read the space without acting on behalf of a user. `allowedApps` still applies, so if it is set, a client attestation from a listed app is required. When `publicWrite` is set, the authority tracks and notifies syncers of any user's writes.

Otherwise, the authority authorizes a user whose member-list entry has the corresponding `read` or `write` boolean set to true. For reads, the user is identified by a delegation token.

When `allowedApps` is omitted, any application may read the space, and no [client attestation](#client-attestation) is required, so public clients work. When set, the authority mints a credential only for a listed app, evaluated against the **attested** `client_id` (the `iss` of the verified client attestation). `allowedApps` does not apply to writes, because write notifications authenticate the writer's repo host rather than the client application that originated the write.

The member list is managed through `memberspace`'s own methods:

| Method | Type | Auth | Description |
|---|---|---|---|
| `putMembers` | procedure | OAuth (`manage=update`) | Add members (by DID) or replace their `read` and `write` access. |
| `removeMembers` | procedure | OAuth (`manage=update`) | Remove members (by DID). |
| `listMembers` | query | OAuth (`read_self`) | List the current members of the space and their `read` and `write` access. |

Each member-list entry carries required `read` and `write` booleans, and `putMembers` replaces both together. The member list is not part of the `policy` object. It persists across configuration changes and is discarded on [migration](#space-policy) to a different policy.

When `removeMembers` removes a member, or `putMembers` revokes a member's write access, the authority SHOULD also remove that account from the writer set. Writers tracked under `publicWrite` are not on the member list, but can be explicitly removed with [`com.atproto.space.removeWriter`](#the-sync-boundary-writer-set). While `publicWrite` is set, a removed writer is tracked again as soon as it writes, unless it is on the member list with `write` set to false.

### `managedspace`

`com.atproto.managedspace.policy` delegates access decisions to an external **managing app**. This enables dynamic policies (e.g. follower-gating or paid subscriptions) without the PDS maintaining a materialized member list.

| Field | Values | Description |
|---|---|---|
| `managingApp` | `did#serviceId` reference | Required. The service the authority asks for access decisions. |
| `publishPolicy` | boolean (default false) | [Publish](#publishing-to-readers) the policy to readers. |

| Method | Type | Auth | Description |
|---|---|---|---|
| `checkAccess` | query | service auth (from the space authority, addressed to `managingApp`) | Implemented by the `managingApp` (not the PDS). Returns an account's `read` and `write` access to the space. |

The authority passes the space, plus the account being checked (`repo`) and the attested `client_id` when it has them. The app answers `read` and `write` access as independent values which allows the expression of mixed arrangements, such as a paid newsletter that subscribers may read but only the authority writes to.

Writers approved by the managing app can be explicitly removed from the writer set with [`com.atproto.space.removeWriter`](#the-sync-boundary-writer-set).

## Account migration

Account migration for space data works similarly to migrating a public repository. The main difference is that a user has many space repos. Each space repository can be exported from the old host through `space.getRepo` and imported to the new host through `space.importRepo`. The new host may give an imported repo a new `rev`, while its commit `data` is unchanged. As well, the new host generates its own [KEM key](#kem-key) and publishes it in the account's DID document.

As with the signing key, the new host reserves the KEM key with `com.atproto.server.reserveKemKey` and includes it in `com.atproto.identity.getRecommendedDidCredentials` (as `verificationMethods.atproto_kem`). A PDS should refuse a PLC operation that would drop or replace the KEM key it holds for an account.

For spaces that the account is the authority of, the PDS also holds some configuration state that isn't necessarily published as a record in a space repo (e.g. the space's policy or member list). This is exported and imported as a [space meta archive](#space-meta-archive).

On top of the usual account migration flow:

1. Enumerate the account's spaces on the old host with `listSpaces`.
2. For each space the account is the authority of, download its [space meta archive](#space-meta-archive) with `exportSpaceMeta` and upload it to the new host with `importSpaceMeta`. This must come before importing the account's own repo in that space.
3. For each space the account holds a repo in, download its repo with `getRepo` and upload it with `importRepo`, then copy over the blobs it references (via `listBlobs`).

An import replaces the account's whole repo in the space, so it requires full access to the space: a `space:` scope granting `read`, plus `create`, `update` and `delete` with `collection=*`. Migrating all of an account's spaces therefore takes very broad scopes.

An account taken down by its host should still be able to export its spaces through `listSpaces`, `exportSpaceMeta`, `getRepo`, `listBlobs`, and `getBlob`, just as it can export its public repo, so that it can migrate away.

Notification registrations, credential revocations, and deleted space tombstones are not carried over on migration. A syncer that sees an authority's `#atproto_pds` endpoint change should reauthorize with the new host, which re-registers it.

### Space meta archive

A space meta archive is a [STAR file](#repo-serialization) with the `atproto-space-meta` profile. It holds an authority's state for a single space.

The metadata simply contains the space ref:
```json
{
  "$type": "atproto-space-meta",
  "ver": 1,
  "space": "at:space/did:example:forum/com.atmoboards.forum/general"
}
```

The metadata and all values are [DRISL](https://dasl.ing/drisl.html)-encoded and subject to the same [archive limits](#archive-limits) as the `atproto-space-repo` STAR profile.

The body has three sections, in this order:

1. **Policy.** A single `policy` key, whose value is the space's policy object.
2. **Policy state.** Any additional config relating to the policy. Keys are structured like repository keys (e.g. `{NSID}/{rkey}`) and the policy defines their values.
3. **Writers.** One `writer/{did}` key per account in the writer set. Each value carries all required information to support `listWriters` after migration, including `repoRev`, `data`, and `spaceRev`.

Within each section, keys MUST be in strict lexicographic order of the key bytes, with no duplicates.

```
policy                                             → { "$type": "com.atproto.memberspace.policy", "publicRead": false, ... }
com.atproto.memberspace.member/did:example:alice   → { "$type": "com.atproto.memberspace.member", "read": true, "write": true }
com.atproto.memberspace.member/did:example:bob     → { "$type": "com.atproto.memberspace.member", "read": true, "write": true }
com.atproto.memberspace.member/did:example:carol   → { "$type": "com.atproto.memberspace.member", "read": true, "write": false }
writer/did:example:alice                           → { "repoRev": "3mwdj...", "data": 0x..., "spaceRev": "3mwdk..." }
writer/did:example:bob                             → { "repoRev": "3mwdj...", "data": 0x..., "spaceRev": "3mwdk..." }
```

The importing host MUST reject the archive on a parse error, a missing, duplicate, or out-of-order key, or a policy it doesn't implement (`UnsupportedPolicy`). It MUST also reject a policy state key it doesn't recognize, rather than silently dropping access state.

## Considerations

This section is non-normative. It discusses how atproto spaces interact with concerns that span the whole protocol. The short answer to most of them is that they behave much like public broadcast, because they deliberately have the same shape: DID-based authority, per-user repositories, lexicon-typed records, and applications that crawl repos to build views.

### Access control in applications

Application services are responsible for appropriately restricting access to space data that they serve.

Applications may hold OAuth sessions for multiple accounts. While a [space credential](#space-credential) lets an application sync a space, it does not tell it which of its users should see that space. The protocol is very flexible about how access is determined, which means there is no universal framework or set of rules. Applications must understand the space type and synchronize any supporting data, which might include per-space configuration, public data records, or even off-protocol information. This includes determining whether a space is fully public (no access restrictions) and detecting changes to access controls.

For example, a [`memberspace`](#memberspace) may publish its membership records. Or a space may grant access to accounts that the space authority follows which requires gating actual space access via a `managedspace`. In either case, the syncing application is responsible for understanding and enforcing this application semantic in the views that it serves.

There are some protocol-level access rules that apply to all space data, and applications must respect them:

- author account status: as with public atproto repositories, space data should not be displayed or distributed for inactive accounts
- space authority account status: similarly, inactivation of an account impacts all data from all accounts in spaces under their authority
- deleted data records: same as with public repo records
- space lifecycle status: syncers are notified for space deletion events

The space sync mechanism itself does not notify application services of account status changes. Applications are responsible for synchronizing that separately.

### Scaling

The scaling story is expected to be similar to the public broadcast protocol. Data is partitioned per user across many hosts, no single node (at the hosting layer) holds an entire space, and applications may choose how much and which data they wish to index.

The one major difference is the lack of relays. Applications sync space repos directly from PDSes rather than relying on an intermediary service, which places additional load on PDSes. A few things make this more approachable.

First, the sync protocol itself is significantly lighter-weight than public sync, as it does not carry the overhead of maintaining and transmitting the structural nodes of the MST.

Second, sync load scales with the number of applications syncing a space, not the number of end users. An application serving many users pulls each repo once and fans it out to them from its own copy, which keeps the number of distinct syncers per repo relatively low.

Finally, and relatedly, the sync APIs are not open to the public, so resource abuse is much easier to mitigate. Each sync method requires a space credential, which is generally issued only to a closed set of syncers, and can be correlated across requests to enforce rate limits and other controls.

### Account lifecycle

An account's participation in a space is tied to the same DID as its public atproto identity. The lifecycle events that already exist, migration, key rotation, deactivation, and deletion, therefore all function the same way in the context of atproto spaces.

**Migration.** Moving space repos between hosts works much like migrating a public repository, with some extra state to carry when the account is a space authority. See [Account migration](#account-migration).

**Key rotation.** The account rotates its KEM key by replacing `#atproto_kem` in its DID document. Requests using the old key may fail MAC verification and need to [retry](#requesting-a-mac). This does not change repo hashes or revisions.

**Deactivation & deletion.** Deactivation and deletion function exactly as they do for [public broadcast](https://atproto.com/specs/account#hosting-status). If an account is deleted, downstream services are expected to delete all data associated with the account, whether public or in spaces. If an account is deactivated, downstream services are expected to stop serving all data associated with it, whether public or in spaces.

If a space authority is taken down or deactivated, its spaces are suspended. The space host answers `authorizeSpaceSync` and `listWriters` with `RepoTakendown` or `RepoDeactivated`. Credentials already issued remain valid until they expire, members' repos are unaffected, and the spaces resume if the account is reinstated. Registrations lapse but are not dropped, so syncers are prompted to reauthorize on the first update after the spaces resume. Unlike [space deletion](#space-deletion), this is not a signal for syncers to drop the space's data.

**Identity & account events.** Applications currently learn about changes to an account's status or identity (such as its signing key, KEM key, and handle) via events on the firehose (`com.atproto.sync.subscribeRepos`). These same account updates apply to space repos in exactly the same manner. This means an application that syncs only space repos, and no public repositories, still needs to subscribe to a firehose to receive `#account` and `#identity` events. Future work may include an additional subscription endpoint that broadcasts only those two event types without the full stream of public repository commits.

## Appendix: Shared secret without HPKE

This section is non-normative. It expands the [shared secret](#shared-secret) computation into plain ECDH and HKDF-SHA256 calls, for implementers who would rather not depend on an HPKE library. The result is identical, and can be checked against the export-only P-256 entry in the [HPKE test vectors](https://github.com/cfrg/draft-irtf-cfrg-hpke/blob/master/test-vectors.json).

There are three steps. ECDH between a new ephemeral key and the author's key produces a raw secret. A key schedule then mixes in the `info` label. Finally, the 32-byte `shared_secret` is exported from the result.

```
// Strings are ASCII, || is concatenation, uint16be(n) is n as 2 big-endian bytes,
// and "" is an empty byte string. P-256 public keys are uncompressed (0x04 || x || y),
// even though did:key uses the compressed form.

// HPKE labels every HKDF input with a version and the IDs of the algorithms in use.
kem_id   = "KEM" || uint16be(0x0010)                                          // DHKEM(P-256, HKDF-SHA256)
suite_id = "HPKE" || uint16be(0x0010) || uint16be(0x0001) || uint16be(0xFFFF) // + HKDF-SHA256, Export-only

LabeledExtract(id, salt, label, ikm)   = HKDF-Extract(salt, "HPKE-v1" || id || label || ikm)
LabeledExpand(id, prk, label, info, L) = HKDF-Expand(prk, uint16be(L) || "HPKE-v1" || id || label || info, L)

// 1. ECDH. The syncer generates a new ephemeral P-256 keypair. Its public key is HPKE's enc.
//    dh is the 32-byte x-coordinate of the shared point; both sides get the same value.
dh = ECDH(ephemeral_private_key, author_public_key) // on the syncer
   = ECDH(author_private_key, ephemeral_public_key) // on the repo host

eae_prk    = LabeledExtract(kem_id, "", "eae_prk", dh)
kem_secret = LabeledExpand(kem_id, eae_prk, "shared_secret", ephemeral_public_key || author_public_key, 32)

// 2. Key schedule. Base mode (0x00), with no pre-shared key.
psk_id_hash     = LabeledExtract(suite_id, "", "psk_id_hash", "")
info_hash       = LabeledExtract(suite_id, "", "info_hash", "atproto-mac")
context         = 0x00 || psk_id_hash || info_hash
secret          = LabeledExtract(suite_id, kem_secret, "secret", "")
exporter_secret = LabeledExpand(suite_id, secret, "exp", context, 32)

// 3. Export, with an empty exporter context.
shared_secret = LabeledExpand(suite_id, exporter_secret, "sec", "", 32)
```
