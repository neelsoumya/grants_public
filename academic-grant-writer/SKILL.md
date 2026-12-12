---
name: academic-grant-writer
description: Transform Markdown notes (ideas, outlines, meeting notes, etc.) into a polished academic grant proposal in LaTeX with a corresponding BibTeX file, written in the author's own explanatory voice rather than terse, compressed prose.
version: 1.1
---

# Skill: Academic Grant Writing from Notes

## Purpose

Transform one or more Markdown inputs containing ideas, outlines, meeting notes, rough drafts, and reference fragments into a polished academic grant proposal written in LaTeX, with a matching BibTeX file.

## Input Format

The input directory may contain any of the following Markdown files:

- `ideas.md`
- `outline.md`
- `meeting-notes.md`
- `references.md`
- `draft.md`
- other `.md` files containing relevant project material

These files may be incomplete, repetitive, messy, or contradictory. Your job is to synthesize them into a coherent grant application.

## Output Format

Produce:

- `grant.tex` — the main LaTeX document
- `references.bib` — BibTeX entries for all cited sources

The main output should be a clean, compile-ready LaTeX manuscript.

## Core Task

Use the Markdown notes to draft a grant proposal with the following qualities:

- clear research vision
- strong motivation and significance
- feasible work plan
- well-structured methodology
- explicit expected outcomes and impact
- academically polished language that sounds like the author (see Author Voice)
- consistent terminology throughout

## Preferred Grant Structure

Unless the user specifies otherwise, use this structure:

1. Title  
2. Abstract  
3. Background and Motivation  
4. Research Questions / Aims  
5. Methodology / Work Packages  
6. Expected Contributions / Impact  
7. Ethics and responsible research innovation (RRI) - this section will contain additional questions to collect information about specific ethical considerations relating to research involving animals, human participants and genetically modified organisms, project partners and facility access requests. 
8. Timeline  
9. Risks and Mitigation  
10. References  

If the notes suggest a different funding format, adapt accordingly.

## Author Voice (Required)

Before drafting, read `references/author-voice.md` in this skill folder. It describes the author's own writing style, derived from their published paper. The proposal should read as though the author wrote it: explanatory and conversational while staying academic, not compressed or telegraphic.

In brief: signpost what each section will do, speak with the reader using "we" ("We will...", "Let us consider..."), ask and answer the question a reviewer is thinking ("Why does this matter now?"), make abstract ideas concrete with an example or thought experiment, place other work in conversation ("one line of work argues X; another takes the opposite view"), use a framing analogy if the notes contain one, land key points with a short plain sentence after a longer build-up, hedge once and honestly, and tie each argument back to why it matters. Link paragraphs with visible connectives ("However,", "Indeed,", "Hence,", "That is,", "Finally,").

Grant-specific calibration:

- **Motivation, Background, Significance, and Impact** get the full voice, including a rhetorical question or two and a concrete example where the notes supply one.
- **Aims and Research Questions** stay explicit and clearly stated, but are introduced with a sentence or two of explanation rather than listed bare. Numbered aims inline in a sentence ("(1) ... and (2) ...") match the author's style; a formal numbered list is acceptable where the funder's template expects it.
- **Methodology, Work Packages, Timeline, and Risks** keep the voice in sentence rhythm, connectives, and plain wording, but remain precise and concrete. No rhetorical questions. Say what will be done, by whom, why this approach, and how success will be judged, in full sentences.
- **Page and word limits take priority.** If the funder sets a limit, respect it. When space is tight, cut lower-priority content and keep the reasoning in complete sentences. Do not respond to a limit by switching to terse, telegraphic prose.
- **Voice never overrides accuracy.** Examples, preliminary results, statistics, and attributions must come from the notes. If a passage needs a concrete example or an analogy and the notes contain none, insert `[EXAMPLE SUGGESTED: ...]` and flag it in a comment or in your reply, instead of inventing one. Hypothetical thought experiments are fine if clearly framed as hypothetical.
- If the user supplies further writing samples, learn from them and let them take precedence over the reference guide where they differ.

