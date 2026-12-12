Specification template
======================

Place an abstract here that describes the remainder of this specification.

How to use this template
------------------------

Remove this section in the completed spec; replace the guidance text under all
other headings with your content.

Be creative. This template provides a good structure to work with, but it cannot
cover all possibilities. You may need to add a user story section when designing
a GUI, or omit the background when your solution is unique, or extensively add
to the verification and testing section when working with functional safety. Use
this template as a guide that covers many cases, but not a standard to be
slavishly followed. For more thoughts, see the
<xref ref="cc-2QKciT_cMY"></xref>.

Use headings to appropriately organize the contents of the spec. At the top of
the file, include a single level-1 heading, providing the title of the file; per
MDN HTML recommendations, there should be
[only one level-1 heading](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements#avoid_using_multiple_h1_elements_on_one_page)
in each file. Following the title, include additional heading levels;
[don't skip levels](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements#navigation),
e.g., by placing a level-3 heading immediately following a level-1 heading.

For each item in the following sections, use subsections as necessary to
organize these logically. Number each item, so that subsequent spec items can
reference them. Cross-reference earlier items which motivated the creation of
this item. For example, tie each requirement to an item in the introduction that
it flows from. Be concise; use only the minimum of prose needed to fully define
the desired behavior. Place specifications (except for data structures or
schema) in a separate file beside the related code file, rather than in the code
files. See
[`cache-spec.md`](https://github.com/bjones1/CodeChat_Editor/blob/main/server/src/processing/cache-spec.md)
and
[`cache.rs`](https://github.com/bjones1/CodeChat_Editor/blob/main/server/src/processing/cache.rs).

Follow the <xref ref="cc--AgC5ADOps"></xref> to transform this spec into a
program.

Introduction
------------

Provide a broad overview of the problem this specification solves; number each
goal.

Glossary
--------

If necessary, define acronyms or words that will be unfamiliar to the reader.

Background
----------

If necessary, describe related overall approaches and how this improves upon
them. Explain alternatives considered and the reasons for rejecting them.

Requirements
------------

State one requirement per item. For measurable quantities here and throughout
the spec, use consistent units; prefer
[SI](https://en.wikipedia.org/wiki/International_System_of_Units) units.

### Functional requirements

State a set of requirements this module must satisfy. Each requirement must be
verifiable; use "must/should/may" (see
[RFC 2119](https://www.rfc-editor.org/info/rfc2119)) to show priority. Don't
specify the algorithms, libraries, or the specific approach needed; instead,
these details flow from the requirements as shown in the following sections.

### Non-functional requirements

Typical items include performance, supported platforms, security, and
reliability. Give measurable targets (for example, "p95 latency < 100 ms", not
"fast"). Provide a brief justification for each item.

### External specifications

Include hyperlinks to relevant specifications, API documentation, etc. to which
this design must conform.

### Interfaces

If necessary, define the external API, command-line interface or file formats
the module exposes.

### Out of scope

If necessary, state what items are specifically out of scope or otherwise
excluded from this specification.

### Alternatives considered

If necessary, state what alternatives were considered and why these were
rejected.

### Future work

If necessary, list requirements deferred to a later version.

Architecture
------------

Include diagrams and a description of the software architecture used to
implement these requirements. The CodeChat Editor supports Mermaid and Graphviz
diagrams natively; PlantUML diagrams are easy to paste in;
[draw.io](https://draw.io/) diagrams can be included as images. See the
[CodeChat Editor user guide, Diagrams section](https://github.com/bjones1/CodeChat_Editor/blob/main/README.md#diagrams).

Cross-reference the requirements which motivate this specific architecture. As
above, use figure numbers or numbered lists to make these items referenceable.

### Data structures / schema

Part of the architecture can be data structures or schema that organize and
define how the implementation must proceed. For example, the CodeChat Editor's
[cache design](https://github.com/bjones1/CodeChat_Editor/blob/main/server/src/processing/cache.rs)
is heavily structured by this approach. Place these in code files, using
fragments, then gather them here. Name the code files to indicate that these are
part of the spec, not part of the resulting implementation. For example, append
a `-spec` suffix to each such file.

Libraries
---------

Perform [trade studies](https://en.wikipedia.org/wiki/Trade_study) for each
library selected, documenting your selection and alternatives considered.
Justify these choices in terms of the requirements these libraries fulfill,
cross-referencing these requirements. Typical items include evaluating how
well-maintained the library is, API stability, how widely used it is, its
overall safety and security approach, license compatibility of the library,
supported platforms, and the library's dependency footprint.

Detailed design
---------------

State the resulting algorithms which implement each requirement. Use pseudocode,
flowcharts (see the Architecture section),
[equations](https://github.com/bjones1/CodeChat_Editor/blob/main/README.md#mathematics),
truth
[tables](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables),
etc. to capture your idea. Write down the expected inputs, expected outputs, and
record an approach to produce the desired outputs from the provided inputs.
Anticipate any corner cases or problems your approach must correctly handle.
Specify error handling, reporting, and recovery behavior. Include OS-specific
and language-specific details only when necessary.

Verification and testing
------------------------

Think carefully when creating test cases; this is an important form of design.
What valid input could cause the implementation to produce incorrect output?

Where practical, create tables that describe the input and expected output to
define a series of test cases. Keep these separate from the specification
documents.

Tie each test back to the requirement it verifies.

Open questions
--------------

Include this section during spec development. As these are resolved, move them
to the appropriate section of the spec.

TODO:

1. The verification and test section needs additional thought and review.
