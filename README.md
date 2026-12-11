# postmarketOS for Meizu M6 Note (m1721)

This repository contains the unofficial `meizu-m1721` pmaports overlay and a
GitHub Actions workflow that builds a postmarketOS `phosh` image for the Meizu
M6 Note (Snapdragon 625 / MSM8953, aarch64).

The port is not in upstream pmaports. The device recipes and kernel patches are
therefore copied into an official pmaports checkout during CI. The source
overlay is maintained at
[`nomorecoolnicknames/meizu-m1721-pmaports`](https://github.com/nomorecoolnicknames/meizu-m1721-pmaports)
and the kernel branch is
[`nomorecoolnicknames/linux@meizu-m1721`](https://github.com/nomorecoolnicknames/linux/tree/meizu-m1721).

The patched kernel is deliberately packaged as
`linux-postmarketos-qcom-msm8953-meizu-m1721`, rather than reusing the generic
MSM8953 package name. This prevents pmbootstrap from selecting a newer generic
binary kernel without the M6 Note device patches.

## Build locally

```sh
git clone https://gitlab.postmarketos.org/postmarketOS/pmaports.git
cp -a device temp pmaports/
python3 -m pip install --user pmbootstrap
pmbootstrap -p "$PWD/pmaports" init
# In the prompts select: channel edge, vendor meizu, device m1721,
# UI phosh, and the OpenRC service manager.
pmbootstrap -p "$PWD/pmaports" install --password pmos
pmbootstrap -p "$PWD/pmaports" export /tmp/postmarketOS-export
```

The workflow performs the same overlay and produces `postmarketOS-export/` as
an artifact. It also fails if `boot.img`, `meizu-m1721.img`, or `lk2nd.img` is
missing, preventing an incomplete kernel-less artifact from being published.
Builds can take a long time and consume substantial disk space.

## Flashing warning

This device keeps lk2nd in the first 512 KiB of the boot partition. In lk2nd
fastboot, write the generated boot image at a **512 KiB offset**; do not erase
or overwrite that region. Verify the image and partition name for your handset
before flashing. The port is experimental and flashing is at your own risk.

Hardware support and limitations are documented in the [device wiki page](https://wiki.nura.eco/wiki/Meizu_M6_Note_(meizu-meilan-note-6)).
