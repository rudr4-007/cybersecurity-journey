# Linux Networking, SSH and Remote Administration

## Interface and route inspection

```bash
ip -br link
ip -br addr
ip route
ip neigh
ss -lntup
hostname -I
resolvectl status
```

Network configuration may be managed by NetworkManager, systemd-networkd, netplan or distribution-specific services. Do not edit generated files without understanding the owning manager. `ip` commands inspect and modify link, address and route state; persistent configuration belongs in the appropriate network manager.

## Name resolution and diagnostics

```bash
dig example.com
getent hosts example.com
resolvectl query example.com
curl -I https://example.com
tracepath example.com
```

Compare DNS output with configured resolvers and authoritative records. A hosts-file override can hide DNS problems and should not become an undocumented permanent workaround.

## SSH concepts

SSH uses host keys to authenticate the server and user authentication (public key, password, certificate or other methods) to authenticate the client. The client should verify the server host key to prevent man-in-the-middle attacks. A known_hosts entry binds a host identity to a key; do not blindly accept unexpected key changes.

Common commands:

```bash
ssh user@host
ssh -i ~/.ssh/lab_ed25519 user@127.0.0.1
ssh-keygen -t ed25519 -a 64
ssh-keygen -lf ~/.ssh/known_hosts
scp file.txt user@host:/tmp/
sftp user@host
```

Use keys protected by passphrases, correct filesystem permissions, agent controls and rotation. Avoid copying private keys to shared machines. Use `ssh-agent` thoughtfully and clear forwarded agents where no longer needed.

## Server hardening concepts

Review `/etc/ssh/sshd_config` and included files for protocol, allowed users/groups, root login, password authentication, public-key authentication, forwarding, idle timeouts and cryptographic algorithm policy. Exact directives depend on OpenSSH version. Validate syntax with `sshd -t` and keep an active management session while testing so a mistake does not lock out administrators.

Network controls should restrict SSH to managed admin networks or a bastion/zero-trust access path. Centralise auth logs and alert on unusual login patterns, invalid users, brute-force-like attempts and unexpected key changes.

## Netcat/Ncat for local diagnostics

In an isolated lab, a simple loopback listener can help understand TCP connections:

```bash
# Terminal 1: bind only to loopback
nc -l 127.0.0.1 9000
# Terminal 2
printf 'hello\n' | nc 127.0.0.1 9000
```

Option syntax differs between implementations. Do not expose a listener to public interfaces or use connection tools against unapproved hosts.
