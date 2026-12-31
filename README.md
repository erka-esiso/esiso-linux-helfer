<img src="bilder/logo.png" width="96" alt="ESISO Linux-Helfer">

# ESISO Linux-Helfer

**Linux Mint on the MacBook 12" (2017, MacBook10,1): sound, suspend, touchpad and more, set up with one click.**
Interface and manual in English and German.

![Main window / Hauptfenster](bilder/fenster.png)

<img src="bilder/willkommen.png" width="560" alt="Welcome page / Willkommensseite">

## English

**Does this sound familiar?** No sound from the speakers (Cirrus Logic CS4208), the MacBook does not wake up after closing the lid, Wi-Fi is gone after suspend, the pointer jumps while typing.

A small graphical tool that checks and sets up what Linux Mint needs on this machine:

- Sound driver for the CS4208 chip (DKMS, [macbook12-audio-driver](https://github.com/leifliddy/macbook12-audio-driver)), rebuilt for each kernel
- Suspend and resume fixes for SSD and Wi-Fi
- Touchpad lock while typing, right click by corner or two fingers
- Check before reboot after a kernel update
- Protection of the boot entry after a PRAM reset
- A guide in plain words and a question mark next to every function
- Backup to USB or NAS (new, restoring a full system has not been proven yet)

**Tested only on a MacBook 12" (2017) with Linux Mint 22.x and 27.** Other models are untested.

**Known issue:** seen on one MacBook so far: when running on battery, the screen may flicker briefly at irregular intervals. The cause is still being looked for, and it may be that single device. If you see it too, please [open an issue](../../issues).

**Liability:** This tool exists to keep a MacBook 12" (2017) in use. It is not intended for production environments. Use entirely at your own risk. All liability and warranty of ESISO is fully excluded, in particular for data loss, damage to the device or system, downtime and consequential damage. The only exception is what the law makes mandatory. Back up all data before use.

**Install:** download the `.deb` file from [Releases](../../releases/latest), double-click it and install.

**License key:** the tool runs for one day without a key. After that, request a free key inside the program ("Request a key"). Requests are approved by hand, so this can take a while. Internet is needed only once to activate and for updates; after that the tool keeps working offline without a time limit. On activation the tool creates a hardware key from the MacBook's hardware. It ties the license key to exactly this MacBook: updates are available on this MacBook, not on others. After reinstalling Linux Mint, simply enter the same key again. Without a key only the screenshot function keeps working. What has already been set up stays in place.

**Future of the project:** updates are provided as long as the project is used and maintained. There is no guarantee that it will be continued. It may also be discontinued or removed, for example for licensing reasons. Please keep a copy of the downloaded installation file and your license key. Also back up `~/.config/esiso-macbook-helfer/lizenz.json`: with it the tool keeps working on the same MacBook after a reinstall, even if the license server no longer exists.

**Data:** on start and about once a day the tool contacts the ESISO license server and sends the license key, a device ID (a checksum of the SSD serial number or the machine-id), the computer name and the Linux and program version. A key request also sends the name, e-mail address and message you enter.

**Support:** if you like it, you can [support the work voluntarily via PayPal](https://www.paypal.com/ncp/payment/W5Z9EHCP4V32Q). Everyone gets the same key, with or without a payment.

## Deutsch

**Kommt dir das bekannt vor?** Kein Ton aus den Lautsprechern (Cirrus Logic CS4208), das MacBook wacht nach dem Zuklappen nicht auf, das WLAN fehlt nach dem Ruhezustand, der Zeiger springt beim Tippen.

Ein grafisches Programm, das unter Linux Mint prüft und einrichtet, was das MacBook 12" (2017) braucht:

- Sound-Treiber für den Chip CS4208 (DKMS, [macbook12-audio-driver](https://github.com/leifliddy/macbook12-audio-driver)), für jeden Kernel neu gebaut
- Ruhezustand für SSD und WLAN
- Touchpad-Sperre beim Tippen, Rechtsklick in der Ecke oder mit zwei Fingern
- Prüfung vor dem Neustart nach einem Kernel-Update
- Schutz des Starteintrags nach einem PRAM-Reset
- Anleitung in einfachen Worten und ein Fragezeichen neben jeder Funktion
- Oberfläche und Handbuch auf Deutsch und Englisch
- Sicherung auf USB oder NAS (neu, das Zurückspielen eines ganzen Systems ist noch nicht erprobt)

**Getestet nur auf dem MacBook 12" (2017) mit Linux Mint 22.x und 27.** Andere Modelle sind nicht geprüft.

**Bekanntes Problem:** Bisher an einem MacBook beobachtet: Im Akkubetrieb kann der Bildschirm in unregelmäßigen Abständen kurz flackern. Die Ursache wird noch gesucht, es kann auch an diesem einen Gerät liegen. Wer es auch hat, bitte unter [Issues](../../issues) melden.

**Haftung:** Der Helfer dient nur dazu, ein MacBook 12" (2017) weiter zu verwenden. Er ist nicht für produktive Umgebungen gedacht. Verwendung ausschließlich auf eigene Gefahr. Jede Haftung und Gewährleistung von ESISO ist gänzlich ausgeschlossen, insbesondere für Datenverlust, Schäden an Gerät oder System, Ausfälle und Folgeschäden. Ausgenommen ist nur, was das Gesetz zwingend vorschreibt. Vor der Verwendung alle Daten sichern.

**Installieren:** Die `.deb`-Datei unter [Releases](../../releases/latest) herunterladen, doppelklicken, installieren.

**Lizenz-Key:** Ohne Key läuft der Helfer einen Tag. Danach im Programm „Key ansuchen“, der Key ist kostenlos. Anfragen werden von Hand freigegeben, das kann etwas dauern. Internet braucht es nur einmal zum Freischalten und für Updates, danach läuft der Helfer auch ohne Internet unbegrenzt weiter. Beim Freischalten erstellt der Helfer aus der Hardware des MacBooks einen Hardware-Key. Er verbindet den Lizenz-Key mit genau diesem MacBook: Updates sind auf diesem MacBook möglich, auf anderen nicht. Nach einer Neuinstallation von Linux Mint einfach denselben Key wieder eingeben. Ohne Key geht nur noch die Screenshot-Funktion, Eingerichtetes bleibt erhalten.

**Zukunft des Projekts:** Updates gibt es, solange das Projekt genutzt und weitergeführt wird. Es gibt keine Gewähr, dass es weitergeführt wird. Es kann auch eingestellt oder entfernt werden, zum Beispiel aus lizenzrechtlichen Gründen. Deshalb die heruntergeladene Installationsdatei und den Lizenz-Key sichern. Dazu die Datei `lizenz.json` im Ordner `~/.config/esiso-macbook-helfer` sichern: Damit läuft der Helfer nach einer Neuinstallation auf demselben MacBook auch dann, wenn es den Lizenzserver nicht mehr gibt.

**Daten:** Beim Start und etwa täglich gehen an den Lizenzserver von ESISO: Lizenz-Key, Geräte-Kennung (Prüfsumme aus der Seriennummer der SSD oder aus der machine-id), Rechnername, Linux- und Programmversion. Bei einer Anfrage zusätzlich Name, E-Mail und Nachricht.

**Unterstützen:** Wer mag, kann die Arbeit [freiwillig mit PayPal unterstützen](https://www.paypal.com/ncp/payment/W5Z9EHCP4V32Q). Den Key bekommen alle, auch ohne Zahlung.

---

ESISO | ERNST Schadenmanagement & IT Solutions e.U. · [www.esiso.at](https://www.esiso.at)
Not affiliated with Apple. MacBook is a trademark of Apple Inc. · ESISO steht in keiner Verbindung zu Apple.
All rights reserved. Third-party parts remain under their own licenses. · Alle Rechte vorbehalten. Fremde Teile unter ihren eigenen Lizenzen.
