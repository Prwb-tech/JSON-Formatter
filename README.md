# JSON Formatter: JSON Viewer and Beautifier for Chrome

![Version](https://img.shields.io/chrome-web-store/v/hgikfibmopfjfmpccocjjkiakjgbpjio) ![Users](https://img.shields.io/chrome-web-store/users/hgikfibmopfjfmpccocjjkiakjgbpjio) ![Rating](https://img.shields.io/chrome-web-store/rating/hgikfibmopfjfmpccocjjkiakjgbpjio) ![Works offline](https://img.shields.io/badge/works-offline-green)

### One line in, a readable tree out

You open an endpoint and get a wall of braces. JSON Formatter folds it into a tree as the page loads. It's free, with no sign-up.

**[Add JSON Formatter to Chrome](https://chromewebstore.google.com/detail/hgikfibmopfjfmpccocjjkiakjgbpjio)**

<!-- КАРТИНКА 1: json-before-after.png, "до и после" (иллюстрация). -->
<p align="center">
  <img src="json-before-after.png" alt="JSON beautifier before and after: one raw line becomes a tree">
</p>

<sub>Images marked "Illustration" are drawings, not screenshots.</sub>

[What you get](#what-you-get) · [See it work](#see-it-work) · [Privacy](#your-data-stays-with-you) · [FAQ](#faq)

## Why one more formatter

APIs and scripts often return JSON as a single line. It is valid and a machine reads it without trouble. You are the one scrolling sideways, counting braces and trying to work out which `id` belongs to which object.

The usual fix is to copy the response, open another tab and paste it into a form. That is fine once. During a debugging session it becomes a loop, and the text you paste may hold emails or tokens you would rather keep on your machine.

This extension formats the response in the tab you already have open.

## How it works

1. Install the extension from the Chrome Web Store.
2. Open any URL that returns JSON, or a local `.json` file.
3. Read the tree. There is nothing to configure first.

> [!IMPORTANT]
> For local files, Chrome asks you to turn on **Allow access to file URLs** on the extension's details page.

## Broken JSON? Check these four first

The parser points at a position. These are the usual suspects, and you can check them without installing anything.

| Look for | Broken | Fixed |
|---|---|---|
| Trailing comma | `[1, 2, 3,]` | `[1, 2, 3]` |
| Single quotes | `{'id': 7}` | `{"id": 7}` |
| Key without quotes | `{id: 7}` | `{"id": 7}` |
| Comment | `{"id": 7} // test` | `{"id": 7}` |

> [!TIP]
> No browser at hand? `python3 -m json.tool response.json` prints a file with indentation, or tells you the line and column where parsing failed.

That covers one file. Now think about the endpoint you open twenty times a day.

## What you get

| When you need to | You can |
|---|---|
| Read a response | Open the URL and get a tree with syntax highlighting |
| Skip the noise | Fold nested objects and long arrays |
| Find one field in a big payload | Search keys and values across the whole document |
| Use that field in code or a test | Copy its exact path |
| Fix invalid JSON | See the error highlighted where it breaks |
| Compare with the original | Switch between parsed and raw views |

A teammate sent a sample payload as a file? Open the local `.json` in Chrome and you get the same tools.

## See it work

A sample API response, parsed:

<!-- КАРТИНКА 2: chrome-plugins-json-formatter-raw-view.png, настоящий скрин в общем стиле. -->
<p align="center">
  <img src="chrome-plugins-json-formatter-raw-view.png" alt="JSON viewer tree with Parsed and Raw toggle, chrome plugins json formatter">
</p>

Expand, Collapse, Search and Copy sit in the toolbar.

### When the JSON is broken

You see where it fails, and the raw response is still one toggle away.

<!-- КАРТИНКА 3: json-error-highlight.png, ошибка (иллюстрация, заменить скрином). -->
<p align="center">
  <img src="json-error-highlight.png" alt="JSON Formatter highlighting a trailing comma error">
</p>

### Make it match how you read

Pick a light, dark or auto theme. Set the indent, the default depth and the path style (`a.b[0]` or `["a"]["b"][0]`). If a site should stay untouched, add its domain to the excluded list.

<details>
<summary><b>More details</b></summary>

- Interface in 35 languages
- Works offline
- Links inside values can be clickable
- Settings sync with your Chrome account
- Pages without JSON stay as they were

</details>

## A day with it

**Checking an endpoint.** You changed a handler and want to see the response. Open the URL, fold what you don't care about and look at the one object you touched.

**Reviewing a config before a deploy.** Open the file, search for the key and confirm the value. Copy its path into your review comment so nobody has to hunt for it.

**Walking through a large export.** Scrolling stops working after a few screens. Search and collapsed arrays let you learn the shape of the data before you load it anywhere else.

**Sharing a payload with QA.** A backend engineer and a QA engineer can both read the same response, and the only thing to install is the extension.

## Who it's for

Developers, QA engineers, API testers and data analysts. You might be checking an endpoint without opening devtools or reviewing a config before a deploy.

> [!NOTE]
> This is a reader. It does not edit JSON, change requests or send data back to a server. For editing, use an IDE plugin or a desktop editor.

## Your data stays with you

Formatting happens on your machine. The content of pages and files you open is not collected or sent to external servers, and there is no account. Details are on the [privacy page](https://anastasialekasova-hub.github.io/json-formatter-pages/privacy/).

## FAQ

<details open>
<summary><b>Is my data sent anywhere?</b></summary>

No. JSON is formatted in your browser. The content of your pages and files is not collected or sent to external servers, and formatting works without a network connection.

</details>

<details>
<summary><b>Is it free? Do I need an account?</b></summary>

It is free and there is nothing to sign up for.

</details>

<details>
<summary><b>What happens if the JSON is broken?</b></summary>

The extension reports the error and highlights the problem area. A trailing comma or a missing bracket is enough to break a payload. The raw response stays available through the toggle.

</details>

<details>
<summary><b>Does it work with files on my computer?</b></summary>

Yes. Open a `.json` file in Chrome and you get the same tree, search and copy-path tools. Turn on **Allow access to file URLs** first.

</details>

<details>
<summary><b>Will it change pages that are not JSON?</b></summary>

No, they stay as they were. You can also add a domain to the excluded list in settings if you want JSON from that site left alone.

</details>

<details>
<summary><b>Can I edit JSON or send it back to the server?</b></summary>

No. It is a reader. For editing, use an IDE plugin or a desktop editor.

</details>

<details>
<summary><b>How is it different from an online formatter?</b></summary>

An online tool asks you to copy JSON into a form. This JSON formatter plugin for Chrome reads it in the tab where it already is, so you paste and upload nothing.

</details>

## Try it on your next response

**[Install JSON Formatter from the Chrome Web Store](https://chromewebstore.google.com/detail/hgikfibmopfjfmpccocjjkiakjgbpjio)**, then open any URL that returns JSON.

More small tools from the same developer: [pinwisp.com](https://pinwisp.com)

If it saved you some scrolling, a short review on the store page helps other people find it.

**What was the last thing that broke your JSON?** Tell us in [an issue](https://github.com/Prwb-tech/JSON-Formatter/issues).
