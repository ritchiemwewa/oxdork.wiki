# Options & Arguments

| Option         | Argument | Usage |
| ------------- |:----------------------:|:---------:|
| <code>-n/--count</code>    | *number* |  number of dork results to return (default is 10) |
| <code>-c/--colours</code>      |    |  enable colours  |
| <code>-w/--output</code>      |   *filename* |  write output to a specified file  |
| <code>-V/--version</code>      |    |  show program's version number and exit |

Or run the following to see the help menu
```
oxdork --help
```

Output should look like the following
```
usage: oxdork.exe [-h] [-n COUNT] [-c] [-w OUTPUT] [-V] query

Google dorking tool — by Richard Mwewa | https://about.me/rly0nheart

positional arguments:
  query                 dork query.

options:
  -h, --help            show this help message and exit
  -n COUNT, --count COUNT
                        number of results to show (default 10).
  -c, --colors, --colours
                        enable colo[u]rs
  -w OUTPUT, --output OUTPUT
                        write output to specified file.
  -V, --version         show program's version and exit.

oxDork uses Google dorking techniques and Google dorks to find security holes and misconfigurations in web servers.```