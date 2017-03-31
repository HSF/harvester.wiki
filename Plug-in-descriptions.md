## Plug-in descriptions

### Proxy Cache CredManager
This credential manager periodically retrieves VOMS proxies from the panda server which caches proxies using the proxy cache mechanism. The following procedures are required on the panda side to use the mechanism for a DN.
Normally users just need to submit [JIRA](https://its.cern.ch/jira/projects/ATLASPANDA) tickets.

1. Upload the proxy to myproxy.
```sh
$ myproxy-init -s myproxy.cern.ch -x -Z '/DC=ch/DC=cern/OU=Organic Units/OU=Users/CN=pandasv1/CN=531497/CN=Robot: ATLAS Panda Server1' -d -k panda -c 4383 -t 0
```
2. Run the following command to get the DN and an extracted name from the proxy 
```sh
$ python lib/python*/site-packages/pandaharvester/harvestertest/cleanDN.py [proxy_file]
```
3. Submit a [JIRA](https://its.cern.ch/jira/projects/ATLASPANDA) ticket to register the DN and extracted name.

Then
1. The DN is registered in the ATLAS_PANDAMETA.users table. The "p" bit needs to be set in the gridpref field.
1. The extracted name is added to ATLAS_PANDAMETA.cloudconfig.pilotowners if access with plain (no-VOMS) proxy is required for all sites or ATLAS_PANDAMETA.schedconfig.DN for some sites if plain proxy access is required for only those sites. 
