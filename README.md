# Humanoid OS

This repository provides an Ansible environment for the Raspberry Pi 5 on
[Czesio](https://github.com/machinekind/humanoid). The Pi runs Raspberry Pi OS
Lite (64-bit, Trixie). [Roboto Origin Runtime][runtime] runs ROS 2 Humble
and the robot software in a Docker container.

[runtime]: https://github.com/AntonVynohradov/Roboto-Origin-Runtime

[Install Czesio](docs/install.md) or [run the controller](docs/controller.md).

## Development

On a Linux x86-64 control machine, install [Pixi](https://pixi.sh/) and run
`pixi install --locked` from the repository root.
Run `pixi run ansible --version` to check the installation.

Run `pixi run lint` to check Ansible, YAML and Markdown files.
