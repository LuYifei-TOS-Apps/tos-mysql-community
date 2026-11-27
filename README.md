# MySQL Community Server for TOS 7

This package runs Oracle MySQL Community Server 8.4.13 from the Docker Official Image tagged `8.4.13.1`. Its Oracle Linux 9 base requires x86-64-v2 or later on Intel and AMD systems, or Armv8.0-A on 64-bit ARM. [Oracle Linux architecture requirements](https://docs.oracle.com/en/operating-systems/oracle-linux/9/relnotes9.0/ol9-AboutOracleLinux9.html)

1. Install the package for your NAS architecture and start it in App Center. Wait for Docker Manager to report that initialization has finished and the `mysql` service is healthy.
2. Open a Docker Manager terminal in the `mysql` container. Read the initial application password from `/var/lib/mysql/.tos-credentials/app-password`. Connect with the `tosmysql` account to the `appdb` schema.
3. Use a MySQL 8.4-compatible client and enter the password when prompted.

   ```sh
   mysql --host=NAS-IP --port=19278 --user=tosmysql --password appdb
   ```

For database administration, open a terminal in the container and run `mysql --protocol=SOCKET --user=root --password`. The initial SQL root password is in `/var/lib/mysql/.tos-credentials/root-password`. Store both passwords privately. If you rotate a password, update the settings in your clients and use the new password for future logins.

Use the database over a trusted network. Configure clients to verify the server identity when connecting over TLS. The app data directory holds the database, binary logs and initial credential files. Back up required data before upgrading or uninstalling. Follow the MySQL guide when migrating data from a different server or major version.

[Privacy policy](PRIVACY.md) · [Docker Official Image](https://hub.docker.com/_/mysql) · [MySQL 8.4 manual](https://dev.mysql.com/doc/refman/8.4/en/)
