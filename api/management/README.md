# Services management

The API described here are intended to assist with the operation and management
of a Veraison services deployment. They are not meant to be utilized by the
services' users.

## Contents

- [Policy management](#policy-management)
  - [REST API](#rest-api)
    - [Adding a new policy](#adding-a-new-policy)
    - [Retrieving a specific policy object](#retrieving-a-specific-policy-object)
    - [Retrieving the active policy object](#retrieving-the-active-policy-object)
    - [Retrieving all policy objects for a scheme](#retrieving-all-policy-objects-for-a-scheme)
    - [Activate a policy](#activate-a-policy)
    - [Deactivate all policies](#deactivate-all-policies)
- [Endorsements management](#endorsements-management)
  - [Authorization](#authorization)
  - [Endorsement management result](#endorsement-management-result)
  - [REST API](#rest-api-1)
    - [Deleting CoRIMs](#deleting-corims)
    - [Dry-running a deletion](#dry-running-a-deletion)
    - [Deleting CoRIMs that are not revoked](#deleting-corims-that-are-not-revoked)
    - [Asynchronous operations](#asynchronous-operations)
    - [Polling a session](#polling-a-session)

# Policy management

Policies allow augmenting attestation scheme generated [Attestation Results] on
per-deployment basis, by specifying additional rules to be applied to these
results. This may result in the change of the trust vector values (and,
correspondingly, the overall result status), and/or addition of supplementary
claims under the `policy-added-claims` EAR extension.

A policy is defined by a text document describing the rules to be applied by
the policy engine. Currently, Veraison only support the OPA policy engine.
Correspondingly, policies must be written in Rego language used by OPA. See
[OPA policy README] in services repo for details.

During verification, the active policy for attestation scheme/tenant
combination is retrieved. Currently, only one policy per scheme/tenant may be
active at a time.

The policy management API exposes each scheme's policy via a unique resource
path in the form `/policy/v1/{scheme}`. It supports the basic CRUD operations,
typical to any resource management, in the following way:

- **create**: A new policy is added to a scheme via a POST request to its path.
- **read**: Policy can be retrieved via a GET request to its path.
- **update**: A direct update is not possible, however a new policy can be
              added and activated. Activating the new policy will deactivate
              the old one, effectively replacing it.
- **delete**: True deletion is not possible. This allows retrieval of the
              specific policy version that was used to generate an attestation
              result. However, all policies may be deactivated, resulting in no
              policy being used during verification.

[Attestation Results]: https://www.rfc-editor.org/rfc/internet-drafts/draft-fv-rats-ear-00.html
[OPA Policy README]: https://github.com/veraison/services/blob/main/policy/README.opa.md#rules

## REST API

### Adding a new policy

- A policy is added for a new scheme (with tenant implicit via auth).
- Optionally, a name for the policy may be specified via query arguments. If a
  name is not specified, the default name of `"default"` will be used.
- On success, the new policy object is returned, with Location header set to
  its unique URI.
- The newly added policy is inactive. It must be activated via  a separate
  request (see below).

#### Request:
```http
POST /management/v1/policy/PSA_IOT&name=base HTTP/1.1
Host: veraison.example
Content-Type: application/vnd.veraison.policy.opa
Accept: application/vnd.veraison.policy+json

hardware = "AFFIRMING" {
    // secured state
    state := bits.rsh(bits.and(evidence["psa-security-lifecycle"], 0xFFFF0000), 8)
    state >= 0x3000
    state <= 0x30FF
} else = "CONTRAINDICATED"
```

#### Response:
```http
HTTP/1.1 201 Created
Content-Type: application/vnd.veraison.policy+json
Location: /management/v1/policy/PSA_IOT/340d22f7-9eda-499f-9aa2-5af295d6d812

{
  "type": "opa",
  "name": "base",
  "uuid": "340d22f7-9eda-499f-9aa2-5af295d6d812",
  "active": false,
  "ctime": "2023-07-06 00:00:00",
  "rules": "hardware = \"AFFIRMING\" {\n          // secured state\n          state := bits.rsh(bits.and(evidence[\"psa-security-lifecycle\"], 0xFFFF0000), 8)\n          state >= 0x3000\n          state <= 0x30FF\n      } else = \"CONTRAINDICATED\"\n  }"
}
```

### Retrieving a specific policy object

A policy may be retrieved via its unique URI.

#### Request:
```http
GET /management/v1/policy/PSA_IOT/340d22f7-9eda-499f-9aa2-5af295d6d812 HTTP/1.1
Host: veraison.example
Accept: application/vnd.veraison.policy+json
```

#### Response:
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.veraison.policy+json

{
  "type": "opa",
  "name": "base",
  "uuid": "340d22f7-9eda-499f-9aa2-5af295d6d812",
  "active": false,
  "ctime": "2023-07-06 00:00:00",
  "rules": "hardware = \"AFFIRMING\" {\n          // secured state\n          state := bits.rsh(bits.and(evidence[\"psa-security-lifecycle\"], 0xFFFF0000), 8)\n          state >= 0x3000\n          state <= 0x30FF\n      } else = \"CONTRAINDICATED\"\n  }"
}
```

### Retrieving the active policy object

The active policy object for a scheme may be retrieved by omitting the UUID.

#### Request:
```http
GET /management/v1/policy/PSA_IOT HTTP/1.1
Host: veraison.example
Accept: application/vnd.veraison.policy+json
```

#### Response:
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.veraison.policy+json

{
  "type": "opa",
  "name": "base",
  "uuid": "ae19cc27-a449-1fb8-6c10-00f47ad1c55c",
  "active": true,
  "ctime": "2023-07-06 00:00:00",
  "rules": "hardware = \"AFFIRMING\"  // always affirm"
}
```

### Retrieving all policy objects for a scheme

Optionally, a name query param may be used to filter the result and only return
policies for the scheme associated with the specified name.

#### Request:
```http
GET /management/v1/policies/PSA_IOT&name=base HTTP/1.1
Host: veraison.example
Accept: application/vnd.veraison.policy+json
```

#### Response:
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.veraison.policies+json

[
  {
    "type": "opa",
    "name": "base",
    "uuid": "ae19cc27-a449-1fb8-6c10-00f47ad1c55c",
    "active": true,
    "ctime": "2023-07-06 00:00:00",
    "rules": "hardware = \"AFFIRMING\"  // always affirm"
  },
  {
    "type": "opa",
    "name": "base",
    "uuid": "340d22f7-9eda-499f-9aa2-5af295d6d812",
    "active": false,
    "ctime": "2023-07-06 00:00:00",
    "rules": "hardware = \"AFFIRMING\" {\n          // secured state\n          state := bits.rsh(bits.and(evidence[\"psa-security-lifecycle\"], 0xFFFF0000), 8)\n          state >= 0x3000\n          state <= 0x30FF\n      } else = \"CONTRAINDICATED\"\n  }"
  }
]
```

### Activate a policy

Set a given policy to become the active one. This operation atomically
deactivates any previously active policy for the scheme.

#### Request:
```http
POST /management/v1/policy/PSA_IOT/340d22f7-9eda-499f-9aa2-5af295d6d812/activate HTTP/1.1
Host: veraison.example
```

#### Response:
```http
HTTP/1.1 200 OK
```

### Deactivate all policies

#### Request:
```http
POST /management/v1/policies/PSA_IOT/deactivate HTTP/1.1
Host: veraison.example
```

#### Response:
```http
HTTP/1.1 200 OK
```

# Endorsements management

Endorsements are provisioned into Veraison by supply chain actors, packaged as
CoRIMs, via the [provisioning API]. Once provisioned, they are held in the
endorsement store and used for verification and CoSERV queries.

The endorsements management API lets an operator act on the contents of the
endorsement store as a whole, independently of who provisioned them. Supply
chain actors use the provisioning API to add their endorsements while the 
service operator uses the management API to look after the store.

Endorsements are selected using an endorsement query, a CBOR-encoded object
based on the CoSERV data model. This is the same query format used by the
`/activate` and `/deactivate` endpoints of the provisioning API. See the
[query format] in the provisioning API documentation for details.

The endorsements management API currently supports the following operation:

- **delete**: Whole CoRIMs, and all the triples they contain, are removed from
              the store. The granularity of deletion is the CoRIM: individual
              triples cannot be deleted. A CoRIM can only be deleted once it
              has been revoked.

[provisioning API]: ../endorsement-provisioning/README.md
[query format]: ../endorsement-provisioning/README.md#query-format

## Authorization

All endorsements management endpoints require the `manager` role. Depending on
the deployment, the role is checked using one of the following:

- **Keycloak**: an OAuth2 bearer token issued by Keycloak, from the `veraison`
                realm, sent as `Authorization: Bearer <token>`. The `manager`
                role must be assigned to the user in that realm.
- **Basic**: HTTP Basic authentication, sent as
             `Authorization: Basic <base64(username:password)>`. Users and
             their roles are defined in the service configuration. Basic
             authentication must only be used over TLS.

A production deployment must enable one of these. Requests without valid credentials, or
from a user without the `manager` role must be rejected.

## Endorsement management result

Endorsements management operations return an endorsement management result, describing
what the operation did. It is available both as JSON
(`application/vnd.veraison.endorsement-management-result+json`) and as CBOR
(`application/vnd.veraison.endorsement-management-result+cbor`). The client can choose the
format using the `Accept` header.

| Field         | CBOR key | Description                                                                 |
|---------------|----------|-----------------------------------------------------------------------------|
| `operation`   | 0        | The operation requested, e.g. `"delete"`.                                   |
| `status`      | 1        | Status of the operation: `processing`, `success` or `failed`.               |
| `dry-run`     | 2        | `true` if this was a dry run. Nothing in the store has changed.             |
| `affected`    | 3        | CoRIM IDs that the operation changed (or would change). Always present, even if it's empty. |
| `conflicting` | 4        | CoRIM IDs that prevented the operation from going through.                  |
| `expiry`      | 5        | Time at which the session resource expires. Asynchronous operations only.   |
| `details`     | 6        | Human-readable information. On `failed`, describes the error. May carry other details about the operation. |

The JSON form uses the field names as keys. The CBOR form uses the integer keys:

```cddl
endorsement-management-result = {
  &(operation: 0) => tstr
  &(status: 1) => tstr
  &(dry-run: 2) => bool
  &(affected: 3) => [ * corim-id ]
  ? &(conflicting: 4) => [ * corim-id ]
  ? &(expiry: 5) => tdate
  ? &(details: 6) => tstr
}

corim-id = $corim-id-type-choice ; from CoRIM
```

In JSON, CoRIM IDs are always strings; a UUID CoRIM ID is given in its
canonical string form.

## REST API

### Deleting CoRIMs

- CoRIMs are selected using the `rim-query` variant of the endorsement query,
  with CoRIM selectors only. An `environment-query`, or CoMID and CoSWID
  selectors, are rejected with `400 Bad Request`.
- Every selected CoRIM must have been revoked before it can be deleted.
- The operation is atomic: if any selected CoRIM found in the store cannot be
  deleted, nothing is deleted.
- The operation is idempotent: CoRIMs that are not in the store are ignored.
  Repeating a successful request also succeeds, with nothing left to delete.
- On success, `affected` lists the CoRIMs actually deleted by this request.

In the following example, only `corim-acme-gizmo-1.0.0` is in the store, so
it is the only CoRIM deleted.

#### Request:
```http
POST /management/v1/endorsements/delete HTTP/1.1
Host: veraison.example
Content-Type: application/vnd.veraison.endorsement-query-v1+cbor
Accept: application/vnd.veraison.endorsement-management-result+json

-- body in EDN

{
  / rim-selector / 3: [
    [ / corim / 2, / CoRIM id / "corim-acme-gizmo-1.0.0" ],
    [ / corim / 2, / CoRIM id / "corim-acme-gizmo-1.2.0" ]
  ]
}
```

#### Response:
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.veraison.endorsement-management-result+json

{
  "operation": "delete",
  "dry-run": false,
  "status": "success",
  "affected": [ "corim-acme-gizmo-1.0.0" ]
}
```

Sending the same request again returns `200 OK` with an empty `affected` list.

### Dry-running a deletion

Setting the `dry-run` query parameter to `true` checks the request exactly as
a real deletion would, without changing the store. `affected` lists the CoRIMs
that would be deleted.

#### Request:
```http
POST /management/v1/endorsements/delete?dry-run=true HTTP/1.1
Host: veraison.example
Content-Type: application/vnd.veraison.endorsement-query-v1+cbor
Accept: application/vnd.veraison.endorsement-management-result+cbor

-- body in EDN

{
  / rim-selector / 3: [
    [ / corim / 2, / CoRIM id / "corim-acme-gizmo-1.0.0" ]
  ]
}
```

#### Response:
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.veraison.endorsement-management-result+cbor

-- body in EDN

{
  / operation / 0: "delete",
  / status /    1: "success",
  / dry-run /   2: true,
  / affected /  3: [ "corim-acme-gizmo-1.0.0" ]
}
```

### Deleting CoRIMs that are not revoked

If any selected CoRIM has not been revoked, the request is rejected and
nothing is deleted. `conflicting` lists the CoRIMs that are blocking the
deletion. Revoke them first, then repeat the request.

#### Request:
```http
POST /management/v1/endorsements/delete HTTP/1.1
Host: veraison.example
Content-Type: application/vnd.veraison.endorsement-query-v1+cbor
Accept: application/vnd.veraison.endorsement-management-result+json

-- body in EDN

{
  / rim-selector / 3: [
    [ / corim / 2, / CoRIM id / "corim-acme-gizmo-1.0.0" ],
    [ / corim / 2, / CoRIM id / "corim-acme-gizmo-1.2.0" ]
  ]
}
```

#### Response:
```http
HTTP/1.1 409 Conflict
Content-Type: application/vnd.veraison.endorsement-management-result+json

{
  "operation": "delete",
  "status": "failed",
  "dry-run": false,
  "affected": [],
  "conflicting": [ "corim-acme-gizmo-1.2.0" ]
}
```

### Asynchronous operations

> [!NOTE]
> Asynchronous processing is not yet supported and has no confirmed roadmap.
> Until it is, the server ignores `Prefer: respond-async` and processes all
> requests synchronously.

Some endorsements management operations may take a while, for example, deleting
many CoRIMs. A client can ask for any endorsements management operation to be
processed asynchronously with the `Prefer: respond-async` header ([RFC 7240]).
This is only a preference: the server may still process the request
synchronously and respond with `200 OK`, so clients must handle both cases.

- If the request is accepted for asynchronous processing, the server responds
  with `201 Created`. The `Location` header points to a new session resource,
  and the body carries the current endorsement management result, with `status` set to
  `processing`. The `operation` field tells which operation the session is
  for.
- The client polls the session resource until `status` is `success` or
  `failed`. The final endorsement management result is the same as for a synchronous
  request, for example, `affected` lists the CoRIMs deleted.
- If the operation fails, for example because of a malformed query or a state
  conflict, the session ends with `status` set to `failed` and nothing in the
  store is changed. `details` describes the error and, for a state conflict,
  `conflicting` lists the CoRIMs that blocked the operation.
- The session resource is kept until the time given in `expiry`. After that,
  it may no longer exist, and polling it returns `404 Not Found`.
- An asynchronous operation cannot be cancelled.

[RFC 7240]: https://www.rfc-editor.org/rfc/rfc7240

The following example asks for a deletion to be processed asynchronously.

#### Request:
```http
POST /management/v1/endorsements/delete HTTP/1.1
Host: veraison.example
Content-Type: application/vnd.veraison.endorsement-query-v1+cbor
Accept: application/vnd.veraison.endorsement-management-result+json
Prefer: respond-async

-- body in EDN

{
  / rim-selector / 3: [
    [ / corim / 2, / CoRIM id / "corim-acme-gizmo-1.0.0" ],
    [ / corim / 2, / CoRIM id / "corim-acme-gizmo-1.2.0" ]
  ]
}
```

#### Response:
```http
HTTP/1.1 201 Created
Content-Type: application/vnd.veraison.endorsement-management-result+json
Location: /management/v1/endorsements/sessions/abc123

{
  "operation": "delete",
  "status": "processing",
  "dry-run": false,
  "affected": [],
  "expiry": "2026-12-31T12:00:00Z"
}
```

### Polling a session

The session resource returns the latest endorsement management result for the operation.

#### Request:
```http
GET /management/v1/endorsements/sessions/abc123 HTTP/1.1
Host: veraison.example
Accept: application/vnd.veraison.endorsement-management-result+json
```

#### Response:
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.veraison.endorsement-management-result+json

{
  "operation": "delete",
  "status": "success",
  "dry-run": false,
  "affected": [ "corim-acme-gizmo-1.0.0", "corim-acme-gizmo-1.2.0" ],
  "expiry": "2026-12-31T12:00:00Z"
}
```

