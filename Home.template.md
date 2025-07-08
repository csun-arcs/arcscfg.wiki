# {{ repo_name }} Package Documentation

The `{{ repo_name }}` package provides the `arcscfg` command-line tool that is used to install dependencies, set up workspaces, build workspaces, and more.

## Command-Line Interface (CLI) Commands

Below is a list of available command-line interface (CLI) commands in this package:

{% for file in cli_command_docs %}
- `{{ file.title }}`: [{{ file.name[:-3] }}]({{ file.name[:-3] }})
{% else %}
_No CLI command docs found._
{% endfor %}