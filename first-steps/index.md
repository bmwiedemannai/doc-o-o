---
layout: main
title: First steps after installing openSUSE
---
<div class="container py-5 first-steps" lang="en" markdown="1">

# First steps after installing openSUSE
{: .no_toc}

{: .lead}
You have just installed openSUSE. This page takes you from a fresh system to one that is up to date, plays your videos and runs your applications. Do steps 1 and 2 first, then pick what you need.

Last checked in December 2026 on Leap 16.1 and Tumbleweed. Not tested: Leap 16.0, Slowroll, running Steam, and the NVIDIA, printer and scanner steps on real hardware.

* Table of contents
{:toc}

## Before you start

Many steps on this page are commands for a terminal. Open an application such as Konsole or GNOME Console, paste the command and press Enter.

Commands starting with `sudo` change the system and ask for a password. Depending on your setup, this is your own password or the one for `root`, the administrator. Nothing appears on the screen while you type it.

Some steps differ between the openSUSE distributions. To see which one you have, run:

```bash
grep PRETTY_NAME /etc/os-release
```

- **Leap** has regular releases, such as 16.1, that receive fixes for a fixed time.
- **Tumbleweed** is a rolling release that gets new software versions all the time.
- **Slowroll** is based on Tumbleweed but updates more slowly. Follow the Tumbleweed steps unless told otherwise.

## 1. Update your system

Updates bring security fixes, so install them before anything else.

| Distribution | Command |
|---|---|
| Leap | `sudo zypper update` |
| Tumbleweed, Slowroll | `sudo zypper dist-upgrade` |
{: .table}

The short forms are `zypper up` and `zypper dup`. On Tumbleweed and Slowroll, use `dup`: these distributions also replace, rename and remove packages, which `up` does not fully handle.

Zypper shows what it is going to do and asks before it changes anything. Restart the computer when the update included a new kernel or when zypper recommends it.

## 2. Know how to undo a bad update

A standard installation uses the Btrfs file system, which can keep earlier states of your system, called snapshots. openSUSE takes one before and after each zypper transaction. If an update breaks something, you can go back:

1. Restart the computer and choose a snapshot in the boot menu. Snapshots are listed with their date, and `pre` means "before the change":
   - On Leap, open **Start bootloader from a read-only snapshot** first.
   - On Tumbleweed, the snapshots may be listed directly in the menu, starting with **Snapper:**.
2. Check that the problem is gone. The system is read-only at this point, so some things may not work yet.
3. Make this state permanent, then restart:

   ```bash
   sudo snapper rollback
   ```

To list your snapshots, run `sudo snapper list`.

{: .alert .alert-info}
Snapshots are not backups. They are on the same disk as your system, and they do not include your personal files in `/home`. Keep copies of important files on another device.

## 3. Find your way without YaST

Many older guides tell you to open YaST. Leap 16 has replaced it with other tools. Tumbleweed and Slowroll still offer it, but these tools work there too:

| Task | Tool |
|---|---|
| Install and remove packages, manage repositories | Myrlyn (`sudo zypper install myrlyn`) |
| Network, printers, users, display, sound | The settings application of your desktop |
| Services, storage, firewall, logs | Cockpit, in your web browser |
{: .table}

To use Cockpit, install and start it:

```bash
sudo zypper install cockpit
sudo systemctl enable --now cockpit.socket
```

Then open <https://localhost:9090> and log in with your user name. Your browser warns about the certificate, because Cockpit creates its own.

## 4. Install applications

Look for applications in this order:

1. **The openSUSE repositories.** This software is built and tested for your system. Use Discover (KDE Plasma), Software (GNOME), Myrlyn, or `sudo zypper install NAME`.
2. **Flathub.** It offers many desktop applications as Flatpaks, which bring their own libraries and do not affect the rest of your system.
3. **Other repositories**, such as Packman or `home:` projects on the Open Build Service. They can replace system packages and cause conflicts during updates. Add them only if you need them and trust the people behind them.

Discover and Software can show Flathub applications too. To add Flathub to your system, run:

```bash
sudo zypper install flatpak flatpak-remote-flathub
```

