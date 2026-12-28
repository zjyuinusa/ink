# Ink User Guide

**English** · [简体中文](./README.zh-CN.md)

**[Open Ink → http://ink.zjyuinusa.fun/](http://ink.zjyuinusa.fun/)**

Use Ink to write Markdown notes, organize attachments, and keep files in sync across your phone and computer.

> If Ink asks you to use HTTPS, [open the secure address](https://ink.zjyuinusa.fun/).

## Write your first note

1. Ink opens in English by default. To change the language, select **English** at the top of the sidebar and choose **简体中文**. On a phone, tap **☰** to open the sidebar first. Your browser remembers the choice.
2. Select **＋ New doc** and enter a title, such as “Packing list”.
3. Choose **Rich text** to add headings, bold text, and lists with the toolbar. Switch to **Markdown** to edit the source directly.
4. Select **Save**. Next time you open Ink in the same browser, select the note under **My files** to continue editing.

To keep a separate `.md` file on your device, select **Download** below the editor.

## Choose where to save files

New documents start in **Local only** mode. To change it, choose a storage mode below the title and select **Save**.

| Mode | How it works |
| --- | --- |
| Local only | The file stays in this browser. Download important files before clearing site data. |
| Two-way sync | Edit on your phone or computer. Both devices receive saved changes. |
| Cloud only | Ink removes the local copy after a successful upload. You need an internet connection to open the file. |
| Local → cloud | Keep a local copy and upload changes. To check edits from another device, select **••• → View cloud version**. |

Enter the site registration code when prompted the first time you use cloud features. Standard accounts have **50 MiB** of cloud storage. Previous versions, files in the trash, and temporary links count toward this limit.

## Sync your phone and computer

1. On your computer, open a file, choose **Two-way sync**, and select **Save**. Wait for **Synced**.
2. In the sidebar, select **Identity & keys → Create login link and QR code**.
3. Scan the code with your phone. Open the link in your usual browser, check the account ID, and select **Sign in and switch**.
4. Open the file under **My files** on your phone. Save an edit, then return to the tab on your computer to see the change.

**The login link expires after 10 minutes and works only once.** The new device keeps full account access after sign-in. Keep the login link and QR code private.

Ink checks for updates when you open the page, return to the tab, or reconnect to the internet. If you see **Pending upload**, reconnect and wait for sync to finish. If Ink creates a conflict copy, compare both files and merge the changes you want before deleting either copy.

Before switching devices, select **Identity & keys → Download identity backup**. Store the JSON file privately. In the new browser, choose **Import identity backup** to restore your identity. The backup contains your master key. Download local-only files separately.

## Organize files and attachments

- **Create nested folders.** Select **New folder** and enter a path such as `Travel/Japan/Tokyo`. Select a folder name to expand or collapse it.
- **Move or rename a file.** Open it, choose **••• → Move or rename**, and enter the full path, such as `Travel/Japan/Tokyo/Itinerary.md`.
- **Import notes.** Choose **Import MD / TXT**, select your files, then choose a folder and storage mode. Ink saves TXT files as Markdown.
- **Upload attachments.** Select **↑ Upload**, choose your files, pick a folder and storage mode, then select **Save here**. Track progress at the bottom of the page.
- **Preview files.** Select a filename to preview images, PDFs, Word documents (DOCX), Excel workbooks (XLSX or XLS), CSV files, or PowerPoint slides (PPTX). If CSV text looks garbled, change **Encoding** in the preview. Download the original to see the full layout.
- **Link files and insert images.** While editing a note, select **Link file** to reference an existing file or **＋ Attach** to upload and insert an image. Sync both the image and the note to see them on your phone.

## Share with others

### Share text for 24 hours

Select **Temporary link** in the sidebar, paste up to 1 MiB of text, then select **Create link → Copy link**. Anyone with the link can read the text repeatedly for 24 hours without entering a key.

### Share a file that stays up to date

1. Save the file to the cloud and wait for **Synced**.
2. Select **Share**. Copy the **Link** and **File key** separately. Send them through different channels if possible.
3. The recipient opens the link, enters the file key, and selects **Decrypt and view**.

The link gives read-only access to the latest version saved to the cloud. Share linked files and attachments separately. To share one file, send only its link and file key. Keep your identity backup and login QR code private.

## Recover earlier work

- **Undo unwanted changes.** Open the file and select **••• → Version history**. Preview an earlier version and select **Restore**. Ink keeps up to 20 previous versions. You can also delete individual versions.
- **Recover a deleted file.** Open **Trash** in the sidebar and select **Restore** within 30 days. Restoring a file also reactivates its existing share links.
- **Free up space.** In **Trash**, select **Delete forever** only when you no longer need the file. This permanently removes the file and all its previous versions.
