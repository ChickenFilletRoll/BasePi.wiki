# How to Build & Customize 🧩

BasePi compiles automatically in the cloud using GitHub Actions and Raspberry Pi's `pi-gen` build system.

## Repository Structure
* `config` — Core OS settings (hostname, username, password, release version, and stage list).
* `custom-stage/prerun.sh` — Copies the base root filesystem from `stage2` into `stage-basepi`.
* `custom-stage/00-install-apps/00-packages` — Space-separated list of `apt` packages installed during build time.
* `custom-stage/00-install-apps/01-run.sh` — Custom bash script executed inside `chroot` (currently sets `/etc/motd`).
* `.github/workflows/build-distro.yml` — The GitHub Actions pipeline that builds and packages `BasePi.bin`.

---

## Adding Your Own Packages
1. Edit `custom-stage/00-install-apps/00-packages`.
2. Add any Debian Trixie ARM64 package names separated by spaces (avoid blank lines or `#` comments).
3. Commit your changes and trigger a build under **Actions -> Build BasePi -> Run workflow**.

---

## Creating OS Variants with Branches
To build specialized versions of BasePi (such as a MagicMirror kiosk OS or retro console) without modifying your clean base:
1. Create a new Git branch from `main` (e.g., `magicmirror`).
2. Add a new stage folder (remembering to include a `prerun.sh` file) and append it to `STAGE_LIST` in the workflow.
3. Run the GitHub Action from that branch to compile a separate `.bin` image.
