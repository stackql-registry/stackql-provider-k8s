--- 
title: events_all_namespaces
hide_title: false
hide_table_of_contents: false
keywords:
  - events_all_namespaces
  - events
  - k8s
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the events_all_namespaces resource in the k8s events service using SQL"
custom_edit_url: null
image: /img/stackql-k8s-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>events_all_namespaces</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="events_all_namespaces" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="k8s.events.events_all_namespaces" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="action" /></td>
    <td><code>string</code></td>
    <td>action is what action was taken/failed regarding to the regarding object. It is machine-readable. This field cannot be empty for new Events and it can have at most 128 characters.</td>
</tr>
<tr>
    <td><CopyableCode code="api_version" /></td>
    <td><code>string</code></td>
    <td>APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. More info: https:​//git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources (wire: apiVersion)</td>
</tr>
<tr>
    <td><CopyableCode code="deprecated_count" /></td>
    <td><code>integer (int32)</code></td>
    <td>deprecatedCount is the deprecated field assuring backward compatibility with core.v1 Event type. (wire: deprecatedCount)</td>
</tr>
<tr>
    <td><CopyableCode code="deprecated_first_timestamp" /></td>
    <td><code>string (date-time)</code></td>
    <td>deprecatedFirstTimestamp is the deprecated field assuring backward compatibility with core.v1 Event type. (wire: deprecatedFirstTimestamp)</td>
</tr>
<tr>
    <td><CopyableCode code="deprecated_last_timestamp" /></td>
    <td><code>string (date-time)</code></td>
    <td>deprecatedLastTimestamp is the deprecated field assuring backward compatibility with core.v1 Event type. (wire: deprecatedLastTimestamp)</td>
</tr>
<tr>
    <td><CopyableCode code="deprecated_source" /></td>
    <td><code>object</code></td>
    <td>deprecatedSource is the deprecated field assuring backward compatibility with core.v1 Event type. (wire: deprecatedSource)</td>
</tr>
<tr>
    <td><CopyableCode code="event_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>eventTime is the time when this Event was first observed. It is required. (wire: eventTime)</td>
</tr>
<tr>
    <td><CopyableCode code="kind" /></td>
    <td><code>string</code></td>
    <td>Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. More info: https:​//git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds</td>
</tr>
<tr>
    <td><CopyableCode code="metadata" /></td>
    <td><code>object</code></td>
    <td>Standard object's metadata. More info: https:​//git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata</td>
</tr>
<tr>
    <td><CopyableCode code="note" /></td>
    <td><code>string</code></td>
    <td>note is a human-readable description of the status of this operation. Maximal length of the note is 1kB, but libraries should be prepared to handle values up to 64kB.</td>
</tr>
<tr>
    <td><CopyableCode code="reason" /></td>
    <td><code>string</code></td>
    <td>reason is why the action was taken. It is human-readable. This field cannot be empty for new Events and it can have at most 128 characters.</td>
</tr>
<tr>
    <td><CopyableCode code="regarding" /></td>
    <td><code>object</code></td>
    <td>regarding contains the object this Event is about. In most cases it's an Object reporting controller implements, e.g. ReplicaSetController implements ReplicaSets and this event is emitted because it acts on some changes in a ReplicaSet object. (x-kubernetes-map-type: atomic)</td>
</tr>
<tr>
    <td><CopyableCode code="related" /></td>
    <td><code>object</code></td>
    <td>related is the optional secondary object for more complex actions. E.g. when regarding object triggers a creation or deletion of related object. (x-kubernetes-map-type: atomic)</td>
</tr>
<tr>
    <td><CopyableCode code="reporting_controller" /></td>
    <td><code>string</code></td>
    <td>reportingController is the name of the controller that emitted this Event, e.g. `kubernetes.io/kubelet`. This field cannot be empty for new Events. (wire: reportingController)</td>
</tr>
<tr>
    <td><CopyableCode code="reporting_instance" /></td>
    <td><code>string</code></td>
    <td>reportingInstance is the ID of the controller instance, e.g. `kubelet-xyzf`. This field cannot be empty for new Events and it can have at most 128 characters. (wire: reportingInstance)</td>
</tr>
<tr>
    <td><CopyableCode code="series" /></td>
    <td><code>object</code></td>
    <td>series is data about the Event series this event represents or nil if it's a singleton Event.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>type is the type of this event (Normal, Warning), new types could be added in the future. It is machine-readable. This field cannot be empty for new Events.</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-protocol"><code>protocol</code></a>, <a href="#parameter-cluster_addr"><code>cluster_addr</code></a></td>
    <td><a href="#parameter-allow_watch_bookmarks"><code>allow_watch_bookmarks</code></a>, <a href="#parameter-continue"><code>continue</code></a>, <a href="#parameter-field_selector"><code>field_selector</code></a>, <a href="#parameter-label_selector"><code>label_selector</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-pretty"><code>pretty</code></a>, <a href="#parameter-resource_version"><code>resource_version</code></a>, <a href="#parameter-resource_version_match"><code>resource_version_match</code></a>, <a href="#parameter-send_initial_events"><code>send_initial_events</code></a>, <a href="#parameter-shard_selector"><code>shard_selector</code></a>, <a href="#parameter-timeout_seconds"><code>timeout_seconds</code></a>, <a href="#parameter-watch"><code>watch</code></a></td>
    <td>list or watch objects of kind Event</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-cluster_addr">
    <td><CopyableCode code="cluster_addr" /></td>
    <td><code>string</code></td>
    <td>(default: localhost, x-stackQL-envVar: KUBE_HOST)</td>
