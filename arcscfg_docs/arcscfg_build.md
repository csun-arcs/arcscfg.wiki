# arcscfg build

```
usage: arcscfg build [-h] [-w WORKSPACE] [-u UNDERLAY] [-bs BUILD_SCRIPT]
                     [-si]

Build ROS 2 workspaces.

options:
  -h, --help            show this help message and exit
  -w WORKSPACE, --workspace WORKSPACE
                        ROS 2 workspace path. (default: None)
  -u UNDERLAY, --underlay UNDERLAY
                        ROS 2 underlay path to use during build. (default:
                        None)
  -bs BUILD_SCRIPT, --build-script BUILD_SCRIPT
                        ROS 2 workspace build script path (will attempt
                        matching to existing scripts). (default: None)
  -si, --symlink-install
                        Use symlinks instead of copying files where possible.
                        (default: False)
```