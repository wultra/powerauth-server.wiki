---
layout: page
title: Migration from 0.18.0 to 0.19.0
---

This guide contains instructions for migration from PowerAuth Server version 0.18.0 to version 0.19.0.

## Database changes

Following DB changes occurred between version 0.18.0 and 0.19.0:

* Table `pa_activation` - added column `server_private_key_encryption` that indicates what application level encryption type is used to protect server private key.

Migration scripts are available for Oracle and MySQL.

DB migration script for Oracle:
```sql
--
--  Added Column SERVER_PRIVATE_KEY_ENCRYPTION in Table PA_ACTIVATION
--

ALTER TABLE PA_ACTIVATION ADD SERVER_PRIVATE_KEY_ENCRYPTION NUMBER(10,0) DEFAULT 0;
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


