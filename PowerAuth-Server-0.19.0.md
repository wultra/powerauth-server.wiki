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
