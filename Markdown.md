[Markdown](daringfireball.net/projects/markdown/) is a lightweight and easy-to-use syntax for styling all forms of writing on the GitHub platform. You control the display of the document; formatting words as bold or italic, adding images, and creating lists are just a few of the things we can do with Markdown. Mostly, Markdown is just regular text with a few non-alphabetic characters thrown in, like `#` or `*`.

# Syntax Guide
Here’s an overview of Markdown syntax that you can use anywhere on GitHub.com or in your own text files.
* Headers
* Emphasis
* Lists
  * Unordered
  * Ordered
* Images
* Links
* Blockquotes
* Horizontal Rule
* Inline Code
* Syntax Highlighting
* Tables

## Headers
```
# This is an <h1> tag
## This is an <h2> tag
###### This is an <h6> tag
```

## Emphasis
```
*This text will be italic*
_This will also be italic_

**This text will be bold**
__This will also be bold__

_You **can** combine them_
```

## Lists
### Unordered
```
* Item 1
* Item 2
  * Item 2a
  * Item 2b
```

### Ordered
```
1. Item 1
1. Item 2
1. Item 3
   1. Item 3a
   1. Item 3b
```

## Images
```
![GitHub Logo](/images/logo.png)
Format: ![Alt Text](url)
```

## Links
```
http://github.com - automatic!
[GitHub](http://github.com)
```

## Blockquotes
```
As Kanye West said:

> We're living the future so
> the present is our past.
```

## Horizonatal Rule
```
* * *

***

*****

- - -

---------------------------------------
```
## Inline Code
```
I think you should use an
`<addr>` element here instead.
```

## Syntax Highlighting
    ```javascript
    var s = "JavaScript syntax highlighting";
    alert(s);
    ```

    ```
    No language indicated, so no syntax highlighting. 
    But it will create a code block
    ```

## Tables
```
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
```