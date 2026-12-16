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
