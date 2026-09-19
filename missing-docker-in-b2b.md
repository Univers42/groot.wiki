```
sudo rm -f /etc/apt/sources.list.d/docker.list

sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<'EOF'
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: trixie
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

cat /etc/apt/sources.list.d/docker.sources

sudo apt-get update

sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin

```

## Pull vault42 values
```
FT_S3_KEY=$(42ctl env secret get --org univers42 --project groot --env prod infra/S3_KEY)

FT_S3_SECRET=$(42ctl env secret get --org univers42 --project groot --env prod infra/S3_SECRET)

export FT_S3_KEY FT_S3_SECRET

printf 'key=%s secret=%s (both must be non-zero)\n' "${#FT_S3_KEY}" "${#FT_S3_SECRET}"

42ctl env pull --org univers42 --project groot --env prod --apply
```