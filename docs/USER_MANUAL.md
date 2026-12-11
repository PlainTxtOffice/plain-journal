---
last_updated: 2026-12-11
version: 1.1.0
product_versions:
  windows: "0.1.0"
  ios: "1.1.0"
  android: "1.1.0"
---

# PlainTextJournal User Manual

PlainTextJournal saves your writing as ordinary UTF-8 text files in a folder you
choose, one file for each day. You can open those files on any device or in
any text editor, with or without the app.

This manual has a part for each platform:

- [iPhone and iPad](#iphone-and-ipad), version 1.1.0
- [Android](#android), version 1.1.0
- [Windows](#windows), version 0.1.0

The apps differ where the platforms do, and Windows is an earlier version: it
asks **What did you learn today?** and **What did you fail at today?** and has
no templates yet. PlainTextJournal for iPhone and iPad still shows entries
written with those two questions under them.

## iPhone and iPad

### First-time setup (iPhone and iPad)

You can keep your journal in any folder the Files app shows:

- **iCloud Drive**: syncs to your other Apple devices.
- **On My iPhone** (On My iPad): stays on this device only. A folder inside
  **On My iPhone › PlainTextJournal** is deleted if you delete the app, so
  choose or create your folder elsewhere in On My iPhone, or keep a copy.
- **Dropbox** or another service: syncs wherever that service does. Set it up
  first as described below.

#### Turn on Dropbox in Files (one time, Dropbox only) (iPhone and iPad)

PlainTextJournal reaches Dropbox through the iPhone's Files app.

1. Install the Dropbox app and sign in.
1. Open the **Files** app, tap **Browse**, then **⋯ › Edit**.
1. Turn on **Dropbox** under Locations and tap **Done**.

#### Choose your journal folder (iPhone and iPad)

1. Open PlainTextJournal and tap **Choose journal folder**.
1. Go to the place you want, for example **Dropbox › documents**,
   **iCloud Drive**, or **On My iPhone**.
1. If there's no **journal** folder yet, create one (the folder-with-plus icon,
   or long-press empty space › **New Folder**) and name it `journal`.
1. Open **journal** and tap **Open**.

If you tap the **pencil** button, or
**⋯ › Write for another day**, before a folder is chosen, a message says there
is no journal folder yet. Tap **Choose journal folder** there, and your entry
opens once you have chosen one.

If you already have templates on this device and choose a folder that has
templates from another device, the two sets are joined, as long as
**Keep templates in journal folder** is on (it is at first). Where both have a
template with the same name, the folder's one is kept.

The app remembers this folder. You won't be asked again unless the folder is
moved, renamed, or deleted.

To use a different folder later, tap the **gear** button in the top-right corner
to open **Settings**, and tap **Change journal folder**. Files in the old folder
stay where they are.

### Writing an entry (iPhone and iPad)

1. Tap today's card at the top of the list, or the **pencil** button in the
   top-right corner.

1. Fill in the form:

   | Field | Required? |
   | --- | --- |
   | What happened today? | Optional |
   | What's on your mind? | Optional |
   | Notes | **Required** |

   These are the questions of the built-in **Daily journal** template. To ask
   your own questions, see [Templates](#templates-iphone-and-ipad).

1. Tap **Save**. It stays greyed out until Notes has text.

To leave without saving, tap **Cancel** and confirm **Discard entry**.

If you switch to another app before saving and iOS closes PlainTextJournal in
the background, the entry is not lost. The next time you open the app, the form
opens again with what you had written, including the template you were using. On
iPad, each window keeps its own unsaved entry, and an unsaved entry only ever
opens in one window at a time.

#### Templates (iPhone and iPad)

A template is the list of optional questions an entry asks before **Notes**.
Every template ends with Notes, which is always required.

To choose the template new entries start from, tap **⋯ › Templates** and tap a
template. The checkmark shows the one in use. **Daily journal** is built in and
can't be changed.

To make your own:

1. Tap **⋯ › Templates › New template**.
1. Give it a name.
1. Tap **Add question** for each question you want, in the order they should be
   asked. A template with no questions is a plain Notes page.
1. Tap **Save**.

To change one of your templates, tap the **pencil** beside it. To remove a
question, swipe left on it. To delete a template, swipe left on it in the list,
or open it and tap **Delete template**. Entries already written with it stay as
they are.

Once you have a template of your own, the entry form shows a **Template** row
under **Day**, so you can pick a different template for just that entry. What
you have already typed is kept.

**Keep templates in journal folder** is on at first. Your templates are always
saved on the device; with this on they are also saved as `journal-templates.txt`
in your journal folder, so your other devices running PlainTextJournal for
iPhone or iPad show the same templates. Turn it off to keep them on this device
only; the file in the folder is then left as it is. If `journal-templates.txt`
can't be read (for example, it was saved in another text encoding), the app
tells you and never replaces it; your templates on this device stay as they are
and are joined with the folder's once the file can be read again.

Entries written before templates were added, with **What did you learn today?**
and **What did you fail at today?**, are still shown under those questions.

#### Writing more than once a day (iPhone and iPad)

Tap today's card again (it now says **Add another entry**). The new entry is
added **below** what's already in today's file; nothing you wrote earlier is
changed.

#### Writing for a past day (iPhone and iPad)

Tap **⋯ › Write for another day**, pick a date, and tap **Open**. The entry is
added to that day's file, or the file is created if that day doesn't have one
yet.

You can also change the **Day** at the top of the entry form before you tap
**Save**.

#### Writing after midnight (iPhone and iPad)

By default, a new journal day doesn't begin until **4 AM**. If you write at 1
AM, today's card and the entry form still show the previous day, and the entry
is saved to that day's file. The form shows a note when this happens, and you
can change the **Day** at the top if you meant the new calendar date.

To change when a new day begins, tap the **gear** button, then
**New day starts at**, and choose Midnight through 6 AM. Choose **Midnight** to
have entries always go to the calendar date.

### Reading your journal (iPhone and iPad)

- The main list shows each day, newest first, grouped by month. Each row shows a
  preview of the latest entry, how many entries the day has, and its word count.
- Tap a day to read all of its entries in order. From there you can:
  - tap **+** to add another entry to that day
  - tap **⋯ › Share** to send the day's text elsewhere
  - tap **⋯ › Delete** to delete that day's file
- At the top you'll see how many days you've written, your current
  **day streak**, and your total words. The streak counts consecutive days
  ending today; it isn't broken until today ends without an entry. "Today"
  follows the **New day starts at** setting.

#### Searching (iPhone and iPad)

Tap the **Search entries** field, at the bottom of the screen on iPhone and at
the top right on iPad. Search looks through your answers (not the question
headings) and also matches dates such as "October" or "Friday".

#### Refreshing (iPhone and iPad)

If you edit a file somewhere else, such as on your computer in Dropbox, pull
down on the list to refresh. The app also refreshes whenever you switch back to
it.

### Deleting (iPhone and iPad)

Swipe left on a day and tap **Delete**, or use **⋯ › Delete** inside a day. This
deletes the whole `YYYY-MM-DD.txt` file from your journal folder, including
every entry in it. Deleting a day also
deletes its numbered copies, such as `2026-10-16_1.txt`, and the confirmation
says so. Dropbox usually keeps deleted files for a while, so you may be able to
restore one from dropbox.com.

### What the files look like (iPhone and iPad)

Each day is one file named after its date, for example `2026-10-16.txt`:

```text
What happened today?
Finished the hallway bookshelf.

What's on your mind?
Whether to stain it or leave it plain.

Notes:
Long walk by the river after work.

Notes:
Evening: finished the chapter.
```

- Only the questions you answered are written.
- Each new entry is added after a blank line.
- A question is written as its own line above the answer. The app recognizes the
  questions of the built-in template, of your own templates, and the two
  questions used before templates were added.
- You can edit these files yourself. Text without any headings shows up in the
  app as Notes. So does a question the app doesn't know, for example one from a
  template that exists only on another device.
- A numbered copy beside a day's file,
  such as `2026-10-16_1.txt`, is read as part of that day. Sync apps and other
  devices sometimes leave one when two devices change the same file, and you can
  make one yourself. Its entries show after those of the day's own file, `_1`
  before `_2`, and count toward the day's entries and words, the streak and
  search. The app never writes to a numbered copy: new entries still go to
  `2026-10-16.txt`.
- Other files in the folder (anything not named like `2026-10-16.txt`, or like
  `2026-10-16_1.txt`) are ignored and never touched, except
  `journal-templates.txt`.

`journal-templates.txt` holds your templates when
**Keep templates in journal folder** is on:

```text
Template: Morning pages
What am I grateful for?
What would make today great?

Template: Work log
What did I finish?
```

### Troubleshooting (iPhone and iPad)

| Problem | What to do |
| --- | --- |
| Dropbox isn't listed when choosing a folder | Turn it on in the Files app (see setup above) and make sure the Dropbox app is signed in. |
| "Your journal folder could not be reopened" | The folder was moved, renamed, or deleted. Tap the **gear** button, then **Change journal folder**, and choose it again. |
| "Could not save this entry" | Your text stays in the form. Check that you're online (Dropbox may need to download the day's file first), then tap **Save** again. |
| "Some files could not be read" | Those files aren't plain UTF-8 text. They're left untouched; open them in a text editor and re-save them as UTF-8. |
| A change made on your computer isn't showing | Pull down on the list to refresh. Dropbox can take a moment to sync. |

### Sending feedback (iPhone and iPad)

Tap **Send Feedback** at the bottom of the main screen to report a bug or
request a feature. The same screen opens from **Settings › Send Feedback** and
from **Settings › About › Send Feedback**.

- **Report a Bug** and **Request a Feature** open a draft email to
  <feedback@plaintxtoffice.com> in your email app. The draft includes the app
  version, iOS version and device model. Your journal entries, file names and
  journal folder are never added.
- **Use the Web Form** opens the Plain Text Office feedback form in your
  browser, for when no email app is set up.
- **Privacy Policy** opens PlainTextJournal's privacy policy in your browser.

Nothing is sent until you send it yourself.

### Settings and About (iPhone and iPad)

Tap the **gear** button in the top-right corner of the main screen to open
**Settings**. It shows your journal folder with **Change journal folder**, the
**New day starts at** choice, **Send Feedback**, and **About**.

**About** shows the app's version and build number, and opens the app's
**Website**, **Privacy Policy**, **Terms of Service** and **User Manual** in
your browser.

## Android

### First-time setup (Android)

1. Open PlainTextJournal and tap **Choose journal folder**.
1. In the folder picker, open the folder for your journal, such as
   **Documents**, then open or create a **journal** folder inside it.
1. Tap **Use this folder**, then **Allow**.

If you tap **Write today**, or **⋮ › Write for another day**, before a folder is
chosen, a message says there is no journal folder yet. Tap
**Choose journal folder** there, and your entry opens once you have chosen one.

The app remembers this folder. To use a different folder later, tap the
**Settings** button (the gear) in the top-right corner and choose
**Change Journal Folder**. Files in the old
folder stay where they are.

A folder that belongs to a cloud app can be chosen only if that app offers its
folders to the Android folder picker. No account is needed.

If you already have templates on this device and choose a folder that has
templates from another device, the two sets are joined, as long as **Keep
templates in journal folder** is on (it is at first). Where both have a
template with the same name, the folder's one is kept.

### Writing an entry (Android)

1. Tap today's card, or **Write today** at the bottom of the screen.

1. Fill in the form:

   | Field | Required? |
   | --- | --- |
   | What happened today? | Optional |
   | What's on your mind? | Optional |
   | Notes | **Required** |

   These are the questions of the built-in **Daily journal** template. To ask
   your own questions, see [Templates](#templates-android).

1. Tap **Save**. It stays greyed out until Notes has text.

To leave without saving, tap **X** and confirm **Discard entry**.

If you switch to another app before saving and Android closes PlainTextJournal
in the background, the entry is not lost. The next time you open the app, the
form opens again with what you had written, including the template you were
using.

#### Templates (Android)

A template is the list of optional questions an entry asks before **Notes**.
Every template ends with Notes, which is always required.

To choose the template new entries start from, tap **⋮ › Templates** and tap a
template. **Daily journal** is built in and can't be changed.

To make your own:

1. Tap **⋮ › Templates › New template**.
1. Give it a name.
1. Tap **Add question** for each question, in the order they should be asked.
   Use the arrows to reorder them. A template with no questions is a plain
   Notes page.
1. Tap **Save**.

To change one of your templates, tap the **pencil** beside it. To delete it,
open it and tap **Delete template**. Entries already written with it stay as
they are.

Once you have a template of your own, the entry form shows a **Template** row
under **Day**, so you can pick a different template for just that entry. What
you have already typed is kept.

**Keep templates in journal folder** is on at first. Your templates are always
saved on the device; with this on they are also saved as `journal-templates.txt`
in your journal folder, so your other devices running PlainTextJournal show the
same templates. Turn it off to keep them on this device only; the file in the
folder is then left as it is. If `journal-templates.txt` can't be read (for
example, it was saved in another text encoding, or is not downloaded to this
device yet), the app tells you and never replaces it; your templates on this
device stay as they are and are joined with the folder's once the file can be
read again.

#### Writing more than once a day (Android)

Tap today's card again (it now says **Add another entry**). The new entry is
added **below** what's already in today's file; nothing you wrote earlier is
changed.

#### Writing for a past day (Android)

Tap **⋮ › Write for another day**, pick a date, and tap **Open**. You can also
tap **Day** at the top of the entry form to change the day before you save.
Future dates can't be chosen.

#### Writing after midnight (Android)

By default, a new journal day doesn't begin until **4 AM**. If you write at
1 AM, the entry is saved to the previous day, and the form says so. To change
when a new day begins, tap **Settings › New Day Starts At** and choose Midnight
through 6 AM.

### Reading your journal (Android)

- The main list shows each day, newest first, grouped by month, with a
  preview of the latest entry, how many entries the day has, and its word
  count.
- Tap a day to read all of its entries in order. From there you can tap
  **+** to add another entry, the **share** button to send the day's text
  elsewhere, or **⋮ › Delete** to delete that day's file.
- At the top you'll see how many days you've written, your current **day
  streak**, and your total words. The streak isn't broken until today ends
  without an entry.

#### Searching (Android)

Tap the **search** button. Search looks through your answers (not the question
headings) and date names such as "October" or "Friday". It ignores case and
accents, so "cafe" finds "café".

#### Refreshing (Android)

Pull down on the list to pick up changes made elsewhere. The app also
refreshes whenever you switch back to it.

### Deleting (Android)

Long-press a day in the list and confirm, or use **⋮ › Delete** inside a day.
This deletes the whole `YYYY-MM-DD.txt` file from your journal folder,
including every entry in it.

### What the files look like (Android)

The files are the same as those written by PlainTextJournal for iPhone and iPad:

```text
What happened today?
Finished the hallway bookshelf.

Notes:
Long walk by the river after work.

Notes:
Evening: finished the chapter.
```

- Only the questions you answered are written.
- Each new entry is added after a blank line. Earlier text is never
  rewritten.
- Other files in the folder are ignored and never touched, except
  `journal-templates.txt`.

### Troubleshooting (Android)

| Problem | What to do |
| --- | --- |
| "Your journal folder could not be reopened" | The folder was moved, deleted, or access was removed. Tap **Settings › Change Journal Folder** and choose it again. |
| "Could not save this entry" | Your text stays in the form and the day's file is unchanged. If the folder belongs to a cloud app, check that you're online, then tap **Save** again. |
| "Some files could not be read" | Those files are not UTF-8 text, or are not downloaded to this device yet. They're left untouched. |
| A change made elsewhere isn't showing | Pull down on the list to refresh. |

### Sending feedback (Android)

**Send Feedback** is in three places: the **Send Feedback** button at the end
of the home screen, the **Send Feedback** row in Settings, and the **Send
Feedback** row in About. The **⋮** menu on the home screen also has it.

- **Report a Bug** and **Request a Feature** open a draft email to
  <feedback@plaintxtoffice.com> in your email app. The draft includes the app
  version, Android version and device model. Your journal entries, file names
  and journal folder are never added.
- **Use the Web Form** opens the Plain Text Office feedback form in your
  browser. No email app is needed.
- **Privacy Policy** opens the PlainTextJournal privacy policy in your
  browser.

Nothing is sent until you send it yourself.

### Settings and About (Android)

Tap the **Settings** button (the gear) at the top of the home screen. Settings
holds:

- **Change Journal Folder**, which shows the folder in use.
- **New Day Starts At**, which sets when a new journal day begins.
- **Send Feedback**.
- **About**, the last row.

**About** shows the app icon, the app name, and the version and build number.
Below them are links to the PlainTextJournal **Website**, **Privacy Policy**,
**Terms of Service** and **User Manual**, then **Send Feedback**.

## Windows

### First-time setup (Windows)

1. Install and sign in to Dropbox for Windows if you want the journal to sync
   with Dropbox.
1. Open PlainTextJournal.
1. Select **Choose journal folder**.
1. Open your desired folder, such as `Dropbox\documents\journal`, and choose
   **Select Folder**.

The app remembers this folder. To switch folders later, select **Change journal
folder** on the toolbar. Files in the old folder remain unchanged.

### Write an entry (Windows)

1. Select today's card or **Write today** on the toolbar.
1. Complete the form. **What did you learn today?** and **What did you fail at
   today?** are optional. **Notes** is required.
1. Select **Save**.

To write for an earlier date, select **Write for another day**, choose a date,
and select **Open**. Future dates cannot be selected.

Writing more than once on the same day adds each entry below the previous
entries. Earlier text is not replaced.

PlainTextJournal coordinates file access between its running Windows instances
and atomically replaces an updated page. Dropbox and similar desktop clients
expose their synchronized files through the normal Windows filesystem; allow
them to finish synchronizing before editing the same day on another device.

### Read and search (Windows)

The main window groups days by month, newest first. Each row displays the latest
entry preview, number of entries, and word count. Double-click a day or select
it and press Enter to read all entries.

The day window provides these actions:

- **Add entry** writes another entry for that date.
- **Copy text** copies the complete file contents.
- **Open file** opens the page in your default text editor.
- **Delete day** permanently deletes the whole day's file.

Search finds text in your answers and date names such as `October` or `Friday`.
Question headings are not included in answer searches.

The summary above the journal lists total days, the current streak, and total
answer words. A streak remains active until the current day ends without an
entry.

### Refresh external changes (Windows)

Select **Refresh** after changing files in another program. PlainTextJournal
also reloads the selected folder whenever its window becomes active.

### File format (Windows)

Each day uses a file such as `2026-10-16.txt`:

```text
What did you learn today?
How to read a plain text file in Python.

What did you fail at today?
Skipped the gym.

Notes:
Long walk by the river after work.

Notes:
Evening: finished the chapter.
```

Only answered questions are written. Text without recognized headings appears
as Notes. Files that are not named exactly `YYYY-MM-DD.txt` are ignored.

### Troubleshooting (Windows)

| Problem | What to do |
| --- | --- |
| The saved folder cannot be reopened | The folder may have moved or may be temporarily unavailable. Choose it again. |
| An entry cannot be saved | Your text stays in the form. Check folder access and Dropbox synchronization, then retry. |
| Some files could not be read | Those pages are not valid UTF-8 text. They are left unchanged; save them as UTF-8 in a text editor. |
| External changes are not visible | Select **Refresh** and allow Dropbox time to synchronize. |
