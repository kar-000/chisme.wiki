# Channel Notes

Every channel has a shared notes panel — a small scratchpad visible to everyone in the channel. Good for pinning a session agenda, ongoing to-do lists, key decisions, or anything that shouldn't get buried in the message history.

---

## Opening and Closing Notes

Click the **📌 pin button** in the channel header to show or hide the notes panel. The panel appears just below the header, above the message feed.

If the channel already has notes, a small teal dot appears on the 📌 button when the panel is closed — a quick indicator that there's something there.

The panel closes automatically when you switch to a different channel.

---

## Editing Notes

1. Open the notes panel (📌 button).
2. Click **Edit** in the panel header.
3. Type in the text area. Notes support the same [Markdown formatting](https://github.com/kar-000/chisme/wiki/Markdown%E2%80%90like-Formatting) as messages — bold, italic, code blocks, links, blockquotes, etc.
4. Changes save automatically about 1 second after you stop typing. The header shows **Saving…** then **Saved ✓** to confirm.

You can also click **Save now** below the text area to save immediately.

Click **Preview** at any time to switch to the rendered view without leaving edit mode.

---

## Conflicts

If two people edit the notes at the same time, the second save will show a conflict banner:

> ⚠ Someone else edited the notes while you were typing.

You'll see two buttons:

- **Use their version** — discards your draft and loads what the other person saved
- **Keep mine (force save)** — overwrites their version with your draft

There's no automatic merge — pick the version you want, then make further edits as needed.

---

## Revision History

To see past versions of the notes:

1. Open the notes panel.
2. Click **History** in the panel header.
3. A modal lists the last 10 saved versions, showing the version number, who edited it, and when.

History is read-only — you can review past versions but can't restore them directly from this view. If you need to go back to a previous version, open it in History and copy-paste the content back into the editor.

---

## Real-Time Sync

Notes update live across all open sessions. If someone else saves a change while you have the panel open, your view refreshes automatically — you don't need to reload the page.

---

## Tips

- Notes are per-channel, not per-server. Each channel has its own independent notes pad.
- The panel is intentionally compact (scrollable to about 220px tall) to keep most of the screen on the message feed. For long notes, the text area itself is resizable.
- Notes are not messages — they don't appear in search results or the message history, and they don't trigger notifications.
