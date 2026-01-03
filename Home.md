# picotron.wiki

Code blocks are editable using [Codemirror](https://codemirror.net/), and runnable locally with the BBS player:
```lua
print("Hello world!")
```
Picotron colors: `#000000`, `#5f574f`, `#754e97`

Random other ones: `rgb(123, 2, 24)`, `hsl(13, 125, 175)`

## Weird heading with *multiple* **~~*chi*ld~~ren** ~~Nani???~~
=====

- List
- Of
- Things

<details>
  <summary>Click me</summary>
  Hidden text https://google.com/
</details>

text https://google.com/

Text[^feet]

[Test video](video.webm)

[Link/Broken video](video.webmf)

Nested [video](video.webm) shouldn't work

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

<figure>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="welcome-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="welcome-light.png">
    <img
      src="welcome-dark.png"
      alt="Picotron welcome image">
  </picture>
  <figcaption>Welcome image from <code>readme.txt</code></figcaption>
</figure>

[^feet]: Very long description, is this hard to read? Highlights information that users should take into account, even when skimming. Crucial information necessary for users to succeed.


> Quote

> [!NOTE]  
> Highlights information that users should take into account, even when skimming.

>    [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]  
> Crucial information necessary for users to succeed.

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.
