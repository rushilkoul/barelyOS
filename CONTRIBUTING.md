### contributing to barelyOS

barelyOS is ~1,100 lines of C (`src/init/` and `src/shell/`) sitting on top of Buildroot. if you want to mess around with Linux internals, syscalls, and how a shell or PID 1 actually works, this is a pretty good place to start.

---

### setup

linux or WSL2 only. you'll need `gcc`, `make`, buildroot's host deps, and `qemu`.

**ubuntu / debian / wsl**
```bash
sudo apt update
sudo apt install build-essential git wget cpio unzip rsync bc python3 libncurses-dev qemu-system-x86 qemu-utils
```

**arch**
```bash
sudo pacman -S base-devel git wget cpio unzip rsync bc python ncurses qemu-system-x86 qemu-img
```

**fedora**
```bash
sudo dnf install @development-tools git wget cpio unzip rsync bc python3 ncurses-devel qemu-system-x86 qemu-img
```

fork the repo, then clone with submodules (buildroot is a submodule):
```bash
git clone --recurse-submodules https://github.com/<your-username>/barelyOS.git
cd barelyOS
```
(forgot `--recurse-submodules`? run `git submodule update --init --recursive`)

---

### building & testing

**if you're only touching `barelysh` (`src/shell/`):**
you don't need to wait for buildroot. compile and run the shell directly on your host machine:
```bash
make -C src/shell
./rootfs-overlay/bin/barelysh
```
*(just don't run `poweroff` or `reboot` on your host lol)*

**full OS build + QEMU:**
```bash
# first time only (compiles toolchain, kernel, rootfs — takes a bit)
make defconfig
make -C buildroot -j$(nproc)

# build init + shell and pack the image
make

# boot in qemu
make run-os
```
to exit QEMU: `Ctrl A, X` or type `poweroff` in the shell.

---

### layout

```text
barelyOS/
├── Makefile                  # build & qemu targets
├── barelyos_defconfig        # buildroot config (x86_64, linux 6.18.7, ext2)
├── buildroot/                # buildroot submodule (2026.08.1)
├── patches/                  # buildroot patches
├── rootfs-overlay/           # copied straight into the rootfs
│   ├── bin/barelysh
│   └── sbin/barely-init
└── src/
    ├── init/main.c           # custom PID 1
    └── shell/
        ├── Makefile          # standalone shell build
        ├── shell.h
        └── shell.c           # barelysh + built-in coreutils
```

---

### workflow

1. pick an issue from the Issues tab and leave a comment so people know you're on it.
2. branch off `main`:
   ```bash
   git checkout -b fix/whatever
   # or feat/whatever
   ```
3. make your changes, test them (in host `barelysh` and/or `make run-os`), and make sure `make -C src/shell` / `make init` compiles with zero `-Wall -Wextra` warnings.
4. commit, push to your fork, and open a PR against `main` (mention `Closes #<issue>` and how you tested it).

---

### notes

- one fix/feature per PR makes it way easier to review.
- check syscall return values (`perror` on failure) and free whatever you `malloc`.
- test weird inputs (missing args, bad paths, empty files) so the shell doesn't just segfault.
- if you're stuck on something, ask on the issue.
