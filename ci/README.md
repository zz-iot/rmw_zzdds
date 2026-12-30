# CI

`build_and_test.py` builds rmw_zzdds against a chosen zzdds and runs its test
suite. It is the single entry point for:

- `.github/workflows/ci.yml` in this repo — the PR / scheduled build matrix;
- zzdds's own CI, which calls this repo's `ci.yml` as a reusable workflow with
  the zzdds commit under test (so a zzdds change that breaks rmw_zzdds is
  caught in the zzdds PR);
- a local run, for parity with CI or to debug a failure.

## What it does

1. Build + install zzdds's C and C++ bindings (`zig build -Dc-binding=true
   -Dcpp-binding=true install`) into `zig-out`.
2. Assemble a colcon workspace with rmw_zzdds and, by default, the pinned
   revisions from [`rolling.repos`](rolling.repos) (`--rolling-repos overlay`).
3. `rosdep install` the remaining system/ROS dependencies.
4. Build in up to three `colcon` passes against the same workspace:
   - pass 1: the zzdds type support packages;
   - pass 2: `rmw_dds_common` (rebuilt so it picks up the zzdds type support)
     and `rmw_zzdds_cpp` / `rmw_zzdds_test`;
   - pass 3 (unless `--no-upstream-tests`): `test_rmw_implementation`.
   The splits are required: rmw_zzdds includes
   `rmw_dds_common/...__rosidl_typesupport_zzdds_cpp.hpp`, which only exists if
   `rmw_dds_common` is built with the zzdds type support already discoverable;
   and `test_rmw_implementation` enumerates RMW implementations from the ament
   index at configure time, so `rmw_zzdds_cpp` must already be installed. There
   is no dependency edge to force either ordering in one pass.
5. `colcon test` the wired gtest suites and print the results.
6. Unless `--no-upstream-tests`: `colcon test test_rmw_implementation` with
   `RMW_IMPLEMENTATION=rmw_zzdds_cpp`, filtered (ctest `-R _rmw_zzdds_cpp`) to
   the rmw_zzdds_cpp-parameterised conformance tests, run serially. A filter
   that matches nothing (rmw_zzdds_cpp not registered during pass 3) is a hard
   failure, not a silent pass.

`--rolling-repos skip` builds and tests only the zzdds type support packages
against the ambient ROS install — a fast "did a zzdds header break rosidl
codegen" smoke, not a build of the RMW itself (and no upstream conformance).

## Run it locally

Needs [podman](https://podman.io/) (or docker) and a local Zig matching zzdds’s minimum_zig_version. Nothing
else — the `ros:rolling` image supplies colcon, rosdep, vcstool and ROS.

```sh
podman pull docker.io/library/ros:rolling

podman run --rm \
  -v "$PWD":/src/rmw_zzdds:ro \
  -v /path/to/zzdds:/src/zzdds:ro \
  -v /path/to/zig-0.17.1:/opt/zig:ro \
  -v /tmp/rmw-ci-ws:/ws \
  docker.io/library/ros:rolling \
  bash -lc 'PATH=/opt/zig:$PATH python3 /src/rmw_zzdds/ci/build_and_test.py \
      --rmw-zzdds-src /src/rmw_zzdds --zzdds-src /src/zzdds \
      --workspace /ws --jobs "$(nproc)" --test'
```

`--zzdds-src` / `--rmw-zzdds-src` take a local checkout; drop them and pass
`--zzdds-ref` / `--rmw-zzdds-ref` to clone a specific commit from github.com
instead. `--print-matrix {pr,schedule,zzdds-pr}` emits the workflow's build
matrix as JSON and exits. Include the workflow release pin to inspect
both gating legs from the repository root.

```sh
python3 ci/build_and_test.py --print-matrix pr --zzdds-release v0.3.14-zig.0.17.1
```

Add `--no-upstream-tests` to skip the
`test_rmw_implementation` layer for a faster local iteration.

## The pinned ROS inputs

The gating legs pin three ROS inputs, which move together:

- the `ros:rolling` image, by digest (`ROS_ROLLING_DIGEST` in
  `build_and_test.py`, repeated in `.github/workflows/ci.yml`);
- the `ros/rosdistro` commit that `rosdep` reads (`ROSDISTRO_COMMIT`);
- the overlay in [`rolling.repos`](rolling.repos): the upstream release tag of
  each repository's version in `rolling/distribution.yaml` at that commit.

The scheduled run adds a non-gating leg on the moving `ros:rolling` tag and live
rosdistro, as an upstream-drift early warning. It keeps the `rolling.repos`
overlay.

To bump: update all three, run `build_and_test.py` in the new image, and only
commit once it passes.

The apt repository isn't pinned, so `rosdep install` gets whatever
`packages.ros.org` currently has. A key at the pinned commit can still fail if
its package has since been removed from apt; bumping the pins is the fix.

## Follow-on work

- **Restrict the pass-3 build to rmw_zzdds_cpp.** `test_rmw_implementation`'s
  CMake compiles its test sources once per RMW implementation found in the
  image (fastrtps, cyclonedds, …); the ctest `-R` filter drops the others from
  the *run*, but they are still *built*. If pass 3 build time becomes a
  problem, restrict it (e.g. `RMW_IMPLEMENTATIONS=rmw_zzdds_cpp`, version
  permitting) rather than widening the filter.
- **Promote/quarantine per suite.** The upstream layer is currently all-or-
  nothing and gating on every leg. If a specific suite proves flaky under
  zzdds's discovery timing, split the `-R` filter so the stable suites keep
  gating while the flaky one runs non-gating.
- **Previous rmw_zzdds release.** The workflow already tests zzdds main
  and the pinned zzdds release. Testing a previous release of rmw_zzdds
  itself would require a separate checkout selection.

For local co-development before a zidl release, pass `--zidl-src /path/to/zidl`
alongside `--zzdds-src`. The runner copies it into the scratch workspace as a
sibling of zzdds so a `../zidl` package dependency resolves. CI selects Zig from
the checked-out zzdds manifest; the older-release matrix lane keeps its matching
compiler until that release pin is advanced.

## Mixed-vendor smoke test

From a sourced ROS workspace with `rclpy`, all three DDS RMWs, and zzdds
typesupport for `std_msgs`, run:

```sh
ROS_DOMAIN_ID=119 python3 ci/mixed_rmw_smoke.py --output /tmp/rmw-mixed-smoke
```

The test pairs zzdds with Fast DDS and Cyclone DDS in both directions. A
reliable 1 KiB publisher starts first, then two successive subscriber processes
verify matching and increasing sample sequences across a late join and restart.

The pinned zzdds release leg also runs `--ros-integration smoke`. It requires
all eight upstream same-RMW action and service targets and the mixed-vendor
delivery test. The weekly moving Rolling leg runs `--ros-integration full`,
which adds the complete zzdds subsets of `test_communication`, `test_rclcpp`,
and `test_quality_of_service`. This leg is non-gating. Its per-target JUnit
results and mixed-vendor logs are uploaded even when a suite fails. Current
known failures include mixed Fast DDS wide strings and unsupported QoS cases.
The reusable zzdds regression gate keeps the RMW conformance suite.

The additional source pins live in `ci/rolling-integration.repos`.
