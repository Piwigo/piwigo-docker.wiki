# 16.3.0c

```diff
db_user_password=
piwigo_port=8080
timezone=<TIMEZONE>
+ PIWIGO_UID=<UID>
+ PIWIGO_GID=<GID>
```

Default to 1000:1000 if left blank, this allow non root users to copy or edit files in the piwigo-data/piwigo/ folder

# 15.7.0

```diff
db_user_password=
piwigo_port=8080
+ timezone=<TIMEZONE>
```

You can use any timezone listed by `timedatectl list-timezones` (eg: `Europe/Paris`)

# 15.6.0

```diff
+ db_user_password=
+ piwigo_port=8080
```