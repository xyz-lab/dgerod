---
layout: post
tags: markdown documentation tools software html
---

# Technical Notes Publisher (tnp): from Markdown notes to self-contained HTML

I write my technical notes in Markdown, next to the code, with PlantUML and Mermaid diagrams, LaTeX formulas and references. Writing them is easy, but sharing them is not: the people who read them usually do not use Git or VS Code, the diagrams are not rendered outside the editor, and there is no simple way for them to review the text and send back comments. I created [tnp](https://github.com/dgerod/tnp) (Technical Notes Publisher) to solve that: it turns a note, or several notes organised as a book, into a single HTML file that anyone can open.

<video src="{{ '/blog/files/tnp-demo-en.mp4' | relative_url }}" controls muted playsinline preload="metadata"></video>

The HTML is self-contained, with the diagrams and formulas embedded, so it opens without network access or extra tools and prints to PDF from the browser. Readers can also highlight text, add comments and export them to a file to send them back. It handles metadata and citations too, and its preview in VS Code looks like the final document.

Using it is simple: the workspace is prepared once with `tnp init`, and then a note is built with `tnp build_report` or a book with `tnp build_book`. How to install it and the full list of features are in the [repository on GitHub](https://github.com/dgerod/tnp).
