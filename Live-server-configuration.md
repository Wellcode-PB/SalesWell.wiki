1. Saleswell needs to run on the same server as supersecret_.
2. It needs to run under a separate OS user named saleswell.
3. It will use the same database as supersecret_ (usually root).
4. It needs to have only **READ** permissions on schema `public` and **WRITE** permissions on schema `ycbm_sync`