</tr>
<tr id="parameter-protocol">
    <td><CopyableCode code="protocol" /></td>
    <td><code>string</code></td>
    <td>(default: https, enum: &#91;https, http&#93;, x-stackQL-envVar: KUBE_PROTOCOL)</td>
</tr>
<tr id="parameter-allow_watch_bookmarks">
    <td><CopyableCode code="allow_watch_bookmarks" /></td>
    <td><code>boolean</code></td>
    <td>allowWatchBookmarks requests watch events with type "BOOKMARK". Servers that do not implement bookmarks may ignore this flag and bookmarks are sent at the server's discretion. Clients should not assume bookmarks are returned at any specific interval, nor may they assume the server will send any BOOKMARK event during a session. If this is not a watch, this field is ignored. (wire: allowWatchBookmarks)</td>
</tr>
<tr id="parameter-continue">
    <td><CopyableCode code="continue" /></td>
    <td><code>string</code></td>
    <td>The continue option should be set when retrieving more results from the server. Since this value is server defined, clients may only use the continue value from a previous query result with identical query parameters (except for the value of continue) and the server may reject a continue value it does not recognize. If the specified continue value is no longer valid whether due to expiration (generally five to fifteen minutes) or a configuration change on the server, the server will respond with a 410 ResourceExpired error together with a continue token. If the client needs a consistent list, it must restart their list without the continue field. Otherwise, the client may send another list request with the token received with the 410 error, the server will respond with a list starting from the next key, but from the latest snapshot, which is inconsistent from the previous list results - objects that are created, modified, or deleted after the first list request will be included in the response, as long as their keys are after the "next key".  This field is not supported when watch is true. Clients may start a watch from the last resourceVersion value returned by the server and not miss any modifications.</td>
</tr>
<tr id="parameter-field_selector">
    <td><CopyableCode code="field_selector" /></td>
    <td><code>string</code></td>
    <td>A selector to restrict the list of returned objects by their fields. Defaults to everything. (wire: fieldSelector)</td>
</tr>
<tr id="parameter-label_selector">
    <td><CopyableCode code="label_selector" /></td>
    <td><code>string</code></td>
    <td>A selector to restrict the list of returned objects by their labels. Defaults to everything. (wire: labelSelector)</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer</code></td>
    <td>limit is a maximum number of responses to return for a list call. If more items exist, the server will set the `continue` field on the list metadata to a value that can be used with the same initial query to retrieve the next set of results. Setting a limit may return fewer than the requested amount of items (up to zero items) in the event all requested objects are filtered out and clients should only use the presence of the continue field to determine whether more results are available. Servers may choose not to support the limit argument and will return all of the available results. If limit is specified and the continue field is empty, clients may assume that no more results are available. This field is not supported if watch is true.  The server guarantees that the objects returned when using continue will be identical to issuing a single list call without a limit - that is, no objects created, modified, or deleted after the first request is issued will be included in any subsequent continued requests. This is sometimes referred to as a consistent snapshot, and ensures that a client that is using limit to receive smaller chunks of a very large result can ensure they see all possible objects. If objects are updated during a chunked list the version of the object that was present at the time the first list result was calculated is returned.</td>
</tr>
<tr id="parameter-pretty">
    <td><CopyableCode code="pretty" /></td>
    <td><code>string</code></td>
    <td>If 'true', then the output is pretty printed. Defaults to 'false' unless the user-agent indicates a browser or command-line HTTP tool (curl and wget).</td>
</tr>
<tr id="parameter-resource_version">
    <td><CopyableCode code="resource_version" /></td>
    <td><code>string</code></td>
    <td>resourceVersion sets a constraint on what resource versions a request may be served from. See https:​//kubernetes.io/docs/reference/using-api/api-concepts/#resource-versions for details.  Defaults to unset (wire: resourceVersion)</td>
</tr>
<tr id="parameter-resource_version_match">
    <td><CopyableCode code="resource_version_match" /></td>
    <td><code>string</code></td>
    <td>resourceVersionMatch determines how resourceVersion is applied to list calls. It is highly recommended that resourceVersionMatch be set for list calls where resourceVersion is set See https:​//kubernetes.io/docs/reference/using-api/api-concepts/#resource-versions for details.  Defaults to unset (wire: resourceVersionMatch)</td>
</tr>
<tr id="parameter-send_initial_events">
    <td><CopyableCode code="send_initial_events" /></td>
    <td><code>boolean</code></td>
    <td>`sendInitialEvents=true` may be set together with `watch=true`. In that case, the watch stream will begin with synthetic events to produce the current state of objects in the collection. Once all such events have been sent, a synthetic "Bookmark" event  will be sent. The bookmark will report the ResourceVersion (RV) corresponding to the set of objects, and be marked with `"k8s.io/initial-events-end": "true"` annotation. Afterwards, the watch stream will proceed as usual, sending watch events corresponding to changes (subsequent to the RV) to objects watched.  When `sendInitialEvents` option is set, we require `resourceVersionMatch` option to also be set. The semantic of the watch request is as following: - `resourceVersionMatch` = NotOlderThan   is interpreted as "data at least as new as the provided `resourceVersion`"   and the bookmark event is send when the state is synced   to a `resourceVersion` at least as fresh as the one provided by the ListOptions.   If `resourceVersion` is unset, this is interpreted as "consistent read" and the   bookmark event is send when the state is synced at least to the moment   when request started being processed. - `resourceVersionMatch` set to any other value or unset   Invalid error is returned.  Defaults to true if `resourceVersion=""` or `resourceVersion="0"` (for backward compatibility reasons) and to false otherwise. (wire: sendInitialEvents)</td>
</tr>
<tr id="parameter-shard_selector">
    <td><CopyableCode code="shard_selector" /></td>
    <td><code>string</code></td>
    <td>shardSelector restricts the list of returned objects using a CEL-based shard selector expression. The format uses the shardRange() function combined with || (logical OR) to specify one or more hash ranges:    shardRange(object.metadata.uid, '0x0', '0x8000000000000000')   shardRange(object.metadata.uid, '0x0', '0x8000000000000000') || shardRange(object.metadata.uid, '0x8000000000000000', '0x10000000000000000')  Field paths use CEL-style object-rooted syntax (e.g. "object.metadata.uid"), NOT the fieldSelector format ("metadata.uid"). Currently supported paths:   - object.metadata.uid   - object.metadata.namespace  hexStart and hexEnd are single-quoted CEL string literals with a '0x' prefix, defining the inclusive lower and exclusive upper bounds over the 64-bit FNV-1a hash space. The full range is &#91;0x0, 0x10000000000000000), where the exclusive upper bound equals 2^64.  Examples:   2-shard split:     shard 0: shardRange(object.metadata.uid, '0x0000000000000000', '0x8000000000000000')     shard 1: shardRange(object.metadata.uid, '0x8000000000000000', '0x10000000000000000')   4-shard split:     shard 0: shardRange(object.metadata.uid, '0x0000000000000000', '0x4000000000000000')     shard 1: shardRange(object.metadata.uid, '0x4000000000000000', '0x8000000000000000')     shard 2: shardRange(object.metadata.uid, '0x8000000000000000', '0xc000000000000000')     shard 3: shardRange(object.metadata.uid, '0xc000000000000000', '0x10000000000000000')  This is an alpha field and requires enabling the ShardedListAndWatch feature gate. (wire: shardSelector)</td>
</tr>
<tr id="parameter-timeout_seconds">
    <td><CopyableCode code="timeout_seconds" /></td>
    <td><code>integer</code></td>
    <td>Timeout for the list/watch call. This limits the duration of the call, regardless of any activity or inactivity. (wire: timeoutSeconds)</td>
</tr>
<tr id="parameter-watch">
    <td><CopyableCode code="watch" /></td>
    <td><code>boolean</code></td>
    <td>Watch for changes to the described resources and return them as a stream of add, update, and remove notifications. Specify resourceVersion.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

list or watch objects of kind Event

```sql
SELECT
action,
api_version,
deprecated_count,
deprecated_first_timestamp,
deprecated_last_timestamp,
deprecated_source,
event_time,
kind,
metadata,
note,
reason,
regarding,
related,
reporting_controller,
reporting_instance,
series,
type
FROM k8s.events.events_all_namespaces
WHERE protocol = '{{ protocol }}' -- required
AND cluster_addr = '{{ cluster_addr }}' -- required
AND allow_watch_bookmarks = '{{ allow_watch_bookmarks }}'
AND continue = '{{ continue }}'
AND field_selector = '{{ field_selector }}'
AND label_selector = '{{ label_selector }}'
AND limit = '{{ limit }}'
AND pretty = '{{ pretty }}'
AND resource_version = '{{ resource_version }}'
AND resource_version_match = '{{ resource_version_match }}'
AND send_initial_events = '{{ send_initial_events }}'
AND shard_selector = '{{ shard_selector }}'
AND timeout_seconds = '{{ timeout_seconds }}'
AND watch = '{{ watch }}'
;
```
</TabItem>
</Tabs>
