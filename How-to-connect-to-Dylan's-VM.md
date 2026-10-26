In the commands below, <login> is their account name in baas (for example daniel17dev). I assume their key is ~/.ssh/id_ed25519; if theirs is named differently, use that path everywhere.
  
  1. Linux / macOS (on their laptop)
  
  # 1. Check this is the key they sent you (the fingerprint must match)
  ssh-keygen -lf ~/.ssh/id_ed25519.pub
  
  # 2. Make sure an agent is running, then load the key into it
  ssh-add -l || eval "$(ssh-agent -s)"
  ssh-add ~/.ssh/id_ed25519          # asks the passphrase once, if the key has one
  ssh-add -l                         # must list the key
  
  # 3. Connect with the agent forwarded (-A)
  ssh -A -p 4242 <login>@100.97.49.118
  
  Running the kit once (sh <login>-connect.sh) does steps 2 and 3 for them. It also writes ForwardAgent yes into ~/.ssh/config. After that, a plain ssh baas forwards the agent and VS Code Remote-SSH does too.
  
  2. Windows (PowerShell on their laptop)
  
  # 1. Once, in an ADMINISTRATOR PowerShell: Windows ships its agent switched off
  Get-Service ssh-agent | Set-Service -StartupType Automatic
  Start-Service ssh-agent
  
  # 2. In a normal PowerShell: load the key
  ssh-add $HOME\.ssh\id_ed25519      
  ssh-add -l                         # must list the key
  
  # 3. Connect with the agent forwarded
  ssh -A -p 4242 <login>@100.97.49.118
  
  The kit (powershell -ExecutionPolicy Bypass -File <login>-connect.ps1) does step 2 and the config. It can't do step 1, because only an administrator can.
  
  3. Inside baas, once connected: check, then push
  
  ssh-add -l               # must show THEIR key; "no agent" means the -A did not happen
  ssh -T git@github.com    # must answer: Hi <their-github-name>! You've successfully authenticated
  
  # Once per account: who the commits are from
  git config --global user.name  "Their Name"
  git config --global user.email "their-github-email@example.com"
  
  # In their repository: the remote must be SSH, not https
  git remote -v
  git remote set-url origin git@github.com:OWNER/REPO.git   # only if it shows https://
  git push
  
  If it fails
  
  ┌──────────────────────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
  │                              What they see                               │                              Cause                               │                                                   Fix                                                    │
  ├──────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Could not open a connection to your authentication agent (on the laptop) │ No agent running                                                 │ Linux/macOS: eval "$(ssh-agent -s)". Windows: step 1 of section 2.                                       │
  ├──────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ssh-add -l in baas: Could not open a connection…                         │ Connected without -A                                             │ Reconnect with ssh -A …                                                                                  │
  ├──────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ It worked yesterday, fails today inside tmux                             │ An old tmux session remembers a dead agent                       │ Open a new shell outside tmux, or in tmux run export SSH_AUTH_SOCK=$(ls -t /tmp/ssh-*/agent.* | head -1) │
  ├──────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Username for 'https://github.com'                                        │ The remote is https                                              │ git remote set-url origin git@github.com:OWNER/REPO.git                                                  │
  ├──────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Permission denied (publickey) from GitHub with the agent showing the key │ That key isn't on their GitHub account                           │ Add the same .pub on GitHub → Settings → SSH keys                                                        │
  ├──────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ …organization has enabled or enforced SAML SSO                           │ The repo belongs to an organisation that requires single sign-on │ On GitHub → SSH keys → "Configure SSO" → Authorize next to the key                                       │
  ├──────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ VS Code: push fails, the terminal works                                  │ Agent forwarding is off in VS Code                               │ Turn on VS Code's remote.SSH.enableAgentForwarding setting and reconnect                                 │
  └──────────────────────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────────────────────────────────────────────────┘
  
  What I tested and what I didn't
  
  - Tested on baas:
    - A forwarded agent shows up inside the VM with the same key fingerprint as on the laptop.
    - GitHub is trusted for every account, so there's no "do you trust github.com" prompt.
    - Port 22 to GitHub is open from inside baas.
  - Not tested: their laptops, and whether each GitHub account really holds that key. The first ssh -T git@github.com in section 3 settles both: if it answers "Hi <name>", git push will work.
