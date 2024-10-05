
A good document structure is crucial for content clarity and accessibility.  
Well-organized headings, clearly defined paragraphs, and appropriate use of line breaks, horizontal lines, and blockquotes make the document easier to read and understand.  
Footnotes and comments provide additional information and clarifications without overloading the main text.

By mastering these structuring elements in Markdown, you can create documents that are not only informative but also visually clear and well-organized, offering a pleasant and effective reading experience.

## Headings

To create a heading, add pound signs (#) before a word or phrase. The number of pound signs corresponds to the heading level.

| Heading Example                     | Markdown Syntax                     |
|:----------------------------------- |:------------------------------------|
| <h1>Level 1 Heading</h1>            | `# Level 1 Heading`                 |
| <h2>Level 2 Heading</h2>            | `## Level 2 Heading`                |
| <h3>Level 3 Heading</h3>            | `### Level 3 Heading`               |
| <h4>Level 4 Heading</h4>            | `#### Level 4 Heading`              |
| <h5>Level 5 Heading</h5>            | `##### Level 5 Heading`             |
| <h6>Level 6 Heading</h6>            | `###### Level 6 Heading`            |

The more pound signs you use, the lower the heading level. The limit is six pound signs, ranging from level 1 (#) to level 6 (######).

Always add a space between the pound signs and the heading name. You should also place blank lines before and after a heading.

## Paragraphs

To create paragraphs, you can use a blank line to separate one or more lines of text.

Paragraph 1  
`<blank line>`  
Paragraph 2  

> :star:&nbsp;**Best practices**: Avoid indenting paragraphs with spaces or tabs. Keep all lines aligned to the left.

> :pencil:&nbsp;**Note:** If you need to indent paragraphs, refer to the section on how to create indents (tabs).

## Line Breaks

You have two options for inserting a line break in Markdown text:

- Add two or more spaces at the end of the line.
- Use the `<br>` tag if HTML is supported.

## Horizontal Lines

To create a horizontal line, use three or more dashes (---) on a line by themselves.

Always place blank lines before and after horizontal lines.

The result will be:

---

## Blockquotes

To create a blockquote, add a `>` before a paragraph.

Blockquotes can contain multiple paragraphs. Add a `>` on the blank lines between paragraphs.

To create a nested blockquote, add two `>` before a paragraph.

Always place blank lines before and after blockquotes.

Full example:

	> Blockquote text paragraph 1
	> 
	> Blockquote text paragraph 2
	>> Nested blockquote text

The result will be:

> Blockquote text paragraph 1  
>  
> Blockquote text paragraph 2  
>> Nested blockquote text

> :pencil:&nbsp;**Note:** Blockquotes can include other Markdown elements, such as [text styling](text-styling) and [organizing elements](organizing-elements). Not all elements are supported — you’ll need to experiment to see which ones work.

## Footnotes

Footnotes allow you to add references without overloading the text.  
To create a footnote, use a caret and an identifier in brackets (`[^1]`).  
Then, add the note with the same identifier followed by a colon and the corresponding text (`[^1]:` My footnote.).  
Footnotes can be placed anywhere, except inside lists, blockquotes, and tables.

Example:

	Here is a footnote reference.[^1]

	[^1]: This is the footnote that provides more information.

When you create a footnote this way, the footnote number (^[1]^) will appear as a clickable link that leads to the footnote text at the end of the document.

## Escape Characters

To display a literal character that would otherwise be used to format text in Markdown, add a backslash (`\`) before it.

Characters you can escape:

|Character  | Name                       |
|:--------- |:----------------------------|
| \\        | backslash                   |
| \`        | grave accent                |
| \*        | asterisk                    |
| \_        | underscore                  |
| \{ }      | curly braces                |
| \[ ]      | square brackets             |
| \< >      | angle brackets              |
| \( )      | parentheses                 |
| \#        | pound sign                  |
| \+        | plus sign                   |
| \-        | minus sign (hyphen)         |
| \.        | period                      |
| \!        | exclamation mark            |
| \|        | vertical bar                |

