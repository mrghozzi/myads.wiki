## Upgrading from legacy v3.2.x or v4.x.x

Since v4.0 is a complete rewrite to Laravel, the upgrade process preserves your data while moving it to the new architecture.

1. **BACKUP!** Backup your old files and the SQL database entirely.
2. Upload the v4.0 files, overwriting the old system files. **Keep your `upload/` directory intact to preserve user avatars and attachments!**
3. Navigate to `http://yourdomain.com/install/update`.
4. Provide the **existing database credentials**.
5. The system will detect the old tables (`users`, `options`, etc.), inject the missing structural tables (`setting`, `menu`, etc.), and run the compatibility migrations.
6. Old MD5 user passwords will be supported automatically through Laravel's authentication system (upgraded to Bcrypt upon their next login).