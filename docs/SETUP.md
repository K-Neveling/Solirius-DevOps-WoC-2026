# Environment Setup Log

- **OS:** macOS (arm64, zsh) on Solirius managed laptop
- **Pre-installed tools:** `git` 2.51.0, Docker 29.10.2, VS Code 1.151.1 (`ms-azuretools.vscode-docker`, `ms-python.python`)
- **Added in Part 1:** `hashicorp.terraform` VS Code extension (2.40.1)
- **Added in Part 3:** `azure-cli` (2.94.1), `terraform` (1.17.3 via `hashicorp/tap`)
- **Azure CLI login:** Verified via `az account show --output table` (`Azure subscription 1`, Enabled, tenant `Reply`)
- **Issues & resolutions:**
  - `sudo ln -sf ... /usr/local/bin/code` failed (`not in the sudoers file`); resolved with a user-space symlink at `~/.local/bin/code` and `PATH` in `~/.zshrc`.
  - Homebrew auto-cleanup removed older unused formulae/caches (including `python@3.13`).
