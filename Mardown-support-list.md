There's a lot of Markdown syntax in the wild and not all are supported by every Markdown client.

## List of markdown syntaxes an their support in _Niepce_

| Name | Syntax | Support |
| ---- | ------ | ------- |
| Heading | `# H1`, `## H2`, `### H3`, etc | ✅ |
| Bold | `**bold**` | ✅ |
| Italic | `*italic*` or `_italic_` | ✅ |
| Strikethrough | `~~strikethrough~~` | ✅ |
| Unordered list | `- list item`, `* list item` or `+ list item` | ✅ |
| Ordered list | `1. list item` | ✅ |
| Code | <code>\`code\`</code> | ✅ |
| Link | `[title](https://www.example.com)` | ✅ |
| Image | `![alt text](path/to/image.jpg)` | ✅ |
| Horizontal rule | `---` or `***` | ✅ |
| Blockquote | `> blockquote` | ✅ |
| Alerts | `> [!NOTE]` | ✅ [See all available types](#alerts-syntax-example)|
| Table | [Table syntax example](#table-syntax-example) | ✅ |
| Code block | [Code block syntax example](#codeblock-syntax-example) | ✅ _(wihtout syntax highlighting)_|
| Footnote | `[^1]: This is the footnote.` | ❌ |
| Heading ID | `### My Heading {#custom-id}` | ❌ |
| Definition list | [Definition syntax example](#definition-syntax-example) | ❌ |
| Task list | `- [x] task item` | ❌ |
| Emoji | `That is so funny! :joy:` | ❌ |
| Highlight | `highlight these ==very important words==.` | ❌ |
| Subscript | `H~2~O` | ❌ |
| Superscript | `X^2^` | ❌ |

### Alerts syntax example
You can extend the `blockquote` syntax to create alerts (also called admonitions) with different available types of alerts.

```md
> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.
```
which will render like this:

> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.

And you can overwrite the default title by setting you own:

```md
> [!NOTE] My title
> Highlights information that users should take into account, even when skimming.
```

### Table syntax example

```md
| Syntax | Description |
| ------ | ----------- |
| Header | Title |
| Paragraph | Text | 
```

> [!TIP]
> Also supporting extended syntax for cells alignment and formatting texts within a cell. [See reference](https://www.markdownguide.org/extended-syntax/#tables)

### Codeblock syntax example

<pre><code>
```
.class {
  background-color: rebeccapurple;
}
```
</code></pre>

> [!WARNING]
> As **Niepce** is not meant to display code on daily basis and because most of syntax highlighting libraries have a heavy weight, there's no support for syntax highlighting.

### Defintion syntax example

```md
term
: definition
```

> [!CAUTION]
> It is not supported for now. If you need something like this, prefer using HTML tags `dl`, `dt` and `dd`. [More information on HTML Definition list](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dl)

## About unsupported extended syntaxes

Those extended syntaxes are not usually supported by default in most markdown client. That's the case for the markdown rendering engine that comes with **11ty**.  

Though there are extensions out there supporting those extended syntaxes but I didn't feel like it was needed for **Niepce** by default, at least for my own usage. But if you need some of those, hit me with [an issue](https://github.com/GoOz/Niepce/issues), I'll see what I can do.