# Message Formatting in chisme

chisme supports a handful of formatting shortcuts in messages — enough to make things clear and expressive without turning your chat into a word processor. Everything formats when you hit send.

---

## The Quick Reference

If you just want a cheat sheet, here it is:

```
**bold**           → bold text
*italic*           → italic text
~~strikethrough~~  → strikethrough text
`inline code`      → monospace code
> quote            → quoted block

```code block```   → multi-line code
[text](url)        → clickable link
```

That's the whole list. Keep reading for examples of each.

---

## Bold

Wrap text in double asterisks or double underscores.

```
We meet **Saturday at 7pm** — don't be late.
```

> We meet **Saturday at 7pm** — don't be late.

Good for: emphasizing times, names, important words, in-character declarations.

---

## Italic

Wrap text in single asterisks or single underscores.

```
The innkeeper looked at us *very* suspiciously.
```

> The innkeeper looked at us *very* suspiciously.

Good for: tone, titles of things, inner thoughts, gentle emphasis.

You can combine bold and italic:

```
***This is very important***
```

> ***This is very important***

---

## Strikethrough

Wrap text in double tildes.

```
I definitely did not ~~steal~~ borrow that sword.
```

> I definitely did not ~~steal~~ borrow that sword.

Good for: corrections, crossed-out plans, jokes, showing a change of mind.

---

## Inline Code

Wrap text in single backticks.

```
Run `npm install` before you start.
```

> Run `npm install` before you start.

Good for: commands, file names, variable names, anything that should look like it belongs in a terminal.

---

## Code Blocks

For multiple lines of code, wrap in triple backticks. Add the language name right after the opening backticks for syntax highlighting.

````
```python
def roll_dice(sides):
    return random.randint(1, sides)

result = roll_dice(20)
print(f"You rolled a {result}!")
```
````

Renders as a scrollable block with a copy button and the language label in the corner.

**Languages with syntax highlighting:** `python`, `javascript`, `typescript`, `json`, `bash`, `sql`, `yaml`, `html`, `css`

Any other language still renders as clean monospace — it just won't be highlighted.

---

## Blockquotes

Start a line with `>` to quote something.

```
> The dragon has been awakened. There is no going back.

Kazrak: "Cool. I attack it."
```

> The dragon has been awakened. There is no going back.

Kazrak: "Cool. I attack it."

Good for: quoting something from earlier in the conversation, in-character speech blocks, flavor text, session recaps.

One level of quoting only — `>>` won't nest further, it'll just show a `>` in the quote.

---

## Links

Paste a URL and it becomes clickable automatically:

```
Check out the campaign map: https://example.com/map
```

> Check out the campaign map: [https://example.com/map](https://example.com/map)

If you want custom link text instead of the raw URL:

```
[Campaign map](https://example.com/map)
```

> [Campaign map](https://example.com/map)

All links open in a new tab. Bare URLs (pasted without custom text) will also show a preview card below the message — formatted links with custom text won't.

---

## Escaping Formatting

Want to type `**literally**` without it going bold? Put a backslash in front of the special characters:

```
I mean it \*\*literally\*\*
```

> I mean it \*\*literally\*\*

---

## What's Not Supported

A few things look like they might work but don't — intentionally:

- `# Headings` — renders as bold text instead, to keep the feed consistent
- `- bullet lists` and `1. numbered lists` — renders as plain text; just use commas or line breaks
- `---` horizontal rules — stripped out
- `| tables |` — not supported in chat
- Raw HTML — stripped for security

These aren't bugs. Chat isn't a document, and keeping formatting simple means nothing breaks the layout for everyone else in the channel.

---

## Tips

**You don't need to use any of this.** Plain text works perfectly fine and is always readable.

**Formatting applies on send.** There's no live preview while you're typing — what you type is what gets stored, and it renders when the message is delivered. If something doesn't look right, you can edit the message.

**The `?` button** near the message input shows this quick reference without leaving the chat.

---

