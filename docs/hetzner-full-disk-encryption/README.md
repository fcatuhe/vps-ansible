https://community.hetzner.com/tutorials/install-ubuntu-2004-with-full-disk-encryption

## Step 1 - Create or copy SSH public key

Copy the public key to the rescue system, e.g. using scp:

`scp ~/.ssh/id_ed25519.pub <host>:/tmp/authorized_keys`

## Step 2 - Create or copy installimage config file

Create a file `touch /tmp/setup.conf` with the following content or copy it to the server in the Rescue system.

`mcedit /tmp/setup.conf`

Note: Replace secret with a secure password and adjust drive names and partitioning as needed.

## Step 3 - Create or copy post-install script

Create a file `touch /tmp/post-install.sh` in the rescue system with the following content:

`mcedit /tmp/post-install.sh`

Important note: make the post-install script executable:

`chmod +x /tmp/post-install.sh`

## Step 4 - Start installation

Before starting the installation, check the content of the following files again:
- `cat /tmp/authorized_keys` - your public SSH key (RSA, ECDSA or ED25519)
- `cat /tmp/setup.conf` - installimage config
- `cat /tmp/post-install.sh` - is executable and contains the post-install script

Now you are ready to start the installation with the following command:

`installimage -a -c /tmp/setup.conf -x /tmp/post-install.sh`

Wait until the installation completes and check the `debug.txt` for any errors.

## Step 5 - Boot installed system

After the installation has finished and any errors are resolved, you can run `reboot` to restart the server and boot the newly installed system. You can watch the boot process if you have a KVM attached or via remote console on a Cloud instance.

Make sure port 2222 is open in the firewall. It is only needed when accessing the boot process, not within the application server, if it has its own firewall.

After some time the server should respond to ping. Now login via SSH into dropbear and run `cryptroot-unlock` to unlock the encrypted partition(s).

```bash
$ ssh -p 2222 root@<host>

BusyBox v1.30.1 (Ubuntu 1:1.30.1-7ubuntu3) built-in shell (ash)
Enter 'help' for a list of built-in commands.

# cryptroot-unlock
Please unlock disk luks-80e097ad-c0ab-47ce-9302-02dd316dc45c:
```

If the password is correct, the boot will continue and you will automatically be disconnected from the temporary SSH session.

After a few seconds you can login to your new system.
