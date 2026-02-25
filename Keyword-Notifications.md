# Keyword Notifications

Set up words or phrases you care about and get a browser notification any time one appears in a message — even in channels you're not actively watching.

---

## Adding Keywords

1. Open **User Settings** (click your username or avatar in the bottom-left corner).
2. Go to the **Notifications** section.
3. Type a word or phrase into the keyword input field and press **Enter** (or click **Add**).
4. The keyword appears as a chip. Repeat to add more.

Keywords are case-insensitive — `bug` matches "Bug", "BUG", and "bug report".

---

## How It Works

When a message arrives containing your keyword, chisme:
1. Shows a browser notification with the matched keyword, the sender's name, and a preview of the message
2. Highlights the keyword **inside the message** in the chat feed so it's easy to spot when you scroll to it

You won't get a notification for your own messages, even if they contain a keyword.

---

## Removing Keywords

Click the **✕** on any keyword chip in Settings to remove it. The keyword stops matching immediately.

---

## Quiet Hours Interaction

Keyword notifications respect your [Quiet Hours](https://github.com/kar-000/chisme/wiki/Do-Not-Disturb) setting. If a keyword match arrives during your quiet window, the notification is suppressed (the message and highlight are still there — you just won't be interrupted).

---

## Tips

- Useful for: your project name, a ticket number, your nickname, "urgent", "prod down" — anything you'd want to know about immediately.
- Keywords match anywhere in the message content, including inside longer words. If you add `ship` it will also match "shipped" and "orship". Be specific if that's a problem (e.g. use `ship it` or ` ship ` with spaces).
- There's no limit on the number of keywords, but a long list with short words can produce a lot of noise.
- @mentions are handled separately and don't need to be added as keywords.
