# arcscfg CLI

```
usage: arcscfg [-h] [-v {debug,info,warning,error,critical,silent}]
               [-lfp LOG_FILE_PATH] [-lms LOG_MAX_SIZE]
               [-lbc LOG_BACKUP_COUNT] [-bd BACKUP_DIR] [-bkc BACKUP_COUNT]
               [-y] [-d] [-n]
               {install,config,setup,build,update} ...

CSUN ARCS Configurator

options:
  -h, --help            show this help message and exit
  -v {debug,info,warning,error,critical,silent}, --verbosity {debug,info,warning,error,critical,silent}
                        Set the logging verbosity level. (default: info)
  -lfp LOG_FILE_PATH, --log-file-path LOG_FILE_PATH
                        Path to log file/directory. If None, system default
                        location is selected. (default: None)
  -lms LOG_MAX_SIZE, --log-max-size LOG_MAX_SIZE
                        Maximum log file size (in bytes) before rotation.
                        (default: 5242880)
  -lbc LOG_BACKUP_COUNT, --log-backup-count LOG_BACKUP_COUNT
                        Number of backup log files to keep. (default: 5)
  -bd BACKUP_DIR, --backup-dir BACKUP_DIR
                        Directory name where backups will be stored relative
                        to each file's location. (default: .arcscfg_backups)
  -bkc BACKUP_COUNT, --backup-count BACKUP_COUNT
                        Number of backup copies to retain per file. (default:
                        50)
  -y, --yes, --assume-yes
                        Assume yes for all yes/no prompts and use default
                        options otherwise. (default: False)
  -d, --default, --assume-default
                        Assume default option for all prompts (overrides
                        --assume-yes). (default: False)
  -n, --no, --assume-no
                        Assume no for all yes/no prompts and use default
                        options otherwise (overrides both --assume-yes and
                        --assume-default). (default: False)

Commands:
  Available commands

  {install,config,setup,build,update}
                        Additional help
    install             Install ROS2, dependencies, etc.
    config              Configure dotfiles, git hooks, etc.
    setup               Set up ROS 2 workspaces using workspace configuration
                        files.
    build               Build ROS 2 workspaces.
    update              Update ROS 2 workspace repositories.
```