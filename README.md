# rmw_zzdds

`rmw_zzdds` is an experimental ROS 2 middleware implementation backed by
[zzdds](https://github.com/zz-iot/zzdds).

The current implementation supports static C and C++ message layouts,
publish/subscribe, services, graph discovery, content filters and selected
status events. Compatibility loans still serialize data. General ROS 2
compatibility remains under test.

See [docs/feature-status.md](docs/feature-status.md) for the implemented feature
set and [docs/architecture.md](docs/architecture.md) for the design boundaries.

## Development baseline

The current baseline is ROS 2 Rolling at the revisions recorded in
`ci/rolling.repos`, zzdds release `v0.3.14-zig.0.17.1`, and the zidl release it
pins, `v0.3.44-zig.0.17.1`. zzdds is built with its C and C++ bindings enabled.
The former `zzdds-examples` repository has been folded into zzdds and is no
longer a separate dependency.

## Build

For a reproducible build follow the [CI runner instructions](ci/README.md).
For a manual colcon build, install zzdds to a prefix and add it to
`CMAKE_PREFIX_PATH`. Build the two zzdds type support packages first.
With those installed, rebuild `rmw_dds_common` and build `rmw_zzdds_cpp`
and `rmw_zzdds_test`. Configure `test_rmw_implementation` last so it can
discover the installed middleware. The build uses
the upstream `ZZDDSConfig.cmake`; source-tree paths and private zzdds headers are
not supported integration mechanisms.

## Selecting the middleware

In a shell with the ROS underlay and the resulting overlay sourced, set

```sh
export RMW_IMPLEMENTATION=rmw_zzdds_cpp
```

Use the same identifier with either message layout. The interface packages
used by your application need generated zzdds type support. For a delivery
check with Fast DDS and Cyclone DDS see the
[mixed-vendor example](ci/README.md#mixed-vendor-smoke-test).

## License

Apache License 2.0.
