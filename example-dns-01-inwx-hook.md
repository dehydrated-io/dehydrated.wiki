This hook utilizes the xml-rpc api of http://inwx.com for handling dns-01 type challenges.
Its only dependencies are bash, libxml2 and curl.

The hook expects to find inwx credentials in `$BASEDIR/inwx-acme.auth`

https://gist.github.com/jreinert/49aca3b5f3bf2c5d73d8