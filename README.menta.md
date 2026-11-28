# pkg-mate-utils (Menta Linux)

Debian packaging (from debian-mate-team/mate-utils on Salsa, 1.26.1-2) of mate-utils
**upstream main** (git snapshot, `1.29.1+git20261117.1745848-1menta1` = `<release>+git<date>.<commit>`).
CI clones https://github.com/mate-desktop/mate-utils, checks out the commit from the version
string and builds the orig tarball with `git archive`. To package a newer commit, bump the date
and hash with `dch`.

- `--enable-wayland=yes --enable-in-process=yes`: configure fails rather than silently dropping
  Wayland support. The Dictionary applet is an in-process module in
  `/usr/lib/<multiarch>/mate-utils/`.
- mate-screenshot Wayland window capture (PR #403) is merged upstream, so the patch is gone.
- Builds on unstable and trixie (trixie-backports `wayland-protocols`).

Versioning: `<upstream>-<debian rev>mentaN`; bump with `dch -i`.
CI builds on every push to `master`; tag `menta/<version>` also publishes releases.
