# How to Customize BasePi 🧩

If you want to fork BasePi and create your own specialized distribution on top of it, here is how the repository is organized:

## Repository Structure
* `config` — Core OS settings (hostname, username, password, release version, and stage list).
* `custom-stage/prerun.sh` — Copies the base root filesystem from `stage2` into `stage-basepi`.
* `custom-stage/00-install-apps/00-packages` — Space-separated list of `apt` packages pre-installed in BasePi.
* `custom-stage/00-install-apps/01-run.sh` — Custom bash script executed inside `chroot` during image creation (sets `/etc/motd`).

---

## Adding Your Own Packages
1. Fork this repository to your own GitHub account.
2. Edit `custom-stage/00-install-apps/00-packages`.
3. Add any Debian Trixie ARM64 package names separated by spaces (avoid blank lines or `#` comments).

---

## Creating OS Variants with Branches
To build specialized versions of BasePi (such as a MagicMirror kiosk OS or retro console) without modifying your clean base:
1. Create a new Git branch from `main` (e.g., `magicmirror`).
2. Add a new stage folder (remembering to include a `prerun.sh` file) and append it to `STAGE_LIST` in your build workflow.

---

## Creating OS Variants with Branches
To build specialized versions of BasePi (such as a MagicMirror kiosk OS or retro console) without modifying your clean base:
1. Create a new Git branch from `main` (e.g., `magicmirror`).
2. Add a new stage folder (remembering to include a `prerun.sh` file) and append it to `STAGE_LIST` in the workflow.
3. Run the GitHub Action from that branch to compile a separate `.bin` image.