Then log out and back in. After that you can install applications from [flathub.org](https://flathub.org/), for example:

```bash
flatpak install flathub org.videolan.VLC
```

Zypper does not update Flatpaks. Use Discover or Software, or run `flatpak update`.

Looking for inspiration? See [what you can do with openSUSE]({{ '/ideas/' | prefix_locale }}).

## 5. Play videos and music

Most videos work once you have [updated your system](#update-your-system): the first update also installs the decoder for H.264, the most common format. Free formats such as VP9 and AV1 work from the start.

Patents restrict some other formats, such as H.265 (HEVC), so openSUSE does not include them. If a video does not play, try these options in order:

1. **Install a player from Flathub**, such as VLC from the [previous step](#install-applications). It brings its own codecs and does not change your system.
2. **Use Packman if you need the codecs in all applications**, including your web browser. Packman is a community repository that is not part of openSUSE. The `opi` tool adds it and installs the codecs:

   ```bash
   sudo zypper install opi
   opi codecs
   ```

   Answer the questions with yes and pick a mirror near you. If zypper reports a conflict between two versions of `ffmpeg`, choose the solution that uninstalls the older one.

{: .alert .alert-info}
Packman replaces some system packages with its own versions, including graphics drivers. If a later update reports a conflict with Packman packages, cancel it and try again a few days later.

## 6. Set up NVIDIA graphics

AMD and Intel graphics work without extra steps. Leap 16.1 also installs NVIDIA's driver by default on supported cards. To check whether it works, run:

```bash
nvidia-smi
```

If this shows your card, you are done. Otherwise, first add the NVIDIA repository for **your** distribution:

| Distribution | Command |
|---|---|
| Leap | `sudo zypper install openSUSE-repos-Leap-NVIDIA` |
| Tumbleweed | `sudo zypper install openSUSE-repos-Tumbleweed-NVIDIA` |
| Slowroll | `sudo zypper install openSUSE-repos-Slowroll-NVIDIA` |
{: .table}

Then install the driver for your card. If you do not know which card you have, install `inxi` with `sudo zypper install inxi` and run `inxi -G`:

- GeForce GTX 16 series, RTX series and newer:

  ```bash
  sudo zypper install nvidia-open-driver-G07-signed-kmp-meta
  ```

- GeForce GTX 900 and GTX 10 series. If your computer uses Secure Boot (`mokutil --sb-state` shows it), you need a `root` password for this driver. If you have none, set one first with `sudo passwd root`:

  ```bash
  sudo zypper install nvidia-driver-G06-kmp-meta
  ```

  With Secure Boot, a blue screen about MOK, the key that signs the driver, appears at the next start. Choose **Enroll MOK** and enter the `root` password. This screen uses the US keyboard layout. If you skip it, the driver does not load. The screen can appear again after driver updates.

Restart the computer, then run `nvidia-smi` again.

For older cards, ask in the [forums](https://forums.opensuse.org/) and name your card.

## 7. Connect printers and scanners

Add printers in the settings application of your desktop. If a network printer or scanner is not found, the firewall may be the reason: by default, it blocks the messages that these devices use to announce themselves.

On a network you trust, such as at home, you can use `home`, a set of less strict firewall rules for trusted networks. Other networks keep the strict rules. First find the name of your connection. It is the one with the type `wifi` or `ethernet`:

```bash
nmcli connection show --active
```

Then run these commands with that name instead of `NAME`:

```bash
sudo nmcli connection modify "NAME" connection.zone home
sudo nmcli connection up "NAME"
```

Many network scanners work without a vendor driver once this package is installed:

```bash
sudo zypper install sane-airscan
```

## 8. Play games with Steam

**Tumbleweed and Slowroll** include a Steam package:

```bash
sudo zypper install steam
```

**Leap 16** does not include Steam or the 32-bit libraries it needs. First allow 32-bit programs to run, then restart the computer:

```bash
sudo zypper install grub2-compat-ia32
```

After that, choose one of these:

- **Steam from Flathub**, after setting up Flathub as in [step 4](#install-applications). It brings its own libraries:

  ```bash
  flatpak install flathub com.valvesoftware.Steam
  ```

- **Steam as a normal package**, from the [games:tools:steam](https://build.opensuse.org/project/show/games:tools:steam) repository, which rebuilds the missing 32-bit libraries for Leap. On Leap 16.0, replace `16.1` with `16.0`. Zypper asks whether you trust the key of the new repository:

  ```bash
  sudo zypper addrepo --refresh https://download.opensuse.org/repositories/games:/tools:/steam/16.1/games:tools:steam.repo
  sudo zypper install steam
  ```

If [SELinux](#when-selinux-blocks-something) blocks a game, this package relaxes some rules for games:

```bash
sudo zypper install selinux-policy-targeted-gaming
```

## 9. When SELinux blocks something

New installations use SELinux, which limits what programs may do. You will rarely notice it. If a program or service fails with "permission denied" although the file permissions are right, look for recent denials:

```bash
sudo ausearch -m AVC -ts recent
```

`<no matches>` means that SELinux has not blocked anything in the last ten minutes.

Do not turn SELinux off. Include the output when you ask for help instead: there is often a setting for exactly your case.

## 10. Get help

- [openSUSE Forums](https://forums.opensuse.org/): questions from beginners are welcome.
- Release notes, listed on the pages for [Leap]({{ '/' | prefix_locale }}) and [Tumbleweed]({{ '/development/' | prefix_locale }}): known problems and changes.
- [Bugzilla](https://bugzilla.opensuse.org/): report bugs in openSUSE.

When you ask for help, say which openSUSE and which desktop you use, what you did, what you expected, and what happened instead. Copy error messages as text. This command collects useful hardware details without serial numbers or addresses:

```bash
inxi -Fz
```

If it is missing, install it with `sudo zypper install inxi`.

Is something on this page wrong or out of date? Please [report it](https://github.com/openSUSE/doc-o-o/issues/new) or [suggest a change](https://github.com/openSUSE/doc-o-o/edit/main/first-steps/index.md).

</div>
