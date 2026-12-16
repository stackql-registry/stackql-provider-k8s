---
title: k8s
hide_title: false
hide_table_of_contents: false
keywords:
  - k8s
  - kubernetes
  - stackql
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: Query, deploy and manage Kubernetes resources using SQL
custom_edit_url: null
image: /img/stackql-k8s-provider-featured-image.png
id: 'provider-intro'
softwareApplication: true
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';

Query, provision and operate Kubernetes cluster resources - pods, deployments, services, config maps, RBAC and every other built-in control plane API group - using SQL. The provider works against any conformant cluster (kind, EKS, GKE, AKS, OpenShift, k3s, bare metal) and covers all built-in API groups including subresources such as `status`, `scale` and `log`.


:::info[Provider Summary] 

total services: __20__  
total resources: __172__  
source project: __[stackql-provider-k8s](https://github.com/stackql-registry/stackql-provider-k8s)__  

:::

See also:
[[` SHOW `]](https://stackql.io/docs/language-spec/show) [[` DESCRIBE `]](https://stackql.io/docs/language-spec/describe)  [[` REGISTRY `]](https://stackql.io/docs/language-spec/registry)
* * *

## Installation

To pull the latest version of the `k8s` provider, run the following command:

```bash
REGISTRY PULL k8s;
```
> To view previous provider versions or to pull a specific provider version, see [here](https://stackql.io/docs/language-spec/registry).

## Connecting to a cluster

The API server endpoint is supplied in the `WHERE` clause of each query using two server parameters:

- <CopyableCode code="cluster_addr" /> - hostname and port of the Kubernetes API server endpoint (default: `localhost`)
- <CopyableCode code="protocol" /> - `http` or `https` (default: `https`)

```sql
SELECT json_extract(metadata, '$.name') AS name,
       json_extract(status, '$.phase') AS phase
FROM k8s.core.pods
WHERE protocol = 'http'
AND cluster_addr = 'localhost:8001'
AND namespace = 'default';
```

Both parameters can be defaulted from environment variables, removing them from the `WHERE` clause entirely:

- <CopyableCode code="KUBE_HOST" /> - default for `cluster_addr`; the hostname and port only, with no scheme (this differs from the Terraform variable of the same name, which takes a full URI)
- <CopyableCode code="KUBE_PROTOCOL" /> - default for `protocol`

```bash
export KUBE_HOST='localhost:8001'
export KUBE_PROTOCOL='http'
```

```sql
SELECT json_extract(metadata, '$.name') AS name
FROM k8s.core.pods
WHERE namespace = 'default';
```

An explicit `WHERE` value always takes precedence over the environment variable.

> `cluster_addr` must currently be a dot-free hostname (`localhost`, or a hosts-file alias for a remote endpoint) - bare IP addresses and fully qualified domain names are not yet supported for direct connections. The `kubectl proxy` workflow below is unaffected.

## Authentication

The provider default is `null_auth` (no credentials), designed for the `kubectl proxy` workflow - the proxy authenticates to the cluster using your kubeconfig (including cloud credential plugins for EKS, GKE and AKS), and StackQL connects to the local proxy port with no additional configuration:

```bash
kubectl proxy --port=8001
```

then in a separate terminal:

```bash
stackql shell
```

```sql
SELECT json_extract(metadata, '$.name') AS name
FROM k8s.core.namespaces
WHERE protocol = 'http' AND cluster_addr = 'localhost:8001';
```

This works with any cluster your `kubectl` can reach and is the recommended vector.

<details>

<summary>Direct access using a bearer token</summary>

To connect directly to the API server (no proxy), supply a bearer token via the `--auth` flag using the <CopyableCode code="KUBE_TOKEN" /> environment variable (the same variable the Terraform `kubernetes` provider uses), along with the cluster CA bundle:

```bash

export KUBE_TOKEN='eyJhbGciOiJ...'
AUTH='{ "k8s": { "type": "bearer", "credentialsenvvar": "KUBE_TOKEN" }}'
stackql shell --auth="${AUTH}" --tls.CABundle cluster-ca.pem

```
or using PowerShell:

```powershell

$env:KUBE_TOKEN = 'eyJhbGciOiJ...'
$Auth = "{ 'k8s': { 'type': 'bearer', 'credentialsenvvar': 'KUBE_TOKEN' }}"
stackql.exe shell --auth=$Auth --tls.CABundle cluster-ca.pem

```

A service account token can be created with `kubectl create token <serviceaccount>`. For managed clusters, obtain a token from the platform credential helper and pass it the same way, for example:

```bash
export KUBE_TOKEN=$(aws eks get-token --cluster-name my-cluster | jq -r .status.token)
```

> Tokens issued by cloud credential helpers are short lived (typically 15 minutes) and are not refreshed automatically - for long running sessions prefer the `kubectl proxy` vector. Client certificate (mTLS) authentication and native kubeconfig resolution are not currently supported; use `kubectl proxy` for those clusters. Alternatively `--tls.allowInsecure=true` skips CA verification (not recommended).

</details>

## Example Queries

Try the following queries using `stackql shell`, or run them from a script or CI pipeline with `stackql exec`. Row columns are the top-level fields of each Kubernetes object (`metadata`, `spec`, `status`, ...); nested values are addressed with `json_extract`. The queries below assume `KUBE_HOST` and `KUBE_PROTOCOL` are set (or add `protocol` and `cluster_addr` to each `WHERE` clause).

### Pod estate

All pods in the cluster with their phase and node placement:

```sql
SELECT json_extract(metadata, '$.namespace') AS namespace,
       json_extract(metadata, '$.name') AS name,
       json_extract(status, '$.phase') AS phase,
       json_extract(spec, '$.nodeName') AS node
FROM k8s.core.pods_all_namespaces;
```

Pods that are not running - a one-line cluster health check:

```sql
SELECT json_extract(metadata, '$.namespace') AS namespace,
       json_extract(metadata, '$.name') AS name,
       json_extract(status, '$.phase') AS phase
FROM k8s.core.pods_all_namespaces
WHERE json_extract(status, '$.phase') NOT IN ('Running', 'Succeeded');
```

### Deployment rollout state

Desired versus ready replicas for every deployment in a namespace:

```sql
SELECT json_extract(metadata, '$.name') AS name,
       json_extract(spec, '$.replicas') AS want,
       json_extract(status, '$.readyReplicas') AS ready
FROM k8s.apps.deployments
WHERE namespace = 'default';
```

### Node inventory

Kubelet version, OS image, and schedulability per node:

```sql
SELECT json_extract(metadata, '$.name') AS name,
       json_extract(status, '$.nodeInfo.kubeletVersion') AS kubelet,
       json_extract(status, '$.nodeInfo.osImage') AS os,
       json_extract(spec, '$.unschedulable') AS cordoned
FROM k8s.core.nodes;
```

### RBAC audit

Who is bound to `cluster-admin`:

```sql
SELECT json_extract(metadata, '$.name') AS binding,
       subjects
FROM k8s.rbac.cluster_role_bindings
WHERE json_extract(role_ref, '$.name') = 'cluster-admin';
```

### Warning events

Recent warning events across the cluster, most likely the first place to look when something is off:

```sql
SELECT json_extract(metadata, '$.namespace') AS namespace,
       reason,
       message
FROM k8s.core.events_all_namespaces
WHERE type = 'Warning';
```

### Provision, mutate and tear down

Mutations use the same SQL grammar - `INSERT` creates an object, `UPDATE` applies a merge patch, `REPLACE` performs a full update and `DELETE` removes it. Body columns are the native wire property names (`metadata`, `spec`, `data`). A configmap end to end:

```sql
-- create
INSERT INTO k8s.core.config_maps(namespace, metadata, data)
SELECT 'default', '{"name": "app-config"}', '{"greeting": "hello"}';

-- partial update (merge patch)
UPDATE k8s.core.config_maps
SET data = '{"mood": "optimistic"}'
WHERE namespace = 'default' AND name = 'app-config';

-- remove it
DELETE FROM k8s.core.config_maps
WHERE namespace = 'default' AND name = 'app-config';
```

Subresources are first-class resources - scale a deployment through its `scale` subresource:

```sql
UPDATE k8s.apps.deployments_scale
SET spec = '{"replicas": 3}'
WHERE namespace = 'default' AND name = 'web';
```

`SELECT ... LIMIT n` is pushed down to the API server as the Kubernetes `limit` parameter, and list pagination (`continue` tokens) is traversed transparently - a `SELECT` returns all rows even when the API server caps page sizes.


## Services
<div class="row">
<div class="providerDocColumn">
<a href="/services/admissionregistration/">admissionregistration</a><br />
<a href="/services/apiextensions/">apiextensions</a><br />
<a href="/services/apiregistration/">apiregistration</a><br />
<a href="/services/apps/">apps</a><br />
<a href="/services/authentication/">authentication</a><br />
<a href="/services/authorization/">authorization</a><br />
<a href="/services/autoscaling/">autoscaling</a><br />
<a href="/services/batch/">batch</a><br />
<a href="/services/certificates/">certificates</a><br />
<a href="/services/coordination/">coordination</a><br />
</div>
<div class="providerDocColumn">
<a href="/services/core/">core</a><br />
<a href="/services/discovery/">discovery</a><br />
<a href="/services/events/">events</a><br />
<a href="/services/flowcontrol/">flowcontrol</a><br />
<a href="/services/networking/">networking</a><br />
<a href="/services/node/">node</a><br />
<a href="/services/policy/">policy</a><br />
<a href="/services/rbac/">rbac</a><br />
<a href="/services/scheduling/">scheduling</a><br />
<a href="/services/storage/">storage</a><br />
</div>
</div>
