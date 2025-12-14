# This wiki is depreciated!

> [!IMPORTANT]
> This ld-decode wiki page has moved; please use the following link to access the new page:
> 
> [Follow this link to access new version of this page](https://happycube.github.io/ld-decode-docs/Tools/ld-lds-converter.html)

The entire wiki has been moved to a GitHub pages site:
[ld-decode documentation](https://happycube.github.io/ld-decode-docs/)

The reason for this change is to both modernize the documentation and make it possible for anyone to update, change and correct the documentation through the standard GitHub PR mechanisms.  If you are interested in contributing to the documentation please see the instructions available from the [ld-decode documentation GitHub](https://github.com/happycube/ld-decode-docs)

The original wiki page below will be available until 2025-12-20. Do not update this wiki.

## ld-lds-converter
This application can accept 10-bit packed format .lds files and convert them to 16-bit signed files or vice-versa (useful for expanding .lds files and piping the output to a compression utility such as FLAC).

Syntax:

ld-lds-converter \<options>
  
```
Options:
  -h, --help           Displays this help.
  -v, --version        Displays version information.
  -d, --debug          Show debug
  -i, --input <file>   Specify input laserdisc sample file (default is stdin)
  -o, --output <file>  Specify output laserdisc sample file (default is stdout)
  -u, --unpack         Unpack 10-bit data into 16-bit (default)
  -r, --riff           Unpack 10-bit data into 16-bit with RIFF WAV headers (use with -u)
  -p, --pack           Pack 16-bit data into 10-bit
```
