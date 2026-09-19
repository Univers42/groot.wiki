## Pull vault42 values
```
FT_S3_KEY=$(42ctl env secret get --org univers42 --project groot --env prod infra/S3_KEY)

FT_S3_SECRET=$(42ctl env secret get --org univers42 --project groot --env prod infra/S3_SECRET)

export FT_S3_KEY FT_S3_SECRET

printf 'key=%s secret=%s (both must be non-zero)\n' "${#FT_S3_KEY}" "${#FT_S3_SECRET}"

42ctl env pull --org univers42 --project groot --env prod --apply
```

## Login
```
42ctl auth login --password --email email@example.com
```

## Tenant authentication
```
42ctl auth login --tenant <name>
```