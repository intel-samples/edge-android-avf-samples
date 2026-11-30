# Linux\* VMs with OCI Containers on Edge Android\* (Android 16, AVF)

This sample adds an evaluation setup to the Android\* 16 Base BSP Reference Release for Edge Platforms (Release 1.1). It runs Linux VMs with OCI containers (Podman) on the Android Virtualization Framework (AVF). The VMs start automatically each time Android boots.

The sample VM, `demo-backend`, is a Debian 12 VM that runs nginx and Redis. It connects to the network through Android, and Android apps can reach its containers.

> **Note:** This is a test and evaluation setup, not for production devices. VM images are stored in `/data/local/tmp` and copied to the device with `adb`. For production requirements, see [Moving to production](#moving-to-production).

## Contents

- [Reference documents](#reference-documents)
- [Overview](#overview)
- [Package contents](#package-contents)
- [Requirements](#requirements)
- [1. Download the BSP source code](#1-download-the-bsp-source-code)
- [2. Apply the patch](#2-apply-the-patch)
- [3. Build Android](#3-build-android)
- [4. Flash the device and check AVF](#4-flash-the-device-and-check-avf)
- [5. Build the sample VM image](#5-build-the-sample-vm-image)
- [6. Install the VM on the device](#6-install-the-vm-on-the-device)
- [7. Validate](#7-validate)
- [Next steps](#next-steps)
- [Limitations](#limitations)
- [Moving to production](#moving-to-production)
- [Troubleshooting](#troubleshooting)

## Reference documents

| Document | Location |
|---|---|
| Android\* 16 Base BSP Reference Release for Edge Platforms: Getting Started Guide | [Getting_Started.md](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md) |
| Android\* 16 Base BSP Reference Release for Edge Platforms: Release Notes (Release 1.1) | [README.md](https://github.com/edge-aosp-bsp/manifest/blob/master/README.md) |
| Release 1.1 manifest | [BM_BSP_2026_Q3_V2_A16.xml](https://github.com/edge-aosp-bsp/manifest/blob/master/stable-build/A16/BM_BSP_2026_Q3_V2_A16.xml) |
| Linux VMs with OCI Containers on Edge Android: Evaluation Guide v1.0 (design options and production readiness) | [PDF in this repository](Linux_VMs_with_OCI_Containers_on_Edge_Android_-_Evaluation_Guide-v1.0.pdf) |

## Overview

Android cannot run OCI container images (Docker or Podman) directly. This sample runs the containers inside Linux VMs, isolated from Android:

```
Android boot completes
  -> init starts the VM launcher (as the shell user)
  -> the launcher runs `vm run` for each VM folder in /data/local/tmp/avf-vms/
  -> AVF (crosvm) boots each VM with its own Linux kernel
  -> systemd in the VM starts the containers
```

The design choices for this evaluation setup are listed below. The [Evaluation Guide](Linux_VMs_with_OCI_Containers_on_Edge_Android_-_Evaluation_Guide-v1.0.pdf) (sections 2 and 3) compares them with the alternatives.

| Area | Choice | Why |
|---|---|---|
| VM launcher | AVF `vm run` tool, started at boot by an init service as the shell user | No new app and no new SELinux policy |
| Guest OS | Custom Debian 12, built with `debootstrap` | Small, reproducible, one profile per VM |
| Guest kernel | Debian's standard kernel | Has the container features (overlayfs, netfilter, namespaces) that the AVF Microdroid kernel lacks |
| Boot method | Direct kernel boot | The only method that works for Linux guests with the AVF firmware on this platform |
| Container runtime | Podman | No daemon, Docker-compatible, one systemd service per container |
| Container images | Stored in the VM image at build time; containers created on first boot | Containers start without a network |
| Networking | AVF networking (DHCP and NAT through Android) for one VM | AVF supports one networked VM; `vm run` needs a one-line change to enable it ([step 2](#enable-networking-for-the-vm)) |
| VM disk location | `/data/local/tmp/avf-vms/<vm>/`, copied with `adb` | Works with the existing AVF security policy |

## Package contents

| File | Description |
|---|---|
| `0001-Test-Add-AVF-Linux-VM-with-OCI-containers-evaluation.patch` | Patch for `vendor/intel/utils_vertical` |
| `Linux_VMs_with_OCI_Containers_on_Edge_Android_-_Evaluation_Guide-v1.0.pdf` | Evaluation Guide: design options, chosen solution and production readiness |
| `README.md` | This guide |

The patch adds one patch to `vendor/intel/utils_vertical`. `lunch` applies it to the source tree:

| Project | Change |
|---|---|
| `device/intel/mixins` | Adds `avf-container-vm/`: a VM launcher that runs at boot, scripts to build and install VM images, sample VM profiles and documentation |

## Requirements

- **Source code:** Release 1.1, manifest [BM_BSP_2026_Q3_V2_A16.xml](https://github.com/edge-aosp-bsp/manifest/blob/master/stable-build/A16/BM_BSP_2026_Q3_V2_A16.xml). The examples below use `~/rpl-android-bm` as the source folder, as in the [Getting Started Guide](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md).
- **Platform:** Intel® Core™ Processor (14th Gen). AVF is supported only on this platform.
- **BIOS:** Intel (VMX) Virtualization and VT-d enabled. See [BIOS Settings](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#bios-settings).
- **Build target:** `caas-userdebug`. The VM launcher is installed only in `userdebug` and `eng` builds.
- **Build machine:** Ubuntu\* 22.04, set up as described in [Build Host Machine](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#build-host-machine), with internet access. The VM image build downloads Debian packages and container images from Docker Hub. Install these extra packages:
  ```bash
  sudo apt update
  sudo apt install -y debootstrap debian-archive-keyring e2fsprogs cpio gzip
  ```
- **Device storage:** about 10 GB free in `/data` for the sample VM.

## 1. Download the BSP source code

Download the Release 1.1 source code with the manifest `BM_BSP_2026_Q3_V2_A16.xml`, as described in [Download and Build the Source Code](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#download-and-build-the-source-code) in the Getting Started Guide.

## 2. Apply the patch

```bash
cd ~/rpl-android-bm/vendor/intel/utils_vertical
git am /path/to/0001-Test-Add-AVF-Linux-VM-with-OCI-containers-evaluation.patch
```

`git am` needs your Git name and email. See [Git Setup for Build Environment](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#git-setup-for-build-environment).

### Enable networking for the VM

The `vm run` tool in the AOSP `packages/modules/Virtualization` project accepts `--network-supported`, but it does not pass the setting to VMs that use a raw VM config (as this sample does). Without this change, the VM has no network interface. Make the change once in your source tree, before you build Android.

1. Open `packages/modules/Virtualization/android/vm/src/run.rs` in the function `command_run()`.
2. Add the line marked with `+` after the `teeServices` line:

   ```diff
        vm_config.teeServices = config.common.tee_services().to_vec();
   +    vm_config.networkSupported = config.common.network_supported();
        run(
            get_service()?.as_ref(),
            &VirtualMachineConfig::RawConfig(vm_config),
   ```

   Or run this command from the source folder:

   ```bash
   cd ~/rpl-android-bm/packages/modules/Virtualization
   sed -i '/vm_config.teeServices = config.common.tee_services().to_vec();/a\    vm_config.networkSupported = config.common.network_supported();' android/vm/src/run.rs
   ```

3. Check the change:

   ```bash
   git diff android/vm/src/run.rs
   ```

   The output shows one added line, `vm_config.networkSupported = config.common.network_supported();`.

With this change, `vm run --network-supported` makes AVF create the `avf_tap_fixed` network interface and share Android's connection with the VM.

## 3. Build Android

Use the [AVF Build](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#avf-build-trusty-disabled-avf-enabled) from the Getting Started Guide:

```bash
cd ~/rpl-android-bm
export ENABLE_TRUSTY=false
source build/envsetup.sh
lunch caas-userdebug
make flashfiles BASE_LINUX_INTEL_LTS2024_KERNEL=true ENABLE_AVF=true -j16
```

`lunch` applies the new patch. Check that its output shows these lines and no `Conflicts`:

```
Project device/intel/mixins
        Applying                0084-Test-Set-up-Linux-VMs-with-OCI-containers-on-AVF.patch
```

If you run `lunch` again later, these lines show `Already applied` instead.

This setup works with the stock AOSP SELinux policy, so it needs no SELinux changes.

## 4. Flash the device and check AVF

1. Flash the image and boot Android, as described in [Android Image Flashing and Boot-Up](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#android-image-flashing-and-boot-up).
2. Connect `adb` (USB, or `adb connect <device-ip>`).
3. Run the checks in [Developer Guide for Validating Android Virtualization Framework (AVF) Enablement](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#developer-guide-for-validating-android-virtualization-framework-avf-enablement).
4. Check that the VM launcher is installed:
   ```bash
   adb shell ls /product/bin/avf_vm_launcher.sh /product/etc/init/init.container-vm.rc
   ```

## 5. Build the sample VM image

On the build machine:

```bash
cd ~/rpl-android-bm/device/intel/mixins/avf-container-vm/scripts
sudo gen/build_rootfs.sh --profile demo-backend
```

This takes several minutes. It ends with `Built:` lines for the output in `../prebuilt/demo-backend/`.

- If your network needs a proxy, export `http_proxy` and `https_proxy`, then run the build with `sudo -E`.
- To log in to the VM console for debugging, add `--root-password <password>`. Use this only for test images; see section 5 of `USER_GUIDE.md`. Never ship an image built with `--root-password`.

## 6. Install the VM on the device

```bash
./push_vm_to_device_staging.sh demo-backend ../prebuilt/demo-backend
adb reboot
```

This copies the VM to `/data/local/tmp/avf-vms/demo-backend/` on the device. The VM disk is 10 GB, so the copy takes a few minutes. From now on, the VM starts each time Android boots.

## 7. Validate

Wait about one minute after Android has booted, then run:

```bash
./validate_option_c_runtime.sh
```

Check these results:

| Section | Expected result |
|---|---|
| [1] SELinux mode | `Enforcing` |
| [4] Launcher service state | `running`, and both files listed |
| [6] Running VMs | `demo-backend` is listed |
| [7] Launcher logs | `VM demo-backend started (cpu_topology=cpu_count=2, network=yes)` |
| [9] VM console output | Output from the running VM, such as container logs or the `demo-backend login:` prompt |
| [10] SELinux denials for AVF | No `avc:` lines |
| [11] VM networking | An address on `avf_tap_fixed`, and a line `report-ip: <interface> <vm-ip>/24` |

Check that the containers were created and started:

```bash
adb shell "grep -E 'provision-containers|podman-container@' /data/local/tmp/avf-vms/demo-backend/console.log"
```

The output has `provision-containers: created nginx-proxy ...` and `provision-containers: created redis-cache ...`, followed by both `podman-container@` services starting.

Check that Android can reach the containers. Use the `<vm-ip>` from section [11]:

```bash
adb shell "printf 'GET / HTTP/1.0\r\n\r\n' | nc <vm-ip> 8080"   # HTTP/1.1 200 OK and the nginx welcome page
adb shell "printf 'PING\r\n' | nc <vm-ip> 6379"                 # +PONG from Redis
```

If these results match, the setup works.

## Next steps

After `lunch`, the documentation is in `device/intel/mixins/avf-container-vm/`:

- `README`: overview, folder contents and limitations.
- `USER_GUIDE.md`: how to create a VM with your own containers, use an existing VM image, log in to a VM and manage VMs, plus troubleshooting.

The sample profile `demo-backend` has been tested on a device.

## Limitations

- Evaluation only. VM files in `/data/local/tmp` can be changed or deleted with `adb shell`, and the launcher runs as the shell user.
- Only one VM at a time can have a network. Do not use the AOSP Linux Terminal app at the same time, because it uses the same network interface.
- VMs started at boot take no console input.
- VM images are not part of the Android image; they are copied with `adb`.
- AVF supports only non-protected VMs on this platform. See the AVF disclaimer in [AVF Build](https://github.com/edge-aosp-bsp/manifest/blob/master/Getting_Started.md#avf-build-trusty-disabled-avf-enabled).

## Moving to production

A product needs more than this evaluation setup provides. Section 4 of the [Evaluation Guide](Linux_VMs_with_OCI_Containers_on_Edge_Android_-_Evaluation_Guide-v1.0.pdf) covers this in detail. In summary:

- **Factory load:** Preload a default VM on `/product`, then either copy it to protected storage on `/data` on first boot or use it as a read-only root disk with a separate writable data disk. Add signed VM image bundles for field updates and extra VMs. A raw 10 GB disk does not fit in the super partition, so ship a small root image and grow it on the device.
- **Launch method:** Either give the `vm run` launcher its own SELinux domain and a protected data folder (shortest path from this setup), or write a privileged system app that uses the AVF framework API (for app-level control such as a status API and managed updates).
- **Security:** No root password or console login in production images. Sign VM bundles and keep the signing key outside the source tree. Expose only the container ports that are needed.
- **Reliability:** Restart VMs that crash (up to a limit), stop them cleanly at shutdown, and run reboot-loop and power-cut tests.
- **Resources:** Plan RAM for Android plus all VMs, and `/data` space for root and data disks.
- **Qualification:** `user` build, SELinux enforcing, CTS/VTS, and OTA update and rollback tests.

## Troubleshooting

For problems on the device (VM does not start, no network, containers not running), see the troubleshooting table in `device/intel/mixins/avf-container-vm/USER_GUIDE.md`.

**`gen/build_rootfs.sh` fails because `debootstrap` cannot verify the Debian 12 (bookworm) release signature**

The `debian-archive-keyring` package in Ubuntu 22.04 is older than Debian 12 and does not have its signing key. Ubuntu does not provide a newer version, so install the current package from Debian, then run the build again:

```bash
cd /tmp
curl -O http://deb.debian.org/debian/pool/main/d/debian-archive-keyring/debian-archive-keyring_2025.1_all.deb
sudo dpkg -i debian-archive-keyring_2025.1_all.deb
```

---

\*Other names and brands may be claimed as the property of others.
