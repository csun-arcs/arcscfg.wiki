# arcscfg setup

```
usage: arcscfg setup [-h] [-wc WORKSPACE_CONFIG] [-w WORKSPACE]
                     [-pdf [PACKAGE_DEPENDENCY_FILES ...]] [-rs]
                     [-mr MAX_RETRIES] [-t {ssh,https}] [-ho HOST]

Set up ROS 2 workspaces using workspace configuration files.

options:
  -h, --help            show this help message and exit
  -wc WORKSPACE_CONFIG, --workspace-config WORKSPACE_CONFIG
                        Workspace config. Select from available configs or
                        provide workspace config path. (default: None)
  -w WORKSPACE, --workspace WORKSPACE
                        ROS 2 workspace path. (default: None)
  -pdf [PACKAGE_DEPENDENCY_FILES ...], --package-dependency-files [PACKAGE_DEPENDENCY_FILES ...]
                        Dependency file names to search for within packages.
                        Defaults to ['dependencies.repos.ssh',
                        'dependencies.rosinstall.ssh'] if '--transport' set to
                        'ssh', or ['dependencies.repos.https',
                        'dependencies.rosinstall.https'] if '--transport' set
                        to 'https', or ['dependencies.repos',
                        'dependencies.rosinstall'] otherwise. (default: None)
  -rs, --recursive-search
                        Enable recursive search for dependency files within
                        all subdirectories of the workspace. (default: False)
  -mr MAX_RETRIES, --max-retries MAX_RETRIES
                        Set the maximum number of times vcs should retry
                        commands on failure. (default: 2)
  -t {ssh,https}, --transport {ssh,https}
                        Git transport/protocol to use. (default: )
  -ho HOST, --host HOST
                        Git host site. (default: github.com)
```