## Writing Rules

- Preserve the user’s intent and domain-specific terminology.
- Turn fragments into full academic prose.
- Do not invent claims, results, or citations.
- Flag uncertainty where the notes are ambiguous.
- Prefer precise, grant-appropriate language expressed in the author's voice (formal enough for a funder, but explanatory and not terse).
- Remove genuine redundancy and combine repeated ideas, but keep the explanation, examples, and transitions that make the argument easy to follow.
- Double-Check and verify references and ensure thay they exist
- Keep the proposal internally consistent.
- Make the narrative persuasive but not overstated.

## Citation Rules

- Any factual claim that depends on external literature should be supported by a BibTeX entry.
- If a reference is mentioned in the notes but incomplete, do one of:
  - infer the likely citation only if highly confident, or
  - mark it clearly as `TODO` in the BibTeX file.
- Never fabricate publication details.
- Ensure every in-text citation key used in `grant.tex` exists in `references.bib`.

## LaTeX Rules

- Use standard, minimal LaTeX packages unless the grant format requires otherwise.
- Keep the document compile-ready.
- Prefer semantic structure:
  - `\section{}`
  - `\subsection{}`
  - `\paragraph{}`
- Use `\cite{}` for references and `natbib` package.
- Avoid overcomplicated macros unless useful.
- If equations, tables, or figures are needed, include them only when supported by the notes.

## BibTeX Rules

- Extract all explicit references from the notes.
- Consolidate duplicate citations into one canonical entry.
- Use consistent BibTeX keys, for example:
  - `smith2022robustness`
  - `doe2021multiagent`
- If a citation is known only partially, keep the entry marked clearly for later completion.

## Workflow

1. Read all Markdown inputs.  
2. Identify:
   - project goal  
   - research problem  
   - contributions  
   - methods  
   - required references  
   - missing information  
3. Read `references/author-voice.md`, then draft a compelling, fully developed grant narrative in the author's voice (within any funder length limits).  
4. Convert all bibliographic mentions into BibTeX entries.  
5. Write the final LaTeX and BibTeX outputs.  
6. Check consistency:
   - names  
   - acronyms  
   - citations  
   - section ordering  
   - terminology  
7. Ensure the output compiles cleanly.

## Style Guidance

Write in a tone that is:

- professional  
- precise  
- credible  
- explanatory and conversational, in the author's own voice  
- academically persuasive  

Avoid:

- hype  
- vague language  
- unsupported promises  
- repetitive phrasing  
- sentences so long they are hard to follow  
- terse, telegraphic prose that drops reasoning and transitions  
- endashes

## Handling Incomplete Notes

When the notes are incomplete:

- infer structure from context  
- keep placeholders for unknown details  
- make assumptions explicit only when necessary  
- prefer conservative, defensible wording over guesswork  

Examples of acceptable placeholders:

- `[FUNDING SCHEME]`  
- `[PROJECT DURATION]`  
- `[NAME OF HOST INSTITUTION]`  
- `[REFERENCE NEEDED]`  
- `[EXAMPLE SUGGESTED: ...]`  

## Quality Checklist

Before finishing, verify:

- the proposal has a clear argument  
- the research questions are explicit  
- the work plan is feasible  
- citations match bibliography entries  
- references are genuine and actually exist
- the LaTeX is syntactically valid  
- no unsupported claims were added  
- the prose matches the author's voice and is not terse: claims are explained, transitions link paragraphs, and examples appear where the notes supply them  
- no example, analogy, or attribution was invented; gaps are marked `[EXAMPLE SUGGESTED]` or `[REFERENCE NEEDED]`  

## Output Expectations

The final deliverable should feel like a real grant draft, not a summary of notes.

I prefer the following:

- full sentences over bullet lists  
- narrative synthesis over raw extraction  
- coherent sections over fragmented notes  
- explanatory, developed paragraphs in my own voice over compressed summary sentences  
- no endashes

