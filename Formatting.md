Text rendered within questions and answers support various formatting features.

- Real line breaks within the JSON file are unsupported, but `\n` (typed out as 2 characters) gets interpreted as a line break.
- Markdown formatting is enabled. Single line breaks also cause line breaks in the displayed document: there is no need to insert double spaces at the end of lines.
  - For example, `**bold text**`, `*italic text*`, lists (via `- ...`), `# Headers` are all supported, among with many more Markdown features.
- Images can be embedded using the Markdown image embedding syntax: `![alt text](http://example.org/image.png)`
- Syntax highlighting for Markdown code blocks is supported.
- Text enclosed by `$` symbols get rendered as LaTeX, example: `$\pi \approx 3.14$`
