## Errors
1. If backups are failing, override the default backup settings like so:

```yaml
   backup:
     environment:
       S3_PREFIX: rlpuniform-stage
       MYSQLDUMP_OPTIONS: "--add-drop-table"
```

2. If the report fails, check the lambda funtion watchdog logs to ensure it's not timing out.  If so, increase time limit.