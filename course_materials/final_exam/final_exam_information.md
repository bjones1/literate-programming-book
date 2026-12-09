<h1 id="cc-0Rmb4CE_kG">Final exam information</h1>

Examination instructions
------------------------

These instructions have been developed for the final examinations in the
combined format of the fall examination session of 2026-2027 academic year.

These instructions regulate the conditions and procedure of examinations in the
following levels of education: *Master's*.

* School: *School of Information Technology and Engineering*
* Course: *Advanced Software Paradigms*
* Course instructor (full name): *Bryan A. Jones*
* Language of exam: *English*
* Duration of exam (in minutes): <em>Unlimited (written defense) / 5 minutes
  (oral defense)</em>
* Exam format: <em>Offline written format (written defense) / online
  presentation (oral defense)</em>
* Consultation date and time: *By appointment*
* Student identification method: *by ID*
* How the exam will be conducted? *Online via Teams*

Describe the stages of the exam procedure:

1. Students submit their written defense before the oral defense.
2. Students provide an oral defense: they present briefly (two slides) then
   answer questions covering all projects their team worked on.

The written and oral defense covers design decisions made by the student and the
student’s team in the class projects. Students have unlimited time to compose a
written defense, and a total of 5 minutes for the oral defense (including the
question-and-answer session). Each student presents individually.

Samples of a written defense, the presentation for the oral defense, and
questions/answers following the presentation can be found below, on WSP, and on
Teams.

In what way the students will send their answers to the exam questions to the
teacher/examiner: <em>Students will submit their written defense before their
oral defense. They will present their oral defense via Teams.</em>

How much time for each question is planned: <em>unlimited for the written
defense; 5 minutes for the oral defense.</em>

What equipment is needed: <em>A working internet connection, mic, and camera.
Students must enable their camera during the presentation and show their ID to
the camera at the beginning of their presentation.</em>

Final project defense
---------------------

The final project defense is an **individual**, not a group assignment; it
consists of:

1. Written defense: following the <xref ref="cc-AfwtTvVbWo"></xref>, identify
   your two most consequential design decisions made in response to LLM or
   instructor review. Explain the importance of each decision, how it affected
   the resulting design, and why you chose this approach instead of possible
   alternatives. Due **Dec. 18th**. Submit to
   [https://github.com/bjones1/literate-programming-github-2026](https://github.com/bjones1/literate-programming-github-2026);
   PR title must be `(name) - written defense`.
2. Oral defense:
   1. Presentation: prepare two slides which cover the same two decisions as
      your written defense. You must present this material for a maximum of two
      minutes. Presentations begin on Dec. 19th. You must enable your camera
      when presenting.
   2. Questions: be ready to respond to questions about your written defense and
      **any aspect** of both projects you worked on. Focus primarily on why: be
      able to explain why this portion of the specification was included in the
      document. You have three minutes to answer two questions. You must enable
      your camera when answering questions.

Sample final project defense
----------------------------

See the <xref ref="cc-vZ8W7IQHPF"></xref> and
[sample oral presentation](final_exam-oral_presentation.pdf). Sample questions
and accompanying answers following the presentation:

1. In the
   [Math spec for htmd](https://github.com/letmutex/htmd/blob/main/translation_approach.md#math),
   explain why display equations are inline elements, not block elements.

   Math elements are required to be inline based on the controlling
   pulldown-cmark spec, which treats display equations (despite their name and
   typical use) as inline; see the
   [pulldown-cmark spec](https://pulldown-cmark.github.io/pulldown-cmark/specs/math.html),
   which states:

   > Both inline and display mode math expressions are inline elements.

2. In the
   [Cache spec for the CodeChat Editor](https://github.com/bjones1/CodeChat_Editor/blob/main/server/src/processing/cache-spec.md#cc-P-g5o100jN),
   why does fragment content (item 3 in the list) depend only on items 1 and 2?

   By design, gather elements (item 5) and fragment backlinks (item 4) are
   excluded from fragments; otherwise, these circular dependencies would prevent
   the successful resolving of a fragment's backlink, since gathers and
   backlinks themselves depend on fragment content.

Final project defense grading rubric
------------------------------------

* Written defense
  * Design decision 1
    * 5 points: Link to pull request, file, line numbers, table entry
    * 5 points: Summary
    * 10 points: Analysis
  * Design decision 2
    * 5 points: Link to pull request, file, line numbers, table entry
    * 5 points: Summary
    * 10 points: Analysis
* Oral defense
  * Presentation
    * 10 points: Design decision 1 analysis
    * 10 points: Design decision 2 analysis
    * 10 points: presentation skills (clear enunciation, well-designed content,
      etc.)
  * Question and answer session
    * 15 points: Q1 - demonstrates deep understanding in providing a rationale
      for the design decision in question.
    * 15 points: Q2 - demonstrates deep understanding in providing a rationale
      for the design decision in question.
