---
layout: main
title: Organize your life with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Organize your life with openSUSE

| Application | Good for | Package |
|---|---|---|
| KeePassXC | Keeping your passwords in one encrypted file | `keepassxc` |
| Déjà Dup | Simple backups | `deja-dup` |
| restic | Backups with commands | `restic` |
| Syncthing | Keeping folders in sync between your devices | `syncthing` |
| Nextcloud | Files on your own or a rented server | `nextcloud-desktop` |
| GnuCash | Accounts for you or a small business | `gnucash` |
| HomeBank | Simple household accounts | `homebank` |
| Gramps | Researching your family tree | `gramps` |
| Tellico | Lists of your books, films and other collections | `tellico` |
| Zim | Notes that link to each other, like a personal wiki | `zim` |
| Xournal++ | Writing by hand and filling in PDF forms | `xournalpp` |
| Document Scanner | Scanning paper documents | `simple-scan` |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

For appointments, see [Email and calendars]({{ '/ideas/mail/' | prefix_locale }}).

## Try it: back up your files

A backup protects your files when a disk breaks or a laptop is lost. If you prefer to click, use Déjà Dup. With commands, restic makes encrypted backups and only stores what has changed:

```bash
sudo zypper install restic
```

Connect a USB disk and open it in your file manager. Find out its folder, which starts with `/run/media/`:

```bash
findmnt --list --output TARGET,SIZE | grep /run/media
```

Use that folder instead of `/run/media/you/DISK` in the following commands, and keep the quotation marks. Create a place for the backups. Restic asks for a new password. **Without this password, nobody can read the backups, not even you**, so keep it somewhere safe:

```bash
restic init --repo "/run/media/you/DISK/backup"
```

Now back up your documents. The last part of the command finds your documents folder, whatever it is called in your language. Repeat the command regularly:

```bash
restic backup --repo "/run/media/you/DISK/backup" "$(xdg-user-dir DOCUMENTS)"
```

Check that the number of files in the output looks right.

Try to get your files back before you need to. This puts a copy of them into a new folder called `restored`:

```bash
restic restore latest --repo "/run/media/you/DISK/backup" --target ~/restored
```

Inside `restored`, your documents are in the same folders as on your disk, starting with `home`. Before you unplug the disk, eject it in your file manager.

The [restic documentation](https://restic.readthedocs.io/en/stable/) explains how to delete old backups.

</div>
