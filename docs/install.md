# Install Czesio

Run `pixi shell` from the repository root. The inventory uses `czesio.local`.
Use `-u alice` for the administrator created in Raspberry Pi Imager and
`-e ansible_host=192.168.127.10` to connect by cable instead. Verify the SSH
host fingerprint when switching cards.

To provision a spare Pi while keeping a separate network name, use the
same hostname for Imager and `base_hostname`:

```sh
ansible-playbook -u alice -e ansible_host=czesio-2.local \
  -e base_hostname=czesio-2 playbooks/install.yml
```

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

Alternatively, on a fresh image **before first boot**, the following
command replaces both Imager configuration files with a cable-only setup.
It gives your named administrator passwordless sudo and binds the Pi to
`192.168.127.10/24`. Adjust the mount point and key path.

```sh
ansible-playbook playbooks/prepare-card.yml \
  -e boot_dir=/run/media/alice/bootfs -e card_admin=alice \
  -e card_key="$HOME/.ssh/id_ed25519.pub"
```

Eject the card and boot with a direct cable to the laptop. The Trixie
Lite image includes `dnsmasq-base`, so DHCP starts at first boot. Add a
[Wi-Fi profile](#network) to the inventory before provisioning. Set
`wifi_country` for the deployment location (default `PL`).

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

## Command-line tools

Full provisioning installs the tools listed in
[`tools_packages`](../inventory/host_vars/czesio/tools.yml). To add a tool,
add its Debian package name to the appropriate group. On an existing card, run
`ansible-playbook -u alice playbooks/tools.yml` to install missing packages.

Each group has a matching `tools_<group>` tag. For example, to install only
hardware and performance diagnostics, run:

```sh
ansible-playbook -u alice playbooks/tools.yml \
  --tags tools_hardware,tools_performance
```

The `base`, `can` and `gamepad` roles install `usbutils`, `can-utils` and
`joystick` respectively during full provisioning.

Start Zsh with `zsh` in your own session. Use `tmux new -s robot`
to keep a session running across SSH disconnects and `tmux attach -t robot`
to reconnect.

## Network

Run `ansible-playbook -u alice playbooks/network.yml` over Wi-Fi with the
Ethernet cable unplugged, or over the static service address. Use the
built-in Ethernet port only for a direct cable or isolated switch. It
serves DHCP even when Wi-Fi works. A laptop using automatic addressing
gets an address in `192.168.127.100–199` without a gateway or DNS. Try
`ssh alice@192.168.127.10` with Wi-Fi off.

Add profiles to the local inventory. Apply them separately with
`ansible-playbook -u alice playbooks/wifi.yml` or as part of the full
installation. Keep the Imager Wi-Fi as a fallback.
NetworkManager picks the highest priority available at connection time.
Use `state: absent` on retired profiles while connected over another link.

```yaml
wifi_networks:
  - ssid: Workshop
    priority: 100
    password: "{{ vault_workshop }}"
  - ssid: OldLab
    state: absent
```

Create `inventory/host_vars/czesio/local-vault.yml` with `ansible-vault create`
and define `vault_workshop` there. Pass `--ask-vault-pass` on subsequent
runs. Never put passwords in public inventory.

The network play installs Tailscale. On a new card run `sudo tailscale up`
on the Pi and approve the device in the browser. Assign the robot tag and
allow SSH for the team in the tailnet policy. Check the assigned DNS name
and retire obsolete nodes when switching cards. Do not copy VPN state.

The host accepts key-based OpenSSH over Ethernet, Wi-Fi and Tailscale.
Only configure trusted wireless networks. The input filter keeps remote
DDS traffic closed. Use SSH over the VPN for administration.

## USB hardware

With the controller stopped, run
`ansible-playbook -u alice playbooks/hardware.yml`. Connect the RBE hub,
one CP210x IMU and the gamepad receiver. The CAN helper expects four
adapters on one hub, mapped by downstream port using the RPO wiring.

| Port | Interface | Limb |
| --- | --- | --- |
| 1 | can0 | Left leg |
| 2 | can1 | Right leg and waist |
| 3 | can2 | Left arm |
| 4 | can3 | Right arm |

Confirm the physical wiring before the first run. Inspect the mapping
with `sudo czesio-can` and `ip -details link show type can`. Check the
IMU with `readlink -f /dev/robot/imu` and the pad with `jstest /dev/input/js0`.

## Full provisioning and checks

Use a stable supply and stop the controller before maintenance. Run the
following over Wi-Fi with the cable unplugged or over the service cable
with internet available over Wi-Fi. Adjust the login for the new card.

```sh
ansible-playbook -u alice playbooks/install.yml
```

This includes system verification without requiring peripherals. Complete
Tailscale enrollment, reboot the Pi and check SSH over the VPN. Connect the
service cable, switch off laptop Wi-Fi and check the wired SSH login too.
With the robot secured and motor power isolated, check USB mapping and
container permissions without running either ROS node:

```sh
ansible-playbook -u alice playbooks/verify.yml -e verify_hardware=true
```

Review `get_throttled` and the input voltage before experiments. Investigate
any undervoltage or throttling flags. The hardware check reads 500 IMU
frames, verifies their checksums and checks for 2 ms sample intervals.
It cannot confirm sensor alignment, motor wiring or safe motion.
See [controller operation](controller.md).

To apply package updates separately use
`ansible-playbook -u alice playbooks/update.yml`. This can reboot the Pi.
Keep the previous card until the replacement passes the same checks.
