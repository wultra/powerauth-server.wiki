---
layout: page
title: Migration from 0.18.0 to 0.19.0
---

This guide contains instructions for migration from PowerAuth Server version 0.18.0 to version 0.19.0.

## Database changes

Following DB changes occurred between version 0.18.0 and 0.19.0:
* Table `pa_activation` - added column `blocked_reason`

Migration scripts are available for Oracle and MySQL.

DB migration script for Oracle:
```sql
--
--  Added Column SERVER_PRIVATE_KEY_ENCRYPTION in Table PA_ACTIVATION
--

ALTER TABLE ADD SERVER_PRIVATE_KEY_ENCRYPTION NUMBER(10,0) DEFAULT 0;
```

DB migration script for MySQL:
```sql
--
--  Added column server_private_key_encryption in table pa_activation
--

ALTER TABLE `pa_activation` ADD COLUMN `server_private_key_encryption` INT(11) DEFAULT 0;
```

## Configuration changes

### Master DB encryption key

We implemented application level encryption for server private keys. 

Encryption of private keys can be enabled by setting the following property in application.properties:

```
powerauth.server.db.master.encryption.key=MTIzNDU2Nzg5MDEyMzQ1Ng==
```

When the property value is empty (default), encryption is not performed.

For additional details, see: [Encrypting Records in Database](https://github.com/lime-company/powerauth-server/wiki/Encrypting-Records-in-Database).

### Number of iterations for PBKDF2 derivation function

Encryption of private keys (see above) uses PBKDF2 function for derivation of the secret key used for encryption. The number of iterations used in the PBKDF2 function can be configured for PowerAuth server. Given that CPU power keeps increasing over time, this number will most likely be increased in future releases of PowerAuth server.

```
powerauth.server.crypto.pbkdf2.iterations=500000
```



