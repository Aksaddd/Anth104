# Changelog

Newest first. Each entry says why the change was made, how it was checked, and which commits carry it.

## 2026-11-26 · Mock exams: italics, subscripts and superscripts in options and explanations

Pages: `anth104/mock/`, `anth102/mock/`, `bio239/mock/`.

**Why.** The question banks carry a little markup on purpose: `CO<sub>2</sub>`, `Ca<sup>2+</sup>`, `H<sup>+</sup>`, and book and species names in `<i>`. The mock exam showed the question text with that markup, but passed options, the "Why:" explanation and the option quoted in "Why not" through `esc()`. Students saw the tags as text, for example "Ca&lt;sup&gt;2+&lt;/sup&gt; ions and cyclic GMP". This affected 11 options and 17 explanations in 21 questions: 5 in ANTH 104, 16 in Bi 239. ANTH 102's bank has no markup.

All of that text now goes through the page's one helper, `rich()`, the same one the question text already used. It escapes everything, then lets back in only bare `<i>`, `<b>`, `<em>`, `<strong>`, `<sub>` and `<sup>`, with no attributes. These are the only tags any of the three banks use; none uses `<br>`, so it stays escaped. `rich()` now also keeps those tags balanced. A stray opening tag is closed at the end of its text, and a closing tag with no opener stays visible as text, so a slip in a bank cannot spread italics onto the options after it. Text without those tags comes out exactly as `esc()` gave it.

**Checked.**
- Every question, option and explanation in the three banks (1,267 questions, 5,110 options, 1,241 explanations), using the helper lines taken from the pages themselves, old and new: everything without the allowed tags is byte-identical to before. Question text is byte-identical to before in every case. ANTH 102's literal "Pair bond < multi-male" stays escaped text.
- Edge cases: `<script>`, `<img onerror>`, tags with attributes, upper-case tags, `<br>`, unclosed, unopened and misnested tags, and already-escaped `&lt;i&gt;` all stay text or come out well formed.
- In Chromium at 390x844 and 1440x900, old build against new, for all three classes: questions without markup render byte-identical HTML and pixel-identical screenshots, both while taking the exam and in the end review (24 screenshot pairs). In Bi 239 (HW1, HW2, HW4, HW40, HW45) and ANTH 104 (RD86, C0124), options, the review list and the explanations show real subscripts, superscripts and italics, with no tag text left. No page errors and no failed requests on the site itself.
- A line that holds a superscript is about 4px taller than its neighbours, and a subscript about 2px. That is the browser's default, and the drills already show the same markup this way. Left as it is.

**Commits.**
- `937f160` Mock exams: show italics, subscripts and superscripts in options and explanations
