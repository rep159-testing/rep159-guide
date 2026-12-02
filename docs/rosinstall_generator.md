# Note: rosinstall_generator and REP 159

State on 2026-12-02. The REP lists, under Implementation:
"rosinstall_generator - traverse across distro boundaries appropriately".
That work is on the `rep159` branch of
[rep159-testing/rosinstall_generator](https://github.com/rep159-testing/rosinstall_generator/tree/rep159):

- [#1](https://github.com/rep159-testing/rosinstall_generator/pull/1),
  merged (`8890549`): the walks stop at `binary_import` parents.
- [#2](https://github.com/rep159-testing/rosinstall_generator/pull/2),
  merged (`c17bd07`): `--upstream-development` across the boundary.

ros_buildfarm does not use rosinstall_generator: its CI jobs walk the
dependencies with the rosdistro library. So nothing here blocks a release
or a farm job. rosinstall_generator is the tool for people who build from
source outside the farm.

rosinstall_generator is not in [`rep159.repos`](../rep159.repos). To add
it to the workspace of the quick start, before `colcon build`:

```bash
git clone -b rep159 https://github.com/rep159-testing/rosinstall_generator.git src/tools/rosinstall_generator
```

## What it does

With the REP 159 rosdistro installed, rosdistro hands rosinstall_generator
an extended distribution as the child merged with its parents, and marks
each repository with `origin_distro` and `extension_method`. Upstream
rosinstall_generator ignores those marks and reads one flat list. The
`rep159` branch uses them to tell the child's packages from the parents'.

On the index of `examples/lyrical-extension` (`my-extended-distro` extends
Lyrical with `binary_import`), with rep159-testing/rosdistro `rep159`
(`94d81b7`):

| Command | Upstream (master `96b6f03`) | `rep159` (`c17bd07`) |
|---|---|---|
| `geometry_msgs --rosdistro my-extended-distro --deps` | 95 Lyrical repositories, `release/lyrical/...` tags. The walk goes into the parent as if it were my-extended-distro. | geometry_msgs alone, with a warning that its dependencies are not added: my-extended-distro takes it from Lyrical as a binary. `--include-binary-import-parents` gives the 95 repositories. |
| `dispatcher --rosdistro my-extended-distro --deps` | dispatcher is ignored: it has only a source entry, and without `--upstream*` the tool only knows released packages. | Same. |
| `dispatcher --rosdistro my-extended-distro --upstream-development --deps` | dispatcher alone, at `master`. Right for `binary_import`, but by accident: the official Lyrical cache has no source manifests (0 source, 1846 release), so the dependencies on Lyrical (`rclcpp`, ...) drop out as unknown. | dispatcher alone, at `master`, and the log lists the 9 Lyrical packages left out (`rclcpp`, `sensor_msgs`, ...) to install as binaries. `--include-binary-import-parents` gives 51 repositories: dispatcher at `master`, the Lyrical ones at their release (`rclcpp` at `32.0.4`). |
| `rclcpp --rosdistro my-extended-distro --upstream-development --deps` | Fails: "The following unreleased packages/stacks will be ignored: rclcpp". | rclcpp alone, at its release `32.0.4`, with the warning of the first row. |

[KmoM88/rosinstall_generator `feature/rep-2015-tool-integration`](https://github.com/KmoM88/rosinstall_generator/tree/feature/rep-2015-tool-integration)
(4 commits) adds tests of the flat merge and evaluates the release tag
template for `--upstream`. It does not add any boundary logic, and it is
not part of the `rep159` branch.

## REP 159 support, item by item

1. **Stop at a `binary_import` parent.** Done in #1. `--deps` of a child
   package lists the child's repositories only. The parent's packages
   are binaries (`ros-lyrical-*`) that rosdep installs. `ALL`,
   `--repos ALL` and `--deps-up-to` leave them out too, and a parent
   package named on the command line is kept without its dependencies.
   The parent packages the walk reaches are logged at INFO, with the
   distribution that releases them. ros_buildfarm's CI walk applies the
   same rule.
2. **Walk into a `source_rebuild` parent**, the child's own entries
   winning over the parent's. Unchanged from upstream, which already
   walks the merged list. Each parent repository keeps its own release
   repository and tag template.
3. **Go through a binary parent on request**, for a platform or
   architecture where the parent has no binaries, to get the whole stack
   from source. Done in #1: `--include-binary-import-parents`.
4. **Different versions on each side of the boundary.** Done in #2.
   `--upstream-development` gives the child's own repositories their
   development branch and the parents' repositories their release (a
   parent repository without a release keeps its development branch,
   with a warning). It walks the parents through their release
   manifests, so a parent cache without source manifests no longer drops
   them. A `source_rebuild` child that forks a parent's package in a
   repository of its own gets its fork, not the parent's repository.
5. **Output split by distribution** (`my-extended-distro.repos`,
   `lyrical.repos`). Left out: it would be a new output mode on top of
   upstream, not REP 159 support in the existing features.

## Use cases

- **A developer of the child distribution**: a workspace with their
  package and the child packages it needs, on top of `/opt/ros/lyrical`:
  `rosinstall_generator <package> --rosdistro my-extended-distro
  --upstream-development --deps`. The log also lists the Lyrical
  packages to install. `examples/lyrical-extension/tools/check_extension.py
  --repos-file` still writes all the child's own repositories, without
  any selection by dependency.
- **A `source_rebuild` extension**, for example a ROS distribution that
  extends Gazebo Jetty: "gz-sim and its dependencies" as a `.repos` file,
  the same set a ros_buildfarm CI job selects with `package_names` and
  `package_dependencies`. It replaces hand-maintained files such as
  `gz_vendor.repos`. `--deps` gives the released versions;
  `--upstream-development` gives the child's development branches with
  the parent's packages at their release.
- **Building from source where the parent has no binaries**:
  `--include-binary-import-parents` gives the whole stack in one file.
- **CI outside ros_buildfarm** that starts from a repos file (industrial_ci
  upstream workspaces, action-ros-ci): generated from the distribution, it
  follows the releases instead of being edited by hand.
