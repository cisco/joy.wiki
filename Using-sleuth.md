Many examples are within the source code [examples.sh](https://github.com/cisco/joy/blob/master/examples.sh).

Sleuth is a tool designed to allow users to make SQL-like queries on JSON data. The whole solution is broken into 2 parts. First, `sleuth_pkg` is a Python package that can be installed using pip. This package provides the underlying system for performing operations on and manipulating JSON data. The second piece is a Python script named `sleuth` which resides at the top-level of the repository. This is the main entry point for users to interact with Sleuth by issuing command options.

## Command options

#### --select [keys]

Only show objects that contain these JSON keys, along with their values. The values of each key will be shown in their entirety, i.e. if a value is an object, the whole object, and any sub-objects will be displayed.

Example:
```
[joy]$ ./sleuth example.json.gz --select "sa, da, pr"
```
This will only show objects that contain the IP source address, destination address and protocol number.

## Two-pass queries
Use two joyq passes over the data files, in which the first pass uses --tls_sec to enrich the JSON records with the info about the security of the TLS sessions, and the second session uses the --where argument to select a particular classification, such as “legacy”, like this: 

    $ ./joyq ./test/pcaps/*.pcap --tls_sec > tmp.json 
    $ ./joyq tmp.json --select tls_sec --where "tls_sec{seclevel{classification}}=legacy" 
    {"tls_sec": {"seclevel": {"concerns": ["CA not trusted: Internet Widgits Pty Ltd", "hash - SHA"], "classification": "legacy"}}} 
    {"tls_sec": {"seclevel": {"concerns": ["CA not trusted: Internet Widgits Pty Ltd", "hash - SHA"], "classification": "legacy"}}}`

The reason that this doesn’t work in a single pass is that the --tls_sec enrichment is performed after the --where filtering within joyq.