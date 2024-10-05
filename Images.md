
Images play an important role in visual communication, making content more engaging, understandable, and memorable for readers. By correctly using image elements in Markdown, you can significantly improve the aesthetic and informative quality of your documents, articles, or online publications.

It is always recommended to consider accessibility when including images by providing meaningful alt text and, when possible, descriptive captions to visually contextualize the content.

## Adding Images

In Markdown, you can add images using the following syntax:

	![alt text](image_url "optional title")

- The **alt text** will be displayed if the image cannot be loaded.
- The **optional title** will appear as a tooltip when hovering the mouse pointer over the image.

For example, `![São Thomé das Letras](./images/DSC03135.JPG "São Thomé das Letras - MG")` inserts the image below:

![São Thomé das Letras](./images/DSC03135.JPG "São Thomé das Letras - MG")

### Linking Images

To add a link to an image, place the Markdown image syntax within brackets, then add the link in parentheses.

	[![alt text](image_url)](link_url)

## Image Captions

Markdown does not directly support captions, but you can use emphasis to add captions near the images.

You can place the caption right below the image in italics:

	![alt text](image_url)
	*Caption text here*

