# Example hook script using **Dynamic DNS update utility** for _dns-01_ challenge

This hook script uses the nsupdate utility from the bind package to solve dns-01 challenges.

## Code

```bash
#!/usr/bin/env bash

#
# Example how to deploy a DNS challenge using nsupdate
#

set -e
set -u
set -o pipefail

NSUPDATE="nsupdate -k /path/to/Kdnsupdatekey.private"
TTL=300

case "$1" in
    "deploy_challenge")
        printf "update add _acme-challenge.%s. %d in TXT \"%s\"\n\n" "${2}" "${TTL}" "${4}" | $NSUPDATE
        ;;
    "clean_challenge")
        printf "update delete _acme-challenge.%s. %d in TXT \"%s\"\n\n" "${2}" "${TTL}" "${4}" | $NSUPDATE
        ;;
    "deploy_cert")
        # do nothing for now
        ;;
    "unchanged_cert")
        # do nothing for now
        ;;
    *)
        echo Unknown hook "${1}"
        exit 1
        ;;
esac

exit 0
```