<h1 id="cc--AgC5ADOps">
  Guidelines for specification-driven design using LLMs
</h1>

The purpose of writing a specification is to come to a deeper understanding of
the problem you're solving. Take time to step back, think about the overall
approach, re-read the specification, and find creative solutions. The
specification is the LLM's primary input; a well-written specification is the
foundation for a good implementation.

Use the [spec template](spec_template.md) to create your specification; follow
the principles below to improve and implement it using an LLM.

<em>View this with the
[CodeChat Editor](https://github.com/bjones1/CodeChat_Editor/blob/main/README.md)
to render cross-references. For example, "see <xref ref="cc-jaEUDjWPbS"></xref>
item 4" renders as "see [Iterative review](#cc-jaEUDjWPbS) item 4."</em>

LLM use
-------

<h3 id="cc-7ipR0Ogk0G">Setup</h3>

1. Provide context for LLMs; avoid browser-based chat interfaces for software
   development. Instead, use an IDE plugin, or the desktop/CLI app run from your
   project's root folder, so the LLM can see all project files, compile and run
   tests, etc.
2. Install the relevant compiler and tools. LLMs need to run tests, throwaway
   probes, etc. Use a short prompt: "Verify that you can build the project in
   the current git repo and run its tests."
3. Use a paid, high-quality model at high effort levels when possible. The
   quality difference between low-quality and high-quality models is large and
   directly impacts review and implementation quality.
4. Develop an `AGENTS.md` file for each project to enforce project development
   guidelines. For an example, see the CodeChat Editor's
   [`AGENTS.md`](https://github.com/bjones1/CodeChat_Editor/blob/main/AGENTS.md).

<h3 id="cc-Eulg3z82r1">Prompting</h3>

1. Keep prompts short: "Review this specification; append the review to
   review.md", "Write an implementation plan for this specification to plan.md" or "Implement plan.md; append comments to review.md."
   Complexity belongs in the specification, not the prompt. See also
   <xref ref="cc-jaEUDjWPbS"></xref> item 4.
2. Start a new session for each review or implementation; long conversations
   reduce reproducibility (see <xref ref="cc-0VeK0e9v8J"></xref> item 4) and
   cause [context rot](https://www.trychroma.com/research/context-rot). Short
   follow-ups to that work, such as questions about the code or a request to
   commit it, can stay in the same session.
3. Verify APIs, links, and citations suggested by the LLM to avoid hallucinated
   references.

<h3 id="cc-jaEUDjWPbS">Iterative review</h3>

1. Repeatedly review your specification using an LLM until reviews produce
   trivial or contradictory items. After each review, revise the specification
   manually. Per <xref ref="cc-Eulg3z82r1"></xref> item 2, always begin a new
   session with each review.

2. Avoid large LLM edits of the spec; in general, allowing LLMs to perform
   significant revisions produces a bloated, overspecified result. Review and
   manually edit any LLM-based edits to your specification.

3. Ask the LLM to focus on short sections of a specification when reviewing or
   implementing: "Review the section titled 'Task lists' of spec.md; append the
   review to review.md."

4. To keep track of which issues you've resolved in the long list of issues
   produced by the LLM, either:

   1. Instruct the LLM to place the resulting review in a Markdown-formatted
      file named (for example) `review.md`; add this to `.gitignore`, to
      discourage the LLM from considering it part of the files to process.
   2. Take the text of an LLM review and copy it. Create a new, empty file
      called `review.md` outside your project, open it in the CodeChat Editor,
      then paste the review into the CodeChat Editor Client (the rendered,
      editable view of the file).

   As you address each point in the review, delete it or format it using
   strikethrough to keep track of which issues remain.

<h3 id="cc-0VeK0e9v8J">Iterative implementation</h3>

1. Before implementing, prompt the LLM to write an implementation plan and ask
   clarifying questions if necessary. This exposes ambiguity and the parts of
   the spec that would produce large amounts of code. Review and edit the plan
   before asking the LLM to implement it. If the plan (or later, the code)
   becomes long or complex, reconsider your approach: would dropping features
   or relaxing constraints help simplify the resulting implementation?
2. Ask the LLM to subdivide the plan into tasks sized for an agent, then employ
   subagents to carry out each task.
3. After an LLM implementation, repeatedly ask the LLM to review its work,
   starting a new session with each repetition
   (see <xref ref="cc-Eulg3z82r1"></xref> item 2), until reviews produce trivial
   or contradictory items. Study the issues raised to see if the spec needs
   revision, or if these issues are relevant only to the implementation.
4. If an implementation is unsatisfactory, or you made large changes to the spec
   that produced a code mess, simply throw away the code and have the LLM
   regenerate it from your spec.
5. Ask the LLM about portions of the code that you don't understand. Make sure
   the overall flow of what the LLM implemented makes sense.
6. Update the approach in your spec as you learn what works (and doesn't work)
   through the implementation process.
7. Document, in the code or spec, any code that took significant development or
   debugging time, or that is difficult to understand.

Testing
-------

1. Verify that the LLM implements the test cases you defined (see the
   [spec template](spec_template.md)'s Verification and testing section) and
   runs all existing tests before reporting completion (see
   <xref ref="cc-7ipR0Ogk0G"></xref> item 2).
2. Ensure that the LLM didn't weaken, skip, or rewrite tests to make them pass.
   Run the tests yourself after the LLM reports success; LLMs sometimes claim
   tests pass without running them, or after running only some of them.

Security
--------

Be careful what information you disclose or provide to LLMs:

1. Don't put sensitive or confidential information into prompts or files your
   LLM reads. LLM agents usually have access to all files in your project.
2. Don't let an agent with access to private data and network/tool access
   process untrusted content (web pages, issues, emails); see
   [Simon Willison: The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/).

Tooling and environment
-----------------------

### Git

1. Refer to files by their git state: "Review the changed/staged files."
2. Refer to changes across multiple files: "Implement the staged changes to the
   spec." This focuses the LLM on the changed lines, rather than on the entire
   file (often what you want).
3. Before letting an LLM edit your spec, stage your own edits. The LLM's changes
   then appear as the only unstaged diff, so you can review, refine, or discard
   just those changes.
4. When the LLM contributes to your code or spec, acknowledge it; for example,
   add a line such as `Co-Authored-By: <model name>
   <noreply@llm-company-address.com>` to your commits, pull requests, issue
   comments, etc.
5. Ask the LLM to commit changes after finishing an iterative implementation. It
   writes a helpful commit message; review the message before the actual commit.
6. Ask the LLM to resolve merge or rebase conflicts. Review the results; LLMs
   can drop part of a conflict as a "resolution."
7. If a series of LLM interactions produces a large number of changes, ask the
   LLM to split the changes into a series of commits.

<h3 id="cc-1VMjRgy6lh">Build and language tooling</h3>

1. Use modern tooling to improve results: ensure your project employs a good
   package and dependency manager, linter, formatter, automated dependency
   security auditor, and test framework. Include instructions for running these
   tools in `AGENTS.md`. See also <xref ref="cc-H_K6Uqmh9h"></xref> item 1.
   These tools provide rapid, deterministic, zero-token results while also
   improving the LLM's resulting code quality.
2. Prefer implementing in languages where the compiler can provide additional
   checking: for example, prefer TypeScript over JavaScript. These checks
   improve the LLM's ability to write code.
3. Select libraries and include these selections in your specification so the
   LLM uses proven libraries instead of reinventing the wheel.
4. Include a requirement for the LLM to develop a continuous integration and
   continuous delivery flow so that your application is tested on each pull
   request across all supported platforms.
5. Where appropriate, ensure that release build settings are deliberately and
   carefully selected separately from development build settings.

<h3 id="cc-M8IRskMnku">
  <a href="https://github.com/bjones1/CodeChat_Editor#welcome-to-the-codechat-editor">CodeChat Editor</a> guidelines
</h3>

1. Employ CodeChat Editor project features:
   1. Create a project by placing a `toc.md` at the root of the project.
   2. For each file, add a unique ID to the level-1 heading for that file:
      <br>`<h1 id=*>Cache design</h1>`<br>When you edit this heading in the
      Client, it replaces the `*` with a generated unique ID.
   3. In the table of contents (`toc.md`), add an `<xref ref=unique_id></xref>`
      to refer to this file by its level-1 heading (the file's title).
   4. When the LLM implements code, instruct it to place a fragment for each
      addition, connecting this back to the spec with a gather in a subheading.
      See the CodeChat Editor's
      [`AGENTS.md`](https://github.com/bjones1/CodeChat_Editor/blob/main/AGENTS.md)
      file. See the
      [CodeChat Editor user guide, Gathering fragments section](https://github.com/bjones1/CodeChat_Editor/blob/main/README.md#gathering-fragments);
      this is best viewed in the CodeChat Editor, where cross-references and
      gather elements render.
2. Follow the
   [style guide](https://github.com/bjones1/CodeChat_Editor/blob/main/docs/style_guide.cpp)
   when formatting source files.

<h3 id="cc-H_K6Uqmh9h">Editor configuration</h3>

Properly configuring the IDE or text editor significantly improves the authoring
process and smooths integration with the CodeChat Editor. Recommended settings:

1. Ensure your IDE integrates with your language(s), linter, and formatter. This
   gives real-time warnings and errors and lets you refactor, rename, and
   navigate names across the source tree. See <xref ref="cc-1VMjRgy6lh"></xref>
   item 1.
2. Enable word wrap:
   [VS Code](https://code.visualstudio.com/docs/editing/codebasics#_how-do-i-turn-on-word-wrap).
3. Use spaces, not tabs, for indentation:
   [VS Code](https://code.visualstudio.com/docs/editing/codebasics#_indentation).
4. Enable auto-save:
   [VS Code](https://code.visualstudio.com/docs/editing/codebasics#_save-auto-save).
5. Enable auto-reload (enabled by default in VS Code).
6. On save, remove trailing whitespace:
   [VS Code](https://stackoverflow.com/a/53663494/16038919). Note that two
   trailing spaces indicate a hard line break in Markdown, which
   trailing-whitespace removal would delete. Always write hard line breaks in
   Markdown as `<br>`.
7. Use a spell checker:
   [VS Code](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker).
8. On a big monitor, place your IDE side by side with the CodeChat Editor.

<h2 id="cc-2QKciT_cMY">Bibliography</h2>

1. [A practical guide to writing technical specs](https://stackoverflow.blog/2020/04/06/a-practical-guide-to-writing-technical-specs/)
2. [What Is Spec-Driven Development? A Complete Guide](https://www.augmentcode.com/guides/what-is-spec-driven-development)
3. [Spec-Driven Development: A Spec-First Approach to AI-Native Engineering](https://developer.microsoft.com/blog/spec-driven-development-ai-native-engineering/)

Open questions
--------------

Need to tell people that specs should be broken into tasks then fed to an LLM.
Need rules to determine how/when to do this. Ideally, create a work ticket/issue
which tells an LLM what context it needs, what to write, and what tests should
pass as a result.
