# OKDP connection needs

## 1. Purpose

[OKDP connection](connection.md) defines what a `connection` is. This document shows how a service uses one: it takes five needs, from the simplest to the most complete, and gives the YAML that solves each of them.

The starting point is a `HelmComponent`, which describes a Helm chart, and a `Release`, which is one deployed instance of it.

| Need | In short |
|---|---|
| [B1](#b1-a-release-uses-an-existing-service) | A release uses a service that already exists outside OKDP |
| [B2](#b2-several-releases-share-the-same-connection-info) | Several releases share the same connection info |
| [B3](#b3-one-release-uses-several-connections-of-the-same-type) | One release uses several connections of the same type |
| [B4](#b4-a-release-uses-another-release) | A release uses another release, with no address to type and in the right order |
| [B5](#b5-errors-are-found-before-deployment) | Errors are found before deployment |

Each need builds on the previous one. Hive Metastore and Trino are only examples. File names and folders are examples too.

Out of scope: asking a `provisioner` to create a resource with a `claim`. Here a release uses a `connection` directly, which [section 3.3](connection.md#33-binding) of the connection spec allows.

## 2. Names

| Name | Where | Meaning |
|---|---|---|
| `ConnectionInfo` | A kind | A `connection` written by hand: how to reach a service that already exists |
| `consumes` | `HelmComponent` | The connection info the component can receive. Each entry is an input, with a name and a `contract` |
| `consumes` | `Release` | What is plugged into each input: a `ConnectionInfo` or another `Release` |
| `provides` | `HelmComponent` | The connection info the component gives to others |

- `consumes` lists the connection info a component receives, not the data it reads.
- The same input name is used in the component and in the release.
- A `contract` is always given with its version, as the [connection spec](connection.md#4-contracts) requires.

In the diagrams, a rounded box is a release deployed by OKDP, a rectangle is connection info, and a cylinder is a service outside OKDP.

## 3. Needs

### B1. A release uses an existing service

**Need.** A release uses connection info that does not depend on the Helm chart. The person who deploys does not have to know the structure of the chart's `values`.

**Example.** The release `hms` uses an SQL database that already exists.

```mermaid
flowchart LR
  hms(["Release: hms"]) -- uses --> info["SQL connection info<br/>host, port, database"] -- points to --> db[("Existing SQL database<br/>outside OKDP")]
```

**Solution.** The author of the component declares the input, and writes once how it becomes `values`.

`components/hive-metastore.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: HelmComponent
metadata:
  name: hive-metastore
spec:
  chart:
    repository: oci://quay.io/okdp/charts
    name: hive-metastore
    version: 1.4.0
  consumes:
    database:
      contract: database
      version: 1
  templateFile: hive-metastore.values.tpl
```

`components/hive-metastore.values.tpl`

```yaml
serviceName: {{ .release.name }}
{{- with .connections.database }}
db:
  driverName: {{ .engine }}
  host: {{ .host }}
  port: {{ .port }}
  databaseName: {{ .dbName }}
  user:
    password:
      secretName: {{ .secretRef.name }}
      propertyName: password
extraEnvRaw:
  - name: HIVEMS_USER
    valueFrom:
      secretKeyRef:
        name: {{ .secretRef.name }}
        key: username
{{- end }}
```

The person who deploys describes the database, then plugs it in.

`connections/sql-existing.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: ConnectionInfo
metadata:
  name: sql-existing
  namespace: analytics
spec:
  contract: database
  version: 1
  values:
    engine: postgresql
    host: postgres.example.org
    port: 5432
    dbName: metastore
    secretRef:
      name: sql-existing
```

`releases/hms.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: Release
metadata:
  name: hms
  namespace: analytics
spec:
  component: hive-metastore
  consumes:
    database:
      kind: ConnectionInfo
      name: sql-existing
```

**Why it works.**

- The `ConnectionInfo` follows the [`database` contract](connection/database.md), not the chart. Nothing in it is specific to Hive Metastore.
- Only the template knows that this chart calls the database name `db.databaseName`. If the chart changes, only the template changes.
- The password is never in these files. `secretRef` names a Secret that already exists in the namespace.

### B2. Several releases share the same connection info

**Need.** Connection info is declared once and used by several releases, without copy and paste. If the address changes, only one place is edited.

**Example.** `hms` and `trino` both use the same S3 connection info.

```mermaid
flowchart LR
  hms(["Release: hms"]) -- uses --> info["S3 connection info<br/>declared once"]
  trino(["Release: trino"]) -- uses --> info
  info -- points to --> s3[("Existing S3 storage<br/>outside OKDP")]
```

**Solution.** The storage is one `ConnectionInfo`.

`connections/s3-existing.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: ConnectionInfo
metadata:
  name: s3-existing
  namespace: analytics
spec:
  contract: s3
  version: 1
  values:
    endpoint: https://s3.example.org
    region: us-east-1
    buckets: [warehouse]
    pathStyle: true
    secretRef:
      name: s3-existing
```

Both components declare a `storage` input. In `components/hive-metastore.yaml`, it is added next to `database`:

```yaml
  consumes:
    database:
      contract: database
      version: 1
    storage:
      contract: s3
      version: 1
```

Its template gets the matching lines:

```yaml
{{- with .connections.storage }}
s3:
  url: {{ .endpoint }}
  warehouseDirectory: {{ index .buckets 0 }}
  accessKey:
    secretName: {{ .secretRef.name }}
    propertyName: accessKey
  secretKey:
    secretName: {{ .secretRef.name }}
    propertyName: secretKey
{{- end }}
```

Each release then names the same object. The `trino` component is shown in full in B3.

`releases/hms.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: Release
metadata:
  name: hms
  namespace: analytics
spec:
  component: hive-metastore
  consumes:
    database:
      kind: ConnectionInfo
      name: sql-existing
    storage:
      kind: ConnectionInfo
      name: s3-existing
```

`releases/trino.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: Release
metadata:
  name: trino
  namespace: analytics
spec:
  component: trino
  consumes:
    storage:
      kind: ConnectionInfo
      name: s3-existing
```

**Why it works.**

- A release holds a reference, never a copy. A new endpoint is changed in `s3-existing` only.
- The two charts need different `values` for the same storage. Each template does its own translation.
- The references also tell which releases depend on a service, for example before a password is changed.

### B3. One release uses several connections of the same type

**Need.** One release uses several connection infos of the same type on separate inputs, and says which input receives which one.

**Example.** One `trino` release uses two Hive Metastores, for the catalogs `bronze` and `gold`.

```mermaid
flowchart LR
  trino(["Release: trino"]) -- "uses (catalog bronze)" --> b["HMS bronze<br/>connection info"] -- points to --> hb[("HMS bronze<br/>outside OKDP")]
  trino -- "uses (catalog gold)" --> g["HMS gold<br/>connection info"] -- points to --> hg[("HMS gold<br/>outside OKDP")]
```

**Solution.** The input accepts several connections with `many: true`.

`components/trino.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: HelmComponent
metadata:
  name: trino
spec:
  chart:
    repository: https://trinodb.github.io/charts
    name: trino
    version: 1.42.1
  consumes:
    storage:
      contract: s3
      version: 1
    metastores:
      contract: hive-metastore
      version: 1
      many: true
  templateFile: trino.values.tpl
```

The release gives a name to each one. Here the name becomes the name of the Trino catalog.

`releases/trino.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: Release
metadata:
  name: trino
  namespace: analytics
spec:
  component: trino
  consumes:
    storage:
      kind: ConnectionInfo
      name: s3-existing
    metastores:
      bronze:
        kind: ConnectionInfo
        name: hms-bronze
      gold:
        kind: ConnectionInfo
        name: hms-gold
```

`connections/hms-bronze.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: ConnectionInfo
metadata:
  name: hms-bronze
  namespace: analytics
spec:
  contract: hive-metastore
  version: 1
  values:
    thriftUri: thrift://hms-bronze.example.org:9083
```

`connections/hms-gold.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: ConnectionInfo
metadata:
  name: hms-gold
  namespace: analytics
spec:
  contract: hive-metastore
  version: 1
  values:
    thriftUri: thrift://hms-gold.example.org:9083
```

The template writes one catalog for each entry.

`components/trino.values.tpl`

```yaml
{{- $storage := .connections.storage }}
catalogs:
{{- range $catalog, $metastore := .connections.metastores }}
  {{ $catalog }}: |
    connector.name=hive
    hive.metastore.uri={{ $metastore.thriftUri }}
    {{- with $storage }}
    fs.native-s3.enabled=true
    s3.endpoint={{ .endpoint }}
    s3.region={{ .region }}
    s3.path-style-access={{ .pathStyle }}
    s3.aws-access-key=${ENV:S3_ACCESS_KEY}
    s3.aws-secret-key=${ENV:S3_SECRET_KEY}
    {{- end }}
{{- end }}
{{- with $storage }}
env:
  - name: S3_ACCESS_KEY
    valueFrom:
      secretKeyRef:
        name: {{ .secretRef.name }}
        key: accessKey
  - name: S3_SECRET_KEY
    valueFrom:
      secretKeyRef:
        name: {{ .secretRef.name }}
        key: secretKey
{{- end }}
```

**Why it works.**

- A third catalog is one more entry in the release. The component and the template do not change.
- Without `many`, an input accepts one connection only. Several on such an input is an error, and so is an unnamed one on an input with `many`.

The `hive-metastore` contract does not exist in the `connection/` folder yet. It is assumed here to hold one property, `thriftUri`.

### B4. A release uses another release

**Need.** The service to reach is itself deployed by OKDP:

- **B4a, nothing typed twice:** that release gives its own connection info. Nobody types its internal address.
- **B4b, right order:** OKDP finds in which order to deploy the two releases, and refuses a circular dependency.

**Example.** `trino` uses the connection info that the release `hms` gives.

```mermaid
flowchart LR
  trino(["Release: trino<br/>2. deployed next"]) -- uses --> info["HMS connection info<br/>generated"] -- given by --> hms(["Release: hms<br/>1. deployed first"])
```

**Solution.** The component says what it gives, with `provides`. This is added to `components/hive-metastore.yaml`:

```yaml
  provides:
    contract: hive-metastore
    version: 1
    templateFile: hive-metastore.connection.tpl
```

`components/hive-metastore.connection.tpl`

```yaml
thriftUri: thrift://{{ .release.name }}.{{ .release.namespace }}.svc.cluster.local:9083
```

The release `trino` names the release `hms` instead of a `ConnectionInfo`.

`releases/trino.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: Release
metadata:
  name: trino
  namespace: analytics
spec:
  component: trino
  consumes:
    storage:
      kind: ConnectionInfo
      name: s3-existing
    metastores:
      hive:
        kind: Release
        name: hms
```

**Why it works.**

- **B4a:** the address is computed from the name and the namespace of the release. Trino receives `thrift://hms.analytics.svc.cluster.local:9083`.
- **B4b:** the reference to `hms` is also the dependency, so `hms` is deployed before `trino`. Nobody writes the order by hand.
- If `hms` also used `trino`, directly or through other releases, no order would be possible. The deployment is refused and the message says that the dependency is circular.
- The template of `trino` is the same as in B3. It does not know whether the metastore is inside or outside OKDP, so moving from one to the other changes two lines in the release.

### B5. Errors are found before deployment

**Need.** The deployment is refused if the type of the connection info is not the one the input expects, or if a required property is missing.

**Example.** S3 connection info is given to `hms` where it expects an SQL database.

```mermaid
flowchart LR
  hms(["Release: hms<br/>expects SQL"]) -. "REFUSED before deployment" .-> info["S3 connection info"]
```

**Solution.** Two checks, made on the files alone, with no access to a cluster.

**1. The contract is the same on both sides.** This release is refused:

```yaml
  consumes:
    database:
      kind: ConnectionInfo
      name: s3-existing
```

The input `database` expects the contract `database`, version `1`, and `s3-existing` follows `s3`, version `1`. The message names the release, the input and the two contracts.

**2. The values respect the contract.** An engine cannot read the tables of a contract document, so the properties of the contract are also written as a JSON Schema.

`contracts/database.yaml`

```yaml
apiVersion: okdp.io/v1alpha1
kind: Contract
metadata:
  name: database
spec:
  version: 1
  connection:
    type: object
    required: [engine, host, port, dbName, secretRef]
    properties:
      engine: { type: string }
      host: { type: string }
      port: { type: integer }
      dbName: { type: string }
      secretRef:
        type: object
        required: [name]
        properties:
          name: { type: string }
      serverVersion: { type: string }
      extensions: { type: array, items: { type: string } }
      tls: { enum: [required, verify] }
```

If `dbName` is missing from `sql-existing`, the deployment is refused and the message names `dbName`.

**Why it works.**

- The type is a `contract` with a version, not a word to interpret. Two contracts are the same or they are not.
- The same checks apply to a `ConnectionInfo` written by hand and to the connection info given by a release. A mistake in a `provides` template is found too.
- They need no cluster, so they run in the offline CLI as well as in the operator, as the [engine spec](engine.md#31-cli-and-operator) requires.
- They do not test that the service answers, or that the Secret exists.

## 4. Points to decide

This section is here for the review. It is removed once the points are decided.

### 4.1 The key that plugs a connection into a release

The first proposal used `connections` in the component, `connections` in the release and `kind: Connection`: the same word for three things. `kind: ConnectionInfo` solves one part. The key must still say who depends on whom, and work in both the component and the release.

| Key | For | Against | Already used by |
|---|---|---|---|
| **`consumes`** (used here) | Gives the direction. Opposite of `provides`: one side gives a contract, the other receives it | On a data platform, can suggest reading data, for example a Kafka topic. Close to "consumer", where the connection spec says `claimer` | [BOSH](https://bosh.io/docs/links/), with `provides`, in both the definition and the deployment. [Backstage](https://backstage.io/docs/features/software-catalog/descriptor-format/), `consumesApis` and `providesApis` |
| `requires` | Gives the direction. Known pair with `provides` | Sounds mandatory, even for an optional input | [Juju charms](https://canonical.com/juju/docs/charmcraft/stable/reference/files/charmcraft-yaml-file/), with `provides` |
| `uses` | Short, and the word used in the diagrams | Vaguer, no known reference | - |
| `connectsTo` | Very clear in the release | Not the opposite of `provides`. Repeats "connection" | - |
| `egress` | Gives a direction | In Kubernetes, `egress` is the outgoing traffic a [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) allows. Readers would expect a network rule, and OKDP may need the word for real ones | NetworkPolicy, with another meaning |
| `connections` | Simple | No direction, and the repetition described above | - |

Proposal: `consumes` and `provides`. If `consumes` is refused, `requires` and `provides`.

### 4.2 An input with nothing plugged in

Today nothing says if an input can stay empty, so `hms` without a database would be accepted and fail once deployed.

Proposal: an input is mandatory, unless the component says `optional: true`. BOSH has the same rule.

### 4.3 Connection info from another namespace

A pod cannot read a Secret from another namespace. A release that uses a `ConnectionInfo` from another namespace would be accepted, then fail.

Proposal: a release uses only the `ConnectionInfo` of its own namespace. Sharing between projects is a separate need, already out of scope in [#24](https://github.com/OKDP/OKDP/issues/24).

### 4.4 Templates are not YAML

The [engine spec](engine.md#32-input-format) says that all inputs are YAML and follow the KRM. The `.tpl` files here are Go templates.

- Put the template in the component, as a YAML string. The rule stays, but long templates are harder to read and to check.
- Keep separate files, and allow them in the engine spec.

Proposal: separate files.

The rule must also say which functions a template can use, and how it reads an optional property that is not set, such as `pathStyle` in B3.
