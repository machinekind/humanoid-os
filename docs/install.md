# Install Czesio

Run `pixi shell` from the repository root. The inventory uses `czesio.local`.
Use `-u alice` for the administrator created in Raspberry Pi Imager and
`-e ansible_host=192.168.127.10` to connect by cable instead. Verify the SSH
host fingerprint when switching cards.

## Inspect an existing card

With the hub connected, run:

```sh
ansible-playbook -u alice playbooks/inspect.yml
```

The local report in `reference/czesio.txt` includes USB paths, interface
names, installed packages and Docker image IDs. It does not back up images.
Record the image digest and confirm which physical port serves each limb
before replacing a working card.

## First boot

Write Raspberry Pi OS Lite (64-bit, Trixie) with Raspberry Pi Imager.
Set the hostname to `czesio`, enable key-based SSH, create your own
administrator account and configure Wi-Fi with internet access.

Run `ansible-playbook -u alice playbooks/base.yml` to configure the
stock system. The separate [kernel experiment](kernel.md) is optional.

## Personal access

Keep the named Imager administrator as the provisioning account. Pass
`-u alice` on every run and load the key into your SSH agent. A fresh key
login with passwordless sudo is checked before SSH passwords are disabled.
For additional accounts create `inventory/host_vars/czesio/local.yml`
(ignored by Git). Each entry owns the complete list of keys and groups.

```yaml
users:
  - name: bob
    groups: [developers, operators]
    ssh_keys:
      - "{{ lookup('file', '/home/alice/keys/bob.pub') }}"
  - name: carol
    disabled: true
```

Run `ansible-playbook -u alice playbooks/users.yml`. Use `disabled: true`
to expire an account and remove memberships. Omitting it from the list
leaves the account unmanaged. Only add trusted administrators to `admins`
(passwordless sudo). Developers and observers are ordinary local users.
Shell access on the host can include raw SocketCAN and ROS access. Do not
give untrusted users a shell for read-only observation.

## Network

Run `ansible-playbook -u alice playbooks/network.yml` over Wi-Fi with the
Ethernet cable unplugged, or over the static service address. Use the
built-in Ethernet port only for a direct cable or isolated switch. It
serves DHCP even when Wi-Fi works. A laptop using automatic addressing
gets an address in `192.168.127.100–199` without a gateway or DNS. Try
`ssh alice@192.168.127.10` with Wi-Fi off.
