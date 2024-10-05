
Markdown offers various ways to organize and structure information through lists, which is essential for making content more organized and easier to follow.  
There are four main types of lists supported in Markdown: ordered lists, unordered lists, definition lists, and task lists.

## Ordered Lists

In Markdown, ordered lists are created by starting each item with a number followed by a period (`1. Item one`, `2. Item two`, etc.).  
The numbers don't need to be in numerical order, but the list must start with number one.

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
|  1. Planning<br>  2. Development<br>  3. Testing |`1. Planning`<br>`2. Development`<br>`3. Testing` |

### Starting Unordered List Items with Numbers

To start an unordered list item with a number followed by a period, use a backslash (`\`) to escape the period.

| Example                                  | Markdown Syntax                               |
|:-----------------------------------------|:-----------------------------------------------|
| - 2021\. A challenging year!             | `- 2021\. A challenging year!`                 |
| - 2022 saw an amazing recovery.          | `- 2022 saw an amazing recovery.`              |

## Unordered Lists

In Markdown, the most common way to create unordered lists is by starting each item with a hyphen (`-`). You can also use asterisks (`*`) or plus signs (`+`).

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
|<ul><li>Python</li><li>JavaScript</li><li>C++</li></ul>     |`- Python`<br>`- JavaScript`<br>`- C++` |

Indent one or more items to create a nested list.

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
|  <ul><li>Programming languages<ul><li>Python</li><li>JavaScript</li><li>C++</li></ul></li><li>Markup languages<ul><li>HTML</li><li>XML</li><li>Markdown</li></ul></li></ul> | `- Programming languages`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Python`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- JavaScript`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- C++`<br>`- Markup languages`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- HTML`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- XML`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Markdown` |

## Adding Elements to Lists

To add another element to a list while maintaining continuity, indent the element with four spaces or a tab, as shown in the examples below.  
You can add paragraphs, blockquotes, code blocks, images, or even other lists.

**Paragraphs:**

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
| <ul><li>This is the first item in the list.</li><li><p>Here is the second item in the list.</p><p>I need to add a paragraph here.</p></li><li>And here is the third item in the list.</li></ul> | `- This is the first item in the list.`<br>`- Here is the second item in the list.`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;`I need to add a paragraph here.`<br><br>`- And here is the third item in the list.`<br> |

**Blockquotes:**

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
| <ul><li>This is the first item in the list.</li><li><p>Here is the second item in the list.</p><blockquote><p>A quote would look great here.</p></blockquote></li><li>And here is the third item in the list.</li></ul> | `- This is the first item in the list.`<br>`- Here is the second item in the list.`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;`> A quote would look great here.`<br><br>`- And here is the third item in the list.`<br> |

**Code Blocks:**

Code blocks are typically indented by four spaces or a tab. When inside a list, indent them by eight spaces or two tabs.

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
| <ol><li>Install the application.</li><li><p>Set up the configuration file:</p><pre><code>[General]&#10;name=my-project &#10;version=1.0.0 &#10;description=A sample project</code></pre></li><li>Save the file and restart the application.</li></ol> | `1. Install the application`<br>`2. Set up the configuration file:`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[General]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name=my-project`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`version=1.0.0`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`description=A sample project`<br><br>`3. Save the file and restart the application.`<br> |

**Images:**

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
| <ol><li>Choose a suitable location.</li><li><p>Prepare your equipment.</p>![Vigil in São Thomé das Letras](./images/vigil_img255x143.JPG)<br>*São Thomé das Letras - MG*</li><li>Be patient and observant.</li></ol> | `1. Choose a suitable location.`<br>`2. Prepare your equipment.`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;`![Vigil in São Thomé das Letras](./images/vigil_img255x143.JPG)`<br>&nbsp;&nbsp;&nbsp;&nbsp;`*São Thomé das Letras - MG*`<br><br>`3. Be patient and observant.`<br> |

**Lists:**

You can nest an unordered list inside an ordered list or vice versa.

| List Example    | Markdown Syntax           |
|:----------------|:--------------------------|
| <ol><li>Set up the equipment.</li><li>Begin the vigil.<ul><li>Observe movements in the sky.</li><li>Record observations.</li></ul></li><li>Share the findings.</li></ol> | `1. Set up the equipment.`<br>`2. Begin the vigil.`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Observe movements in the sky.`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Record observations.`<br>`3. Share the findings.` |

