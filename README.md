# SeniorAlert

A very simple alarm app for Android, made for seniors.

Someone who helps (a family member, a carer) sets up the alarms once and locks
the app. After that the only thing anyone can do is switch an alarm ON or OFF.
When an alarm rings, the screen shows one huge **Turn off** button, nothing
else.

English and German. The app follows the phone's language.

[Deutsch weiter unten](#senioralert-deutsch)

## What it does

- **Several alarms.** Each one is just a time and a big OFF | ON switch.
- **Rings once.** An alarm that is ON rings once, at its next time, then
  switches itself OFF. To make it ring again, switch it ON again.
- **Says when it is off.** After turning off, the screen shows **Alarm stopped**
  for 5 seconds and ignores touches, so an extra tap does nothing by accident.
- **Lock with a PIN.** When locked, alarms can only be switched ON and OFF.
  Adding, changing or deleting needs the PIN.
  With the SeniorLauncher home screen installed, there is one lock for the
  whole phone instead: locking the home screen locks the alarms too, and the
  home screen's PIN unlocks them, here or on the home screen.
- **Follows the home screen's touch setting.** If the helper has set
  SeniorLauncher (Settings → Touch) to ignore sliding or very short touches,
  the alarm list ignores them too, and with **Vibrate on touch** it vibrates for
  every press. Turning a ringing alarm off always takes just
  a normal tap.
- **One button to stop.** No snooze, no swiping, no small buttons. Touches in
  the first moment (0.7 seconds) do nothing, so picking the phone up does not
  turn the alarm off by accident; the volume buttons work at once.
- **Stops by itself after 2 minutes**, even if nobody presses anything.

That is all it does, on purpose. No other screens, no settings, no account, no
internet, no ads.

## What you see

<p>
  <img src="docs/pictures/main-locked.png" width="24%" alt="Main screen, locked: alarm times, each with a big OFF | ON switch">
  <img src="docs/pictures/main-unlocked.png" width="24%" alt="Main screen, unlocked: each alarm also has Change time and Delete">
  <img src="docs/pictures/ringing.png" width="24%" alt="Ringing over the lock screen: one huge red Turn off button and the time">
  <img src="docs/pictures/alarm-stopped.png" width="24%" alt="After Turn off: a green screen with a check mark says Alarm stopped for 5 seconds">
</p>

**Main screen.** A list of alarm times. Under each time is a big switch with
two halves, **OFF** and **ON**, each with a bell (crossed out for OFF). The
current choice is filled in: green for ON, dark grey for OFF. To change it,
press the word you want. Unlocked, each alarm also has **Change time** and
**Delete**, and at the bottom there are **Add alarm** (up to 50 alarms) and
**Lock**. Locked,
only the times and the OFF | ON switches are left, plus a small **Hold to unlock**
at the very bottom. It only reacts when held down, so it cannot be opened by a
stray tap. The PIN prompt closes by itself if nothing is typed for 5 seconds.
A big **← Back** button stays at the bottom of the screen and goes to the phone's
home screen, for anyone who does not know the back gesture.

**When an alarm rings.** The phone wakes up, even when it is locked, and shows
the current time and one huge red **Turn off** button. If someone goes to the
home screen while it rings, the alarm screen comes back after a moment. During
a phone call it does not cover the call: it only beeps quietly in the earpiece,
and **Turn off** is in the notification.

## Widget on the home screen

The app has a widget that shows the next alarm on the home screen: a bell, the
time in big digits and **Today** or **Tomorrow** (**No alarm** when none is
ON). Made bigger, it shows all alarms, the next one first, ON ones in green,
each with ON or OFF in words; if not all fit, the last line says how many
more there are. It only shows; a tap anywhere on it opens the app, so the lock
still decides what can be changed.

To add it: touch and hold an empty spot on the home screen, choose
**Widgets**, find **Alarm** and drag it to the home screen. In SeniorLauncher:
**Widgets**, then tap **Alarm**; on the same screen **Small, like an app**, **1 row**,
**2 rows** or **Full page** sets its size.

## It can always be switched off

A ringing alarm can never get stuck, locked or not. Any of these stops it, and
none of them asks for the PIN:

- the big **Turn off** button,
- the phone's volume buttons,
- **Turn off** in the notification,
- the red **Turn off** bar at the top of the app,
- and after 2 minutes it stops by itself.

## Install

1. Download the latest `SeniorAlert-*.apk` from the
   [Releases](https://github.com/SeniorPhoneKit/SeniorAlert/releases) page on the
   phone.
2. Open it. Android asks whether to allow installing from this source; allow it
   once.

Needs Android 8.0 or newer.

## Setting it up (for the helper)

Do this once, while the app is unlocked. The app shows a yellow box for
anything that still needs to be allowed. Tap each box and allow it; **How?
Show the steps** under a box shows the exact taps (for example: tap “Alarm” in
the list, turn on “Allow display over other apps”) with the button to go there:

- **Notifications.** Without them the alarm screen cannot appear.
- **Full-screen alarms** (newer Android versions). Lets the alarm screen show
  over the lock screen.
- **Alarms & reminders** (Android 12). Without it alarms may ring late, and the
  alarm screen has to come up before the sound starts. This box also shows
  while locked.
- **Display over other apps.** Without it, an alarm that rings while the phone
  is in use shows only a small notification at the top instead of the big
  alarm screen, and the volume buttons do not stop it.
- **Battery.** Let the app run without restrictions, so the phone does not stop
  the alarms.

Then:

1. Add the alarms and check that **ON** is filled in green.
2. Test it: add an alarm for one or two minutes from now and wait for it.
3. Make sure the phone's alarm volume is up.
4. Tap **Lock** and choose a PIN (4 to 8 digits). Write the PIN down somewhere
   safe.

## Backup of the alarms

While the app is unlocked, the bottom of the list has **Backup** with two
buttons. **Save settings to a file** saves the alarms (each time, ON or OFF)
to a file you choose, for example in Downloads or on Google Drive.
**Load settings from a file** loads such a file again, after a reset or on a
new phone: after a question it replaces the alarms with the ones from the file,
and the ON ones ring at their next time (never at once). The PIN is not saved.
SeniorLauncher can save and load the settings of every Senior app in one file;
SeniorAlert loads that file too.

## Forgotten PIN

Enter the reset PIN **506614**. It opens the lock whatever PIN was chosen,
in every Senior app, and the alarms stay.

## Automation (Trigly, Tasker, …)

Automation apps can control the alarms with broadcasts. Send mode: **broadcast**,
package `app.phueber.senioralert`. All extras are text. Times are 24-hour
`HH:MM` (`7:30` works too). An alarm is named by `time` (every alarm at that
time) or by `id`. Each command does exactly what the same tap in the app does,
also while the app is locked. Malformed commands are ignored.

| Action (`app.phueber.senioralert.action.…`) | Extras | What it does |
| --- | --- | --- |
| `ALARM_ON` | `time` or `id` | Switches the alarm ON, armed for its next time. |
| `ALARM_OFF` | `time` or `id` | Switches the alarm OFF. |
| `ALARM_SET` | `time`, optional `state` (`on`/`off`, default `on`) | Switches the alarm at that time ON (or OFF); adds one if there is none, so there are never two. At most 50 alarms: when there are 50, nothing is added. |
| `ALARM_DELETE` | `time` or `id` | Deletes the alarm. |
| `STOP` | – | Stops a ringing alarm, like **Turn off**. |
| `LOCK` | `pin` (4–8 digits) | Locks with this PIN. With SeniorLauncher installed it does nothing; lock the home screen instead. |
| `UNLOCK` | `pin` | Unlocks with the PIN (or the reset PIN), like **Hold to unlock**. |

Example in Trigly: action *Fire intent*, send mode *Broadcast*, action
`app.phueber.senioralert.action.ALARM_SET`, package `app.phueber.senioralert`,
extra `time` = `07:30`. This makes sure a 07:30 alarm is ON.

The backup has no command: saving and loading go through the file picker,
where the helper chooses the file, and loading replaces the alarms only after
a question.

## Privacy

The app has no internet access at all (it does not even ask for it), no
account, no tracking and no ads. Alarms are stored only on the phone.

## Contributing and licence

Building, technical details and how to help: [CONTRIBUTING.md](CONTRIBUTING.md)
and [ARCHITECTURE.md](ARCHITECTURE.md). Licensed under the
[Apache License 2.0](LICENSE).

---

# SeniorAlert (Deutsch)

Ein ganz einfacher Wecker für Android, gemacht für Senioren.

Eine helfende Person (Familie, Pflege) richtet die Wecker einmal ein und sperrt
die App. Danach kann man nur noch Wecker AN- oder AUSschalten. Wenn ein Wecker
klingelt, zeigt der Bildschirm einen riesigen Knopf **Ausschalten**, sonst
nichts.

Deutsch und Englisch. Die App folgt der Sprache des Telefons.

## Was die App kann

- **Mehrere Wecker.** Jeder ist nur eine Uhrzeit und ein großer AUS | AN-Schalter.
- **Klingelt einmal.** Ein eingeschalteter Wecker klingelt einmal zur nächsten
  passenden Uhrzeit und schaltet sich dann selbst AUS. Damit er wieder
  klingelt, schaltet man ihn wieder AN.
- **Sagt, wenn er aus ist.** Nach dem Ausschalten steht 5 Sekunden lang
  **Wecker gestoppt** da, und Berührungen bewirken nichts. So löst ein Tipp zu
  viel nichts aus.
- **Sperre mit PIN.** Gesperrt kann man Wecker nur AN- und AUSschalten.
  Hinzufügen, Ändern und Löschen brauchen die PIN.
  Ist die Startseite SeniorLauncher installiert, gibt es stattdessen eine Sperre
  für das ganze Telefon: Wird die Startseite gesperrt, sind auch die Wecker
  gesperrt, und die PIN der Startseite entsperrt sie, hier oder auf der
  Startseite.
- **Richtet sich nach der Einstellung „Berühren“ der Startseite.** Ist
  SeniorLauncher (Einstellungen → Berühren) so eingestellt, dass streifende
  oder sehr kurze Berührungen nichts bewirken, gilt das auch in der
  Weckerliste, ebenso **Bei Berührung vibrieren**. Einen klingelnden Wecker schaltet immer ein normales Tippen aus.
- **Ein Knopf zum Ausschalten.** Kein Schlummern, kein Wischen, keine kleinen
  Knöpfe. Berührungen im ersten Moment (0,7 Sekunden) bewirken nichts, damit
  man den Wecker nicht versehentlich ausschaltet, wenn man das Telefon in die
  Hand nimmt; die Lautstärketasten wirken sofort.
- **Hört nach 2 Minuten von selbst auf**, auch wenn niemand etwas drückt.

Mehr kann die App absichtlich nicht. Keine weiteren Seiten, keine
Einstellungen, kein Konto, kein Internet, keine Werbung.

## Was man sieht

Bilder siehe [oben](#what-you-see) (englische Ansicht; auf einem deutschen
Telefon steht dort AN, AUS, Ausschalten).

**Hauptseite.** Eine Liste mit Weckzeiten. Unter jeder Zeit ein großer
Schalter mit zwei Hälften, **AUS** und **AN**, jeweils mit einer Glocke
(durchgestrichen bei AUS). Die aktuelle Wahl ist ausgefüllt: grün für AN,
dunkelgrau für AUS. Zum Ändern drückt man das Wort, das man möchte. Entsperrt hat jeder Wecker zusätzlich
**Zeit ändern** und **Löschen**, unten stehen **Wecker hinzufügen** (bis zu
50 Wecker) und **Sperren**. Gesperrt bleiben nur die Zeiten und die AUS | AN-Schalter, ganz unten
ein kleines **Zum Entsperren gedrückt halten**. Es reagiert nur, wenn man es
gedrückt hält, also nicht auf versehentliches Antippen. Die PIN-Abfrage
schließt sich von selbst, wenn 5 Sekunden lang nichts eingegeben wird.
Ganz unten bleibt immer ein großer Knopf **← Zurück**. Er führt zum
Startbildschirm des Telefons, für alle, die die Zurück-Geste nicht kennen.

**Wenn ein Wecker klingelt.** Das Telefon wacht auf, auch wenn es gesperrt
ist, und zeigt die Uhrzeit und einen riesigen roten Knopf **Ausschalten**.
Geht jemand zum Startbildschirm, während er klingelt, kommt der
Wecker-Bildschirm nach einem Moment zurück. Während eines Telefonats verdeckt
er das Gespräch nicht: Er piept nur leise im Hörer, und **Ausschalten** steht in
der Benachrichtigung.

## Widget auf dem Startbildschirm

Die App hat ein Widget, das den nächsten Wecker auf dem Startbildschirm zeigt:
eine Glocke, die Uhrzeit in großen Ziffern und **Heute** oder **Morgen**
(**Kein Wecker**, wenn keiner an ist). Größer gezogen zeigt es alle Wecker, den
nächsten zuerst, eingeschaltete grün, jeweils mit AN oder AUS in Worten; passen nicht
alle hin, sagt die letzte Zeile, wie viele es noch gibt. Es zeigt nur an;
Antippen irgendwo darauf öffnet die App, damit weiter die Sperre bestimmt, was
geändert werden kann.

Hinzufügen: auf eine freie Stelle des Startbildschirms lange drücken,
**Widgets** wählen, **Wecker** suchen und auf den Startbildschirm ziehen. In
SeniorLauncher: **Widgets**, dann **Wecker** antippen; dort stellt **Klein, wie eine App**,
**1 Zeile**, **2 Zeilen** oder **Ganze Seite** die Größe ein.

## Ausschalten geht immer

Ein klingelnder Wecker kann nie hängen bleiben, gesperrt oder nicht. Jedes
davon schaltet ihn aus, und nichts davon fragt nach der PIN:

- der große Knopf **Ausschalten**,
- die Lautstärketasten des Telefons,
- **Ausschalten** in der Benachrichtigung,
- der rote Balken **Ausschalten** oben in der App,
- und nach 2 Minuten hört er von selbst auf.

## Installieren

1. Die neueste `SeniorAlert-*.apk` auf dem Telefon von der Seite
   [Releases](https://github.com/SeniorPhoneKit/SeniorAlert/releases)
   herunterladen.
2. Öffnen. Android fragt, ob Installationen aus dieser Quelle erlaubt sind;
   einmal erlauben.

Braucht Android 8.0 oder neuer.

## Einrichten (für die helfende Person)

Einmal erledigen, solange die App entsperrt ist. Die App zeigt einen gelben
Kasten für alles, was noch erlaubt werden muss. Jeden Kasten antippen und
erlauben; **Wie? Schritte zeigen** unter einem Kasten zeigt die genauen
Schritte (zum Beispiel: in der Liste auf „Wecker“ tippen, „Einblendung über
anderen Apps zulassen“ einschalten) mit der Taste, die dorthin führt:

- **Benachrichtigungen.** Ohne sie kann der Wecker-Bildschirm nicht
  erscheinen.
- **Vollbild-Wecker** (neuere Android-Versionen). Damit erscheint der Wecker
  über dem Sperrbildschirm.
- **Wecker und Erinnerungen** (Android 12). Ohne das klingeln Wecker eventuell
  zu spät, und der Wecker-Bildschirm muss erscheinen, bevor der Ton beginnt.
  Dieser Kasten erscheint auch gesperrt.
- **Über anderen Apps einblenden.** Ohne das zeigt ein Wecker, der klingelt,
  während das Telefon benutzt wird, nur eine kleine Benachrichtigung oben statt
  des großen Wecker-Bildschirms, und die Lautstärketasten schalten ihn nicht aus.
- **Akku.** Die App ohne Einschränkungen laufen lassen, damit das Telefon die
  Wecker nicht stoppt.

Danach:

1. Die Wecker anlegen und prüfen, dass **AN** grün ausgefüllt ist.
2. Testen: einen Wecker für in ein, zwei Minuten anlegen und abwarten.
3. Prüfen, dass die Wecker-Lautstärke des Telefons hoch ist.
4. **Sperren** antippen und eine PIN wählen (4 bis 8 Ziffern). Die PIN an
   einem sicheren Ort notieren.

## Sicherung der Wecker

Solange die App entsperrt ist, steht unten in der Liste **Sicherung** mit zwei
Knöpfen. **Einstellungen in eine Datei speichern** speichert die Wecker (jede
Uhrzeit, AN oder AUS) in einer Datei, die Sie wählen, zum Beispiel unter
Downloads oder in Google Drive. **Einstellungen aus einer Datei laden** lädt
eine solche Datei wieder, nach einem Zurücksetzen oder auf einem neuen
Telefon: Nach einer Rückfrage ersetzt sie die Wecker durch die aus der Datei,
und die eingeschalteten klingeln zu ihrer nächsten Uhrzeit (nie sofort). Die
PIN wird nicht gespeichert. SeniorLauncher kann die Einstellungen aller
Senior-Apps in einer Datei speichern und laden; auch diese Datei lädt
SeniorAlert.

## PIN vergessen

Die Reset-PIN **506614** eingeben. Sie öffnet die Sperre unabhängig von der
gewählten PIN, in jeder Senior-App, und die Wecker bleiben.

## Automatisierung (Trigly, Tasker, …)

Automatisierungs-Apps können die Wecker per Broadcast steuern. Sendeart:
**Broadcast**, Paket `app.phueber.senioralert`. Alle Extras sind Text. Uhrzeiten
im 24-Stunden-Format `HH:MM` (`7:30` geht auch). Ein Wecker wird über `time`
(alle Wecker zu dieser Uhrzeit) oder `id` bestimmt. Jeder Befehl tut genau das,
was derselbe Tipp in der App tut, auch wenn die App gesperrt ist. Fehlerhafte
Befehle werden ignoriert.

| Aktion (`app.phueber.senioralert.action.…`) | Extras | Was passiert |
| --- | --- | --- |
| `ALARM_ON` | `time` oder `id` | Schaltet den Wecker AN, für seine nächste Uhrzeit. |
| `ALARM_OFF` | `time` oder `id` | Schaltet den Wecker AUS. |
| `ALARM_SET` | `time`, optional `state` (`on`/`off`, Standard `on`) | Schaltet den Wecker zu dieser Uhrzeit AN (oder AUS); gibt es keinen, wird einer angelegt, also nie zwei. Höchstens 50 Wecker: Gibt es schon 50, wird keiner angelegt. |
| `ALARM_DELETE` | `time` oder `id` | Löscht den Wecker. |
| `STOP` | – | Stoppt einen klingelnden Wecker, wie **Ausschalten**. |
| `LOCK` | `pin` (4–8 Ziffern) | Sperrt mit dieser PIN. Ist SeniorLauncher installiert, passiert nichts; dann die Startseite sperren. |
| `UNLOCK` | `pin` | Entsperrt mit der PIN (oder der Reset-PIN), wie **Zum Entsperren gedrückt halten**. |

Beispiel in Trigly: Aktion *Intent senden*, Sendeart *Broadcast*, Aktion
`app.phueber.senioralert.action.ALARM_SET`, Paket `app.phueber.senioralert`,
Extra `time` = `07:30`. Damit ist ein Wecker um 07:30 sicher AN.

Für die Sicherung gibt es keinen Befehl: Speichern und Laden laufen über die
Dateiauswahl, in der die helfende Person die Datei wählt, und Laden ersetzt die
Wecker erst nach einer Rückfrage.

## Datenschutz

Die App hat keinerlei Internetzugang (sie fragt nicht einmal danach), kein
Konto, kein Tracking und keine Werbung. Die Wecker werden nur auf dem Telefon
gespeichert.
