<h1 id="cc-vZ8W7IQHPF">Sample final project written defense</h1>

* Name: Bryan A. Jones
* GitHub userid: `bjones1`
* Project 1: htmd `<br>` translation
* Project 2: CodeChat Editor

Design decision 1
-----------------

* [Pull request](https://github.com/letmutex/htmd/pull/86)

* File: `unsupported_html.md`

* Line number(s) in the modified file: 4-19

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                     |
  | ----- | -------- | --------------------------------------------------------------------- |
  | 1     | 10       | Switched to `<br>` instead of `\` or two spaces for hard line breaks. |

Summary: This approach always translates the HTML `<br>` as `<br>` in Markdown,
rather than outputting the traditional Markdown hard line break of `\` or two
spaces followed by a newline.

Analysis: The CommonMark spec defines two types of
[hard line breaks](https://spec.commonmark.org/0.31.2/#hard-line-breaks): either
`\` or two spaces followed by a newline. However, many Markdown blocks, such as
ATX headings and table cells, cannot contain a newline. In addition, IDEs and
text editors often remove trailing whitespace when saving, making the two-space
translation fragile. Likewise, many programming languages, including C and its
derivatives, treat a trailing `\` as a line continuation operator, making this
translation unsuitable in some cases. Therefore, choosing to translate the HTML
`<br>` element (a hard line break) as `<br>` in Markdown both avoids a number of
special cases which would complicate the implementation and also avoids
potential problems when embedding Markdown in source code.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/158)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 48-106

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                    |
  | ----- | -------- | -------------------------------------------------------------------- |
  | 3     | 7        | Resolve inconsistencies in cleaning optional content of an `<xref>`. |

Summary: Cross-references are now only represented by an `<xref>`, rather than
allowing Markdown links to an ID to refer to any file.

Analysis: Previous versions of cross-references disallowed `<xref>` content,
instead using the traditional Markdown link syntax `[Text of
link](#id-of-reference)`. However, this approach requires the hydration process
to rewrite the ID by adding the file which contains the ID to it. Dehydration
would then need to either restore this ID, or accept that the CodeChat Editor
modifies files at will to update the path to an ID. Fundamentally, a link and a
reference are different entities with different user expectations; therefore,
links will not be resolved, preserving their simplicity and expected behavior.
Instead, the `<xref>` element can contain optional link text to override the
inner HTML of the Target it refers to.

This change requires careful design: the contents of an `<xref>` must be
stripped of any content that cannot be placed in an `<a>` (since `<xref>`
hydration always includes a link to the reference) and stripped of content that
would produce circular references. In addition, the `<xref>` content must be
preserved, since it will be replaced with the appropriate link; moving it to an
attribute requires attribute encoding to preserve it through TinyMCE's
sanitizer.
