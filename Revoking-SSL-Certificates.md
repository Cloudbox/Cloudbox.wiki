In case you wanted to revoke the SSL certificates/keys for some reason (e.g. using a domain that has been already used for one Cloudbox server on another server), here are the commands to do so. Run these as user (not sudo).

Note: This is not required if you are simply [[Migrating Cloudbox]] to another server via Backup/Restore.  



1. Revoking keys for the domain:

   Run the following script:

   ```bash
   /opt/scripts/nginx/revoke_certs.sh
   ```

   If asked, chose `y` to delete the certificates.

   ```
   -------------------------------------------------------------------------------
   Would you like to delete the cert(s) you just revoked?
   -------------------------------------------------------------------------------
   (Y)es (recommended)/(N)o: 
   ```
