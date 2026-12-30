# Feature status

This table is normative for the current development branch.

| Feature | Status |
|---|---|
| Initialization and shutdown | Foundation implemented; upstream lifecycle tests pass |
| Node lifecycle | Foundation implemented; upstream lifecycle tests pass |
| Guard conditions | Foundation implemented, including one-shot wait-set integration |
| Static C++ message type support | Foundation implemented: generated XCDR1 callbacks, RMW serialization adapter, and endpoint integration |
| Publishers and subscriptions | Foundation implemented: typed and serialized single-sample publish/take and subscription readiness pass; broader conformance remains Stage 1 |
| Message metadata and publisher GIDs | Foundation implemented: timestamps, typed/serialized take-with-info, GID comparison, and batched take |
| Wait sets | Foundation implemented for subscriptions, services, clients, guard conditions, and supported events |
| Remote graph | Foundation implemented through DDS publication/subscription built-in topics; broader multi-process coverage remains |
| Services and clients | Foundation implemented: request/response transport, readiness, identity, lifecycle, and upstream suites pass |
| Static C message type support | Foundation implemented: generated XCDR1 callbacks and endpoint integration; broader conformance remains Stage 2 |
| Checked sample admission | Generated validation and key extraction for incoming CDR. Service payloads use a separate header adapter. |
| Topic sharing | Publishers and subscriptions share a base Topic within a context. Each subscription has its own filter. |
| Content filters | Create, update and clear expressions in place. Generated accessors expose supported top-level scalar and string fields. |
| Status events | Publication/subscription matches, liveliness lost/changed, offered/requested deadline misses, incompatible QoS and message loss. See [event handling](../rmw_zzdds_cpp/src/rmw_event.cpp). |
| Dynamic type discovery/messages | Unsupported |
| Loaned messages | Compatibility implementation: middleware-owned initialized ROS messages are serialized/deserialized through zzdds; not transport zero-copy |
| DDS Security | Unsupported |

“In development” is not a compatibility claim.  A feature becomes supported
only after its conformance, failure-path, and resource-lifetime tests pass.

Symbol coverage for the pinned Rolling proxy includes
[unsupported operations](../rmw_zzdds_cpp/src/unsupported.cpp). Examples
include publisher liveliness assertion, network flow endpoint queries,
allocation initialization and the new-message, request and response callbacks.
These callbacks are distinct from status event callbacks. The generated
size callback used internally by `rmw_serialize` does not implement the
public `rmw_get_serialized_message_size` operation.

The static C++ and C-layout generators currently cover ROS primitives (except
`long double`), strings and wide strings, fixed arrays, bounded and unbounded
sequences, nested messages, and DDS keys. The standard `builtin_interfaces`,
`unique_identifier_msgs`, `service_msgs`, `action_msgs`, and `test_msgs`
interface sets compile with both backends. This remains deliberately narrower
than a general ROS 2 compatibility claim.

The initial data plane applies reliability, durability, history/depth, and
liveliness-kind QoS. It supports ROS topic prefixing, endpoint match counts,
typed publish/take, and serialized publish/take for keyless messages. Serialized
publishing of keyed messages remains unsupported because that API does not
provide the typed value needed by the current key-hash callback.

Loaned-message APIs use RMW-owned ROS message allocations with strict
per-endpoint ownership tracking. Publishing still serializes into zzdds, and
taking temporarily borrows the serialized zzdds sample before deserializing it
into the RMW-owned ROS message. This provides the ROS ownership/lifetime API but
does not claim allocation-free or zero-copy transport behavior.

System-default endpoint policies are resolved to the effective DDS history,
depth, reliability, durability, and liveliness values returned by the actual
QoS APIs. Publisher/subscription compatibility checking delegates to the shared
DDS compatibility rules in `rmw_dds_common`.
