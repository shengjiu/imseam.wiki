1. setup ssh agent to avoid retyping passowrds:
ssh-add ~/.ssh/id_rsa
If the bad passphrase shows, then try to use ssh-keygen

Copy the key to remote host
ssh-copy-id -i ~/.ssh/id_rsa.pub remotehost_address