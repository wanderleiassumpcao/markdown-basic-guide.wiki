
Markdown is widely used for technical documentation, tutorials, and blogs, especially when it comes to programming-related content. Two of the most important elements for presenting code in Markdown are inline code and code blocks. These elements allow you to highlight and organize code snippets clearly and effectively.

## Inline Code

To indicate a word or phrase as code, enclose it with backticks (`).

| Example                              | Markdown Syntax                      |
|--------------------------------------|--------------------------------------|
| On the command line type `dir /s`    | On the command line type \`dir /s\`  |

## Code Blocks

To create code blocks, indent each line of the block with at least four spaces or one tab.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#include <stdio.h>  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int main() {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("Hello, World!\n");  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 0;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  

The rendered output looks like this:

	#include <stdio.h>

	int main() {
		printf("Hello, World!\n");
		return 0;
	}

Alternatively, you can create code blocks without indenting the lines using code fences delimited by three backticks.

\```  
#include <stdio.h>  

int main() {  
&nbsp;&nbsp;&nbsp;&nbsp;printf("Hello, World!\n");  
&nbsp;&nbsp;&nbsp;&nbsp;return 0;  
}  
\```  

The rendered output is the same:

```
#include <stdio.h>

int main() {
	printf("Hello, World!\n");
	return 0;
}
```

**Syntax Highlighting**

Many Markdown processors support syntax highlighting for fenced code blocks. 
This feature adds color highlighting for the language your code is written in. 
To enable syntax highlighting, specify a language next to the opening backticks of the fenced code block.

\```c  
#include <stdio.h>  

int main() {  
&nbsp;&nbsp;&nbsp;&nbsp;printf("Hello, World!\n");  
&nbsp;&nbsp;&nbsp;&nbsp;return 0;  
}  
\```  

The rendered output looks like this:

```c
#include <stdio.h>

int main() {
	printf("Hello, World!\n");
	return 0;
}
```

Generally, the following languages are supported:

- `javascript`: JavaScript
- `python`: Python
- `java`: Java
- `c`: C
- `cpp`: C++
- `csharp`: C#
- `ruby`: Ruby
- `php`: PHP
- `html`: HTML
- `css`: CSS
- `sql`: SQL
- `json`: JSON
- `yaml`: YAML
- `markdown`: Markdown
- `shell`: Shell
- `typescript`: TypeScript
- `go`: Go
- `swift`: Swift
- `r`: R
- `haskell`: Haskell

> :pencil:&nbsp;**Note**: The exact list of supported languages may vary. I recommend consulting the documentation of the specific Markdown processor you are using (such as GitHub, GitLab, Jekyll, etc.) to see which languages are supported and if any special configuration is required.

### Escaping Backticks in Code

If the word or phrase you want to mark as code includes one or more backticks, 
you can escape it by enclosing the word or phrase between two sets of backticks (<code>``</code>).

| Example                              | Markdown Syntax                       |
|:-------------------------------------|:--------------------------------------|
| ``If `flag` is true.``               | \`\`If \`flag\` is true.\`\`          |

