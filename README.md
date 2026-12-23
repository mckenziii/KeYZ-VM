# KeYZ VM

**Your virtual machines in one small window.** Pick an `.iso`, press Start, and it opens in
a machine of its own. Try the system, or install it onto the machine's own virtual disk and
start it again later. KeYZ VM is made for trying
[KeYZ Home OS](https://github.com/mckenziii/KeYZ-Home-OS-Arch) images, and takes any other
`.iso` too.

By CbK Produxtions.

## What you get

| | |
|---|---|
| 🖥️ **A list of machines** | One for every OS image it finds (newest first) and one for each `.iso` you add. |
| 💾 **A disk per machine** | Every machine has its own virtual disk, so what you install in one stays there. It only takes the room really used. |
| ⚙️ **Settings per machine** | Name, processor cores, memory, disk size, UEFI or BIOS start, device types, internet and sound. |
| 🚀 **No setup files to write** | It runs QEMU for you with the right options for each machine. |

## Download

Get the newest version from **[Releases](https://github.com/mckenziii/KeYZ-VM/releases/latest)**.

## Linux

```
tar -xJf KeYZ-VM-*-linux-x86_64.tar.xz
bash CbK_Produxtions_KeYZ_VM/CbK_Produxtions_KeYZ_VM_Start.sh
```

Add `--install-menu` to the start line to put KeYZ VM in your app menu (`--uninstall-menu`
takes it out again). Starting it a second time brings the open window forward.

**It needs QEMU**, which it doesn't install by itself. When QEMU is missing, starting a
machine shows the command for your system:

| | |
|---|---|
| Arch Linux, KeYZ Home OS | `sudo pacman -S qemu-desktop edk2-ovmf` |
| Ubuntu, Debian | `sudo apt install qemu-system-x86 qemu-system-gui qemu-utils ovmf` |
| Fedora | `sudo dnf install qemu-kvm qemu-img edk2-ovmf` |

Good to know on Linux:

- Several machines can run at the same time; the list marks them "running".
- A machine keeps running when you close the KeYZ VM window.
- It uses the PC's hardware virtualization (`/dev/kvm`). Where that's missing or not allowed for your account, KeYZ VM asks first: the machine then runs very slowly.
- Sound goes to your desktop's sound server (PulseAudio or PipeWire).
- The standalone program needs a Linux about as new as KeYZ Home OS 2026.12. On an older one, install Python 3 with Tkinter and the same start line runs the program's source instead.
- KeYZ Home OS images are listed by themselves when the `CbK_Produxtions_KeYZ_Home_OS` project folder is next to KeYZ VM's folder. Otherwise, add your `.iso` files with **Add an .iso...**.

## Windows

The Windows version is for people who build KeYZ Home OS on Windows. It needs (P.S. this is ONLY if you want to build KeYZ Home OS on Windows, NOT NEEDED CAN SKIP, ty :3)

- WSL with its `archlinux` system, the same as building KeYZ Home OS;
- the KeYZ Home OS project folder next to KeYZ VM's folder (`..\CbK_Produxtions_KeYZ_Home_OS\`). KeYZ VM lists the images in that project's `_out` folder and runs its machines through that project's build environment.

Without those the window still opens and shows the `.iso` files you added, but no machine
can start: it tells you what it didn't find. **On any other PC, use the Linux version.**

Unzip it, then double-click `CbK_Produxtions_KeYZ_VM.exe`.

Good to know on Windows:

- Several machines can run at the same time; the list marks them "running". They share WSL's memory, so together they shouldn't ask for more than it has.
- Close a machine's window to stop it. It can be started again right away.
- Machines and the KeYZ Home OS image build don't run at the same time. Whichever is turned away says what is in the way.
- Every machine has a console window next to it. When a start doesn't work, that console stays open and says why.

## Buttons

| | |
|---|---|
| **Start from the .iso** | Starts the machine in its own window: try the system, or install it onto the machine's empty virtual disk. A double-click on a machine does the same. |
| **Start installed system** | Starts what you installed onto that virtual disk. |
| **Settings...** | Everything about the machine, see below. |
| **Empty its disk** | Erases that virtual disk. |
| **Add an .iso...** | Adds any other `.iso` as a machine. The file stays where it is. An `.iso` that is empty or not complete (a download that was cut off) is refused with a message that says so, here and again when a machine is started from it. |
| **Remove** | Takes an added `.iso` off the list and deletes its virtual disk. |

## Settings

| | |
|---|---|
| **Name** | Whatever you like. |
| **Processor cores, memory** | Start at 4 cores and 4 GB; up to all the cores and 70% of the memory there is. |
| **Virtual disk** | 8 to 128 GB, 64 GB to start with. A disk that holds something can be made bigger, not smaller (empty it first). |
| **Starts like** | A PC of today (UEFI) or an old PC (BIOS). |
| **Disk and network card** | Fast ones that Linux knows (virtio), or common ones that most installers know (SATA disk, Intel card). |
| **Internet** | On or off. |
| **Sound** | Off to start with. On, the machine's sound plays through your PC. |
| **The .iso** | An added machine can be pointed at another `.iso` file. |

## Where your machines are kept

On Linux, in `CbK_Produxtions_KeYZ_VM_data/linux/` next to the program: `machines.json` (names
and settings) and `vms/<machine>/` with each virtual disk. If that folder can't be written,
KeYZ VM uses `~/.local/share/CbK_Produxtions_KeYZ_VM/` instead.

On Windows the list is in `CbK_Produxtions_KeYZ_VM_data\` and the virtual disks are in the
OS build's work image, which all machines share. Windows and Linux keep their own
lists and disks.

## Known limitations

- ~~Only KeYZ Home OS images have been tried in it so far, no other system's~~ Tested linux mint, ubuntu, KeYZ Home OS Arch, Fedora, Windows, etc. `.iso`.
- Sound: the machine gets a sound card that plays through your PC, ~~but it wasn't checked by ear.~~ 100% plays sound through, if you have any issues reach out via the bug reports for github
- Linux: ~~tried on Arch Linux and on KeYZ Home OS only. The Ubuntu, Debian and Fedora commands above were not tried.~~ All Linux types work with KeYZ VM

## Building it yourself

Both downloads carry the source. On Linux the program is `CbK_Produxtions_KeYZ_VM.py`
(Python 3 and Tkinter); `CbK_Produxtions_KeYZ_VM_build_linux.sh` turns it into the
standalone program with PyInstaller. On Windows it's `CbK_Produxtions_KeYZ_VM.cs`, built by
`CbK_Produxtions_KeYZ_VM_build.bat` with the C# compiler that is part of Windows.

## Credits

KeYZ VM runs its machines with [QEMU](https://www.qemu.org). The standalone Linux program
is made with PyInstaller and carries Python and Tk.

<sub>KeYZ VM is an independent project and isn't affiliated with or endorsed by the QEMU project.</sub>
