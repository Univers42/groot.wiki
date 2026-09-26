# 1. Clone recursively born2root

# 2. Clone groot recursively
1. Add VM ssh public key to github account ```cat ~/.ssh/id....pub``` and ```usermod -aG sudo tu_usuario```
2. Clone groot recursively (under groot name) using ssh to avoid being prompet to add github token
3. Install only `nvim-extras`, `claude-code`, and `docker`

# 3. Once inside groot
1. `sudo make certs-trust`

# 4. Go back to `born2root`
1. `make groot_map || make groot`
2. As this is failing in 42, `make backend-up && make ensure-local-env && sudo make all`