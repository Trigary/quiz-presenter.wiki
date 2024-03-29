Text rendered within questions and answers support various formatting features.

- Real line breaks within the JSON file are unsupported, but `\n` (typed out as 2 characters) gets interpreted as a line break.
- Markdown formatting is enabled. Single line breaks also cause line breaks in the displayed document: there is no need to insert double spaces at the end of lines.
  - For example, `**bold text**`, `*italic text*`, lists (via `- ...`), `# Headers` are all supported, among with many more Markdown features.
- Images can be embedded using the Markdown image embedding syntax: `![alt text](http://example.org/image.png)`
  - Images can also be embedded directly into the JSON file using the `![alt text](data:image/<extension>;base64,<data-in-base64>)` syntax. For example, [this Python script](https://gist.github.com/Trigary/cfff35c6a4db11a35c82d168a218bafb) can be used to convert a Markdown file referencing local images to use direct Base64 image embedding instead.
- Syntax highlighting for Markdown code blocks is supported.
- Text enclosed by `$` symbols get rendered as LaTeX, example: `$\pi \approx 3.14$`
