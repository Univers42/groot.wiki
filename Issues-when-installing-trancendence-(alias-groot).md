### To clone every git repository through *https* instead of *ssh*
```bash
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

### Once **groot** repository is cloned (see its [readme](https://github.com/Univers42/groot/blob/main/README.md))
```bash
cd ft_transcendence && FORCE=1 bash scripts/gen-local-env.sh
```

### To check which ports are being used
```bash
sudo ss -lntup | grep -E ':(80|443|1433|3001|3002|3003|3306|4000|4322|5432|6379|7880|8000|8787|9000|9001|27017)\s'
```

#### If you need to free any port (i.e. 3306 could be used by mariadb)
```bash
sudo systemctl disable --now mariadb && sudo systemctl stop --now mariadb
```