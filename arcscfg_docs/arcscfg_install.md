# arcscfg install

```
usage: arcscfg install [-h] [-ir] [-id]
                       [-rd {ardent,bouncy,crystal,dashing,eloquent,foxy,galactic,humble,iron,jazzy,rolling}]
                       [-rswl ROS_SOURCE_WORKSPACE_PATH] [-rsr ROS_SOURCE_REF]
                       [-df DEPENDENCY_FILE] [-pim {user,pipx,venv}]

Install ROS 2, dependencies, etc.

options:
  -h, --help            show this help message and exit
  -ir, --install-ros2   Automate the installation of ROS 2. (default: False)
  -id, --install-deps   Install dependencies. (default: False)
  -rd {ardent,bouncy,crystal,dashing,eloquent,foxy,galactic,humble,iron,jazzy,rolling}, --ros-distro {ardent,bouncy,crystal,dashing,eloquent,foxy,galactic,humble,iron,jazzy,rolling}
                        ROS 2 distribution to install (e.g., 'iron', 'jazzy').
                        (default: None)
  -rswl ROS_SOURCE_WORKSPACE_PATH, --ros-source-workspace-path ROS_SOURCE_WORKSPACE_PATH
                        Path a ROS 2 source workspace directory where ROS 2
                        sourcerepositories should be cloned to when building
                        ROS 2 from source. (default: ${HOME}/ros2_jazzy)
  -rsr ROS_SOURCE_REF, --ros-source-ref ROS_SOURCE_REF
                        Branch or tag reference for ROS 2 source repositories.
                        (default: release-jazzy-20240523)
  -df DEPENDENCY_FILE, --dependency-file DEPENDENCY_FILE
                        Dependency config file. Select from available configs
                        or provide dependency config path. (default: None)
  -pim {user,pipx,venv}, --pip-install-method {user,pipx,venv}
                        Method to install pip packages: 'user' installs with '
                        --user', 'pipx' uses pipx, 'venv' uses a virtual
                        environment. (default: pipx)
```