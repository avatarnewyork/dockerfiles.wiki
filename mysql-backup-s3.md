## Errors
If backups are failing, override the default backup settings like so:

```yaml
   backup:
     environment:
       S3_PREFIX: rlpuniform-stage
       MYSQLDUMP_OPTIONS: "--add-drop-table"
```