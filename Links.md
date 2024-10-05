
Markdown link elements make content navigation and accessibility easier, allowing readers to access important external resources and quickly navigate through different sections of a document. By mastering these features, you can create more interactive and user-friendly documents, improving the overall user experience.

## Hyperlinks

To create an external link, place the text between brackets (e.g., `[Wikipedia]`) and the URL in parentheses (e.g., `(https://www.wikipedia.org)`).

Example:

My favorite online encyclopedia is [Wikipedia](https://www.wikipedia.org).

Markdown syntax:

My favorite online encyclopedia is `[Wikipedia](https://www.wikipedia.org)`.

You can add a **title** to a link that will appear as a tooltip when the user hovers over it. Just place the title in quotes after the URL.

Example:

My favorite online encyclopedia is [Wikipedia](https://www.wikipedia.org "A free online encyclopedia").

Markdown syntax:

My favorite online encyclopedia is `[Wikipedia](https://www.wikipedia.org "A free online encyclopedia")`.

## Automatic URL Linking

Many Markdown processors automatically convert URLs into links.

If you simply type https://www.wikipedia.org, it will be turned into a link without needing to use brackets or parentheses.

## Disabling Automatic URL Linking

To prevent a URL from being automatically turned into a link, place the URL between backticks.

	`https://www.wikipedia.org`

## Internal Links (Heading IDs)

Some Markdown processors allow adding custom IDs to headings, making it easier to create direct links. To do this, include the ID in curly braces `{}` on the same line as the heading, starting with a hash `#`.

| Example                         | Markdown Syntax                | HTML Syntax                |
|----------------------------------|--------------------------------|----------------------------|
| <h3 id="custom-id">My Heading</h3> | `### My Heading {#custom-id}` | `<h3 id="custom-id">My Heading</h3>` |

To create links to headings with custom IDs in the document, use a standard link with a hash `#` followed by the heading ID. These links are commonly called anchor links.

| Example                         | Markdown Syntax                          | HTML Syntax                |
|----------------------------------|------------------------------------------|----------------------------|
| [Internal Link](#custom-id)      | `[Internal Link](#custom-id)`            | `<a href="#custom-id">Internal Link</a>` |

> :pencil:&nbsp;**Note:** In GitHub Flavored Markdown (GFM), it is not necessary to create a custom ID. Just indicate in the link the '#' followed by the lowercase heading text, replacing spaces with the hyphen character. <br>Example: `[Internal Link](#my-heading)`.
