# Robot controller

Run `ansible-playbook -u alice playbooks/runtime.yml` after hardware setup.
The play pins the ARM64 image, checks the installed RPO model and YAML
files, and installs a manual service. Docker starts at boot. The controller
requires an explicit start by an operator.

The container runs as the numeric UID of `roboto`. It sees the IMU as
`/dev/ttyUSB0` and reads the gamepad through the input group. The host
configures SocketCAN. The controller uses cores 1–3, affinity mode, an
RT priority limit of 98 and unlimited locked memory on the stock kernel.

Secure the robot on its stand and isolate motor power for the first check.
Keep a local operator at the physical cutoff. Losing SSH or gamepad input
does not guarantee that the last velocity command expires. Never rely on
a service stop as an emergency stop.

```sh
sudo systemctl start roboto-controller
systemctl status roboto-controller
sudo journalctl --no-pager -u roboto-controller
sudo systemctl stop roboto-controller
```

The service runs the prebuilt inference and joy processes directly, using
the Fast DDS profile selected by the upstream launcher. Either process
exiting ends the run. Review the journal for initialization failures.
Operators have no general Docker access through these commands. Sudo
records the requesting account in the system journal.

## Recordings

The Pi keeps the system journal across reboots (256 MB limit) and expires
inactive run files under `/var/log/roboto` after seven days. Copy valuable
runs off the card before then. CAN capture can fill a card during a long
run. Check `df -h /var/log/roboto` between experiments.
