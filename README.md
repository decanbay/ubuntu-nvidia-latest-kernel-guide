# Upgrading Ubuntu 24.04 to Mainline Kernel 6.19 (NVIDIA 590-Open DKMS Fix)

Upgrading from a distribution kernel (6.x) to a bleeding-edge mainline kernel (6.19) breaks the NVIDIA proprietary driver stack at two distinct layers:
1. **Source Layer:** Kernel 6.19 completes the transition from `struct page` to `struct folio` for memory management. The NVIDIA 590 branch expects the old API, causing DKMS compile failures.
2. **Validation Layer:** Kernel 6.19 enforces strict `MITIGATION_RETHUNK` security policies. The kernel's `objtool` utility blocks the build when it detects "naked" return instructions within NVIDIA's proprietary binary blobs.

This guide sequences the installation so the NVIDIA source is staged and patched *before* the mainline kernel is installed, ensuring a seamless, automated DKMS build.

## Prerequisites
* Ubuntu 24.04 currently running a stable kernel (e.g., 6.17).
* Required dependencies: `sudo apt install curl dkms build-essential`

---

## Phase 1: Stage the NVIDIA DKMS Source
Clean the environment and install the 590-open driver on your current, working kernel. This stages the raw source code in `/usr/src/` for patching.

### 1. Clean Legacy Drivers
```bash
sudo apt purge nvidia*580* nvidia*590* -y
sudo rm -rf /usr/src/nvidia-590*
sudo apt autoremove -y
```

### 2. Install the 590-Open Framework
```bash
sudo apt install nvidia-driver-590-open nvidia-dkms-590-open -y
```
*(This builds against your current kernel and extracts the driver source code to `/usr/src/nvidia-590.48.01`.)*

---

## Phase 2: Upgrade the Compiler Environment
Kernel 6.19 is built with GCC-15. You must upgrade your compiler so DKMS matches the mainline kernel's Application Binary Interface (ABI).

### 1. Install GCC-15
```bash
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
sudo apt update
sudo apt install -y gcc-15 g++-15
```

### 2. Force System-Wide Default
```bash
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-15 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-15 100
sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-15 100
sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-15 100
```
*(Verify with `gcc --version` to ensure it outputs `15.x.x`.)*

---

## Phase 3: Patch the NVIDIA Source Code
Address the `struct folio` and `objtool` architectural roadblocks directly in the staged source code.

### 1. Apply the Memory API Patch (via CachyOS)
```bash
cd /usr/src/nvidia-590.48.01
sudo curl -sL https://raw.githubusercontent.com/CachyOS/kernel-patches/master/6.19/misc/nvidia/0003-Fix-compile-for-6.19.patch -o cachy_6.19.patch
sudo patch -p2 < cachy_6.19.patch
```

### 2. Apply the `objtool` Security Bypass
```bash
echo '$(obj)/nvidia.o: private objtool := true' | sudo tee -a /usr/src/nvidia-590.48.01/Kbuild
echo '$(obj)/nvidia-modeset.o: private objtool := true' | sudo tee -a /usr/src/nvidia-590.48.01/Kbuild
```

---

## Phase 4: Install Mainline Kernel
With the compiler updated and the NVIDIA source fully patched, install the mainline kernel. The post-installation scripts will trigger DKMS, which will now successfully compile the module.

### 1. Install the Ubuntu Mainline Utility
```bash
sudo add-apt-repository ppa:cappelikan/ppa -y
sudo apt update
sudo apt install -y mainline
```

### 2. Install Kernel 6.19
Launch the GUI or use the CLI to install the target kernel:
```bash
sudo mainline --install 6.19.10
```
*(During the `dpkg` unpacking phase, DKMS will automatically invoke GCC-15, read the patched source directory, and compile the module flawlessly without breaking `apt` dependencies.)*

---

## Phase 5: Verification
Reboot into Kernel 6.19.10 and verify the DKMS module loaded correctly.

```bash
nvidia-smi
dkms status
```
*Output should show: `nvidia/590.48.01, 6.19.10-061910-generic, x86_64: installed`*
