# Boz Family Photos

A small Mac app that backs up the photos you choose to the Boz family archive.

It only sends what you put in **one Photos album, called Boz Family Archive Sync.** Nothing else in your Photos library is touched.

[**Download the latest version**](https://github.com/AIRSHP/boz-family-photos/releases/latest/download/Boz-Family-Photos.zip) · Needs macOS 13 (Ventura) or newer, on any Mac.

---

## Install (about 5 minutes, once)

You need the two-part key Dustin gives you (a **key ID** and an **application key**). Keep it private.

1. **Download** the app with the link above. Open your Downloads folder and double-click **Boz-Family-Photos.zip**.
2. **Drag** **Boz Family Photos** into your **Applications** folder.
3. **Open it** from Applications. Your Mac says it can't check the app. Click **Done**.
4. **Allow it once:** open **System Settings → Privacy & Security**, scroll down to the line about Boz Family Photos, and click **Open Anyway**. Enter your Mac password, then click **Open**.
5. **Set Up** opens by itself:
   - **This Mac belongs to:** pick your name.
   - **Photos album:** leave it as **Boz Family Archive Sync**.
   - **B2 key ID** and **B2 application key:** paste the two parts from Dustin.
   - Click **Check and Save**. You should see **Ready**.
6. **Make the album:** open **Photos**, choose **File → New Album**, and name it exactly **Boz Family Archive Sync**.
7. Click the **photo icon** in the menu bar at the top of the screen and choose **Sync Now**. When your Mac asks about Photos, choose **Allow Full Access**.
8. In the same menu, turn on **Open at Login** so it keeps running after a restart.

That's it. You only do this once. Updates install themselves.

---

## Everyday use

**To back up a photo or video, add it to the Boz Family Archive Sync album.** That's the only step.

- In Photos, select photos, then right-click → **Add to → Boz Family Archive Sync**.
- On your iPhone this works too, if iCloud Photos is on and your Mac uses the same Apple Account. Add the photo to Boz Family Archive Sync on the phone, and your Mac picks it up.
- The app checks the album every 3 hours, when your Mac wakes up, and whenever you choose **Sync Now**. Your Mac has to be on and the app running (look for the photo icon in the menu bar).
- The first sync of a big album can take a while. It's fine to keep using your Mac.

**What gets saved:** each photo or video as it looks in Photos today. If you edited it, the edited version is saved. If you edit it again later, the new version is saved too, next to the old one.

**Removing is safe:** taking a photo out of the album, or deleting it from Photos, does **not** delete it from the family archive.

### Photo frames

If Dustin set you up as a contributor to a family photo frame, there's one more album to make:

1. In Photos, choose **File → New Album** and give it the frame's album name exactly. For Evan & Christie's frame that's **Boz Frame - Evan & Christie**.
2. Add any photo you want on the frame to that album, on your Mac or your iPhone.

The app checks frame albums every 15 minutes (your Mac has to be on). Removing a photo from the album takes it off the frame. Frame copies are small and carry no location, and they don't go into the family archive unless the photo is also in Boz Family Archive Sync.

---

## The menu

Click the photo icon in the menu bar:

| You see | Means |
|---|---|
| **Last sync 3:10 PM: 120 of 120 safe in B2** | Everything in the album is backed up. |
| **Syncing 12 of 40…** | Working on it. |
| **2 items failed (see Show Log)** | Usually a slow iCloud download or a network drop. Choose **Sync Now** later. |
| **Last try … failed** + a reason | See *Something's wrong* below. |
| **Version 0.2.0** | The version you have. |

The menu also has **Preview (no upload)**, which shows what would be sent without sending anything, plus **User Guide** (this page), **Check for Updates**, **Set Up…** and **Quit**.

---

## Names from your Photos (optional, once in a while)

Photos already knows who is in many of your pictures. You can share those names with the family archive, so a search for a person finds the old photos that are also in your library. Only names, capture times and a small fingerprint of each picture are shared, never the photos themselves, and only to your own family folder.

**One-time setup** (about 5 minutes), in the **Terminal** app (Applications → Utilities → Terminal). Terminal needs Full Disk Access to read your Photos library: System Settings → Privacy & Security → Full Disk Access → turn on Terminal. Use the Terminal app itself; terminals inside other apps are refused.

1. Install the tools. Paste this, press Return, and wait for it to finish:
   `curl -LsSf https://astral.sh/uv/install.sh | sh`
2. Close Terminal, open it again, then paste:
   `uv tool install osxphotos --with ImageHash==4.3.2`
3. Download the names script:
   `curl -fsSL https://raw.githubusercontent.com/AIRSHP/boz-family-photos/main/people_export.py -o ~/people_export.py`

**Each time you want to share names** (after naming more people in Photos, for example), paste this, with your own first name in place of `evan`:

`osxphotos run ~/people_export.py --person evan --out ~/Library/Application\ Support/Boz\ Family\ Photos/people-export.json`

It takes a minute or two and prints how many named photos it found. It only reads your library and changes nothing in Photos. The app uploads the file at its next sync. Choose **Sync Now** to send it right away.

**If it goes wrong:** "Operation not permitted" means Terminal doesn't have Full Disk Access yet (see above), or you're in a terminal inside another app. "command not found: osxphotos" means step 2 didn't finish; close and reopen Terminal and run it again.

## Updates

Updates install themselves. The app checks a couple of minutes after it starts, and then every 6 hours. It waits until a sync finishes, then restarts on the new version. You don't need to do anything, and your settings, key and Photos access carry over.

Before installing, the app checks that each update is signed with the family's own certificate. An update from anyone else is refused.

To check right away, choose **Check for Updates**.

---

## Something's wrong

| Message | What to do |
|---|---|
| **No album named "Boz Family Archive Sync"** | In Photos, make (or rename) an album to exactly **Boz Family Archive Sync**. |
| **2 albums are named "Boz Family Archive Sync"** | Rename the extra one. |
| **Photos access is limited / not granted** | **System Settings → Privacy & Security → Photos → Boz Family Photos → Full Access**. |
| **This B2 key can't be used** | The key is wrong or for someone else. Ask Dustin, then use **Set Up…** again. |
| **Open at Login could not be changed** | Move the app into **Applications**, open it from there, and try again. |
| **The app is running from a temporary location** | Move it into **Applications** and open it from there. |
| A box asks about **"Boz Family Photos B2 key"** | Enter your Mac password and click **Always Allow**. |
| No photo icon in the menu bar | Open **Boz Family Photos** from Applications. |

Still stuck? Choose **Show Log** and send Dustin a screenshot of the last few lines. The log never contains your key.

---

## What's new

### 0.3.0 (2026-12-25)
- **Photo frames.** If you're a contributor to a family photo frame, the app also watches that frame's album (for Evan & Christie's frame: **Boz Frame - Evan & Christie**). Make the album in Photos once, then add photos to it, from your Mac or your iPhone. They show up on the frame within about 15 minutes. Take a photo out of the album and it leaves the frame.
- Frame copies are small (1600 pixels) and carry no location or other photo details. The full photo is only archived if it's also in Boz Family Archive Sync.
- The menu shows each frame's album and how many photos are on it.

### 0.2.2 (2026-11-11)
- The app now also uploads the names file from **Names from your Photos**, if you made one, to your own family folder. Nothing changes if you don't use it.

### 0.2.1 (2026-11-10)
- The album is now called **Boz Family Archive Sync**, a name you won't use by accident. If you set up with the old name, Family Archive, just rename that album in Photos to Boz Family Archive Sync. The app switches over by itself, and nothing gets uploaded twice.

### 0.2.0 (2026-11-10)
- Updates now install themselves, and the app checks each one is signed by the family before installing it.
- New **User Guide** and **Check for Updates** items in the menu, and the version shows in the menu.
- Signed with the family certificate, so Photos access and your saved key carry over to new versions.

### 0.1.0 (2026-11-09)
- First version: backs up the Family Archive album to your own folder in the family archive. Nothing is ever deleted from the archive.
