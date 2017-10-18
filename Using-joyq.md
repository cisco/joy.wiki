Many examples are within the source code [examples.sh](https://github.com/cisco/joy/blob/master/examples.sh).

## Two-pass queries
Use two joyq passes over the data files, in which the first pass uses --tls_sec to enrich the JSON records with the info about the security of the TLS sessions, and the second session uses the --where argument to select a particular classification, such as “legacy”, like this: 

    $ ./joyq ./test/pcaps/*.pcap --tls_sec > tmp.json 
    $ ./joyq tmp.json --select tls_sec --where "tls_sec{seclevel{classification}}=legacy" 
    {"tls_sec": {"seclevel": {"concerns": ["CA not trusted: Internet Widgits Pty Ltd", "hash - SHA"], "classification": "legacy"}}} 
    {"tls_sec": {"seclevel": {"concerns": ["CA not trusted: Internet Widgits Pty Ltd", "hash - SHA"], "classification": "legacy"}}}`

The reason that this doesn’t work in a single pass is that the --tls_sec enrichment is performed after the --where filtering within joyq.