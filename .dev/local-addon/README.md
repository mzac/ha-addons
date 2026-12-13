# Test a branch of the exporter on a real Home Assistant

The Supervisor builds this folder on the device from a branch of `mzac/rdkb-modem-exporter`
(no release image needed). Hidden folders are skipped by the app store, so this never shows up
for users of the repository.

1. Copy this folder to the `addons` share of Home Assistant (Samba app) or to `/addons/` over
   SSH, as `/addons/rdkb-modem-exporter-dev/`.
2. **Settings > Apps > App store > (three dots) > Check for updates**; the app appears
   under *Local apps* as *RDK-B Modem Exporter (local build)*. Install (the build takes a few
   minutes) and fill in the options.
3. Another branch: change `ARG BRANCH=` in the Dockerfile, then **Rebuild** on the app page
   (`ha apps rebuild --force local_rdkb-modem-exporter-dev` over SSH).
4. Remove it when done: uninstall, delete the folder.

The build installs the program with pip from git and its dependencies from PyPI. It is not
hash-pinned, unlike the release image.
