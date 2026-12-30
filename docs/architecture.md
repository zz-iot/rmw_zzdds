# Architecture

## Boundaries

`rmw_zzdds_cpp` implements the C RMW ABI in C++ and calls the installed zzdds C
ABI.  C++ is used for deterministic ownership and synchronization, not for the
zzdds typed C++ wrapper layer.

```text
rclcpp / rclpy → rcl
    |
ROS 2 rmw C ABI
    |
rmw_zzdds_cpp
    |-- generated, statically typed ROS <-> CDR callbacks
    |-- C++ RAII owners for DDS and RMW resources
    `-- installed zzdds C ABI
            `-- zzdds core
```

No RMW code may reach through the public binding into zzdds implementation
objects.  A missing operation is an upstream zzdds API requirement.

Remote endpoint discovery is consumed through the standard DDS built-in
subscriber. `DCPSPublication` and `DCPSSubscription` samples populate the RMW
graph cache, and their not-alive instance changes remove departed endpoints.
The RMW does not inspect or enumerate zzdds's internal SEDP registries.

## Ownership

The context owns the factory, participant, DDS publisher/subscriber containers,
graph state, and its allocator.  Endpoint objects own their DDS entities and
copies of all strings exposed through RMW handles.  Destruction proceeds from
children to parents and every partially constructed object is safe to destroy.

Publishers and subscriptions in a context share a DDS Topic by name.
The last user releases it. Each subscription owns its own
ContentFilteredTopic, even with an empty expression. Changing the filter
in place keeps the reader, matches and pending samples.

Compatibility loans belong to the endpoint that issued them. The adapter
serializes the publisher’s ROS message and deserializes a borrowed DDS
payload into a subscription loan. The loan API does not expose transport
storage to the ROS caller.

All public handles carry `rmw_zzdds_cpp`'s identifier and are rejected by other
implementations.  DDS identities come from DDS; addresses and process-local
counters are not network identities.

## Type support

The [message resolver](../rmw_zzdds_cpp/src/type_support.cpp) accepts
`rosidl_typesupport_zzdds_cpp` and `rosidl_typesupport_zzdds_c` directly.
For a dispatch handle it asks for the C layout first for `rosidl_typesupport_c`
and the C++ layout first otherwise. It can try the other identifier and
checks the resolved identifier before interpreting callback data.

The [generated callbacks](../rosidl_typesupport_zzdds_cpp/include/rosidl_typesupport_zzdds_cpp/message_type_support.hpp)
describe the DDS type name, XCDR1 serialization and size, key hashing,
loan lifecycle, field access and serialized sample validation. The
[`rmw_serialize` adapter](../rmw_zzdds_cpp/src/rmw_serialization.cpp)
computes the required size including encapsulation, grows the caller’s
buffer only if needed and writes with a fixed-capacity writer.

### Checked admission

[Endpoint creation](../rmw_zzdds_cpp/src/rmw_data_plane.cpp) registers
checked type support with the participant. The context can reuse a
registration for a given DDS type name across C and C++ layouts when
the ROS type hash, key flag and service flag agree. A conflicting
registration fails. The ROS hash comes from the type support handle or
the service override. It is distinct from a DDS instance key hash.

For services the adapter strips the service header before validating
the encapsulated body. It rejects keyed service types. Ordinary topics
can supply a serialized field accessor for content filters.

## Unsupported features

Dynamic message take and DDS Security remain unsupported. See the
[feature table](feature-status.md) and [unsupported RMW entry points](../rmw_zzdds_cpp/src/unsupported.cpp)
for the limits of the static implementation.
