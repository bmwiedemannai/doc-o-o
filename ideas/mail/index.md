---
layout: main
title: Email and calendars with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Email and calendars with openSUSE

| Application | Good for | Package |
|---|---|---|
| Thunderbird | Email, calendars and contacts, on every desktop | `MozillaThunderbird` |
| Evolution | Email, calendars and contacts in GNOME, also with Microsoft Exchange if you add `evolution-ews` | `evolution` |
| Geary | Simple email for GNOME | `geary` |
| GNOME Calendar | A simple calendar for GNOME | `gnome-calendar` |
| KMail | Email for KDE Plasma | `kmail` |
| KOrganizer | Calendars and tasks for KDE Plasma | `korganizer` |
| Merkuro | A modern calendar for KDE Plasma | `merkuro` |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

## Set up your email

Install Thunderbird:

```bash
sudo zypper install MozillaThunderbird
```

Start it and enter your name, email address and password. Thunderbird knows the settings of many providers. If it does not find yours, look for "IMAP" and "SMTP" in the help pages of your provider. Some providers want you to log in on their website, or to create a separate password for email applications.

With IMAP, your messages stay on the server, so you see the same ones on your phone.

## Try it: send an invitation

Calendar applications exchange events as small text files. Save this as `concert.ics`:

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Example//Garden Concert//EN
BEGIN:VEVENT
UID:garden-concert-2027@example.org
DTSTAMP:20270101T120000Z
DTSTART:20270605T180000
DTEND:20270605T200000
SUMMARY:Garden Concert
LOCATION:Our garden
END:VEVENT
END:VCALENDAR
```

`DTSTART` is the date and time: 5 June 2027 at 18:00. Open the file with your calendar application to add the event, or attach it to an email so that your friends can do the same. For a nice invitation to go with it, see [Write and publish]({{ '/ideas/writing/' | prefix_locale }}).

## Use the same calendar everywhere

If your calendar is on a server, such as Nextcloud, your computer and your phone can share it. Look for "CalDAV" in the help pages of your provider and add that address as a network calendar.

</div>
