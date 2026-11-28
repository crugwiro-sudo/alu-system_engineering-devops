# ssh

Scripts and configuration for working with SSH keys and servers.

- 0-use_a_private_key: connects to the server as ubuntu using the key ~/.ssh/school
- 1-create_ssh_key_pair: creates a 4096-bit RSA key pair named school with the passphrase betty
- 2-ssh_config: SSH client configuration that uses ~/.ssh/school and refuses password authentication
- Task 3 (Let me in!) is done on the server: the given public key was added to ~/.ssh/authorized_keys of the ubuntu user
