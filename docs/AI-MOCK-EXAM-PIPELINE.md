# Making a Mock Exam with AI

This workflow uses recent examination papers to identify the shape of a paper, then creates new questions that test the same skills with different mathematics, values, and contexts. It is designed for a human teacher to review every stage.

## Pipeline

### 1. Fix the scope

Record the exact qualification, unit, specification version, permitted content, excluded content, paper duration, total marks, and calculator rules. Use the specification as the authority on what belongs in the unit. Do not infer the syllabus from a past paper alone.

For IAL Pure Mathematics 1, explicitly exclude topics outside P1. In particular, do not include geometric sequences or the binomial theorem unless the current specification has changed and confirms they are in scope.

### 2. Map the reference paper

Use the most recent available official paper for the same unit as structural guidance. Read it one question at a time and make a private blueprint containing:

| Field | Record |
| --- | --- |
| Question number | Position in the paper |
| Topic | The syllabus area being assessed |
| Skill | The specific mathematical method or decision required |
| Structure | Number of parts and how they depend on one another |
| Demand | Approximate difficulty and amount of reasoning |
| Marks | Marks by part and in total |
| Constraints | Exact form, accuracy, interval, or method requirements |

The blueprint should describe skills and structure, not reproduce wording, numbers, diagrams, or distinctive contexts from the reference.

### 3. Draft one question at a time

Generate a new question for each blueprint entry. Keep the topic, core skill, mark demand, and broad structure aligned with its reference question, while changing the mathematical construction enough that the result is genuinely new. Do not copy or lightly paraphrase official questions.

### 4. Solve and audit

Before typesetting, independently solve each draft. Check that:

- it is inside the chosen unit's current specification;
- it has a determinate answer and contains all necessary information;
- every part follows logically from the given information;
- values produce clean, intentional arithmetic and diagrams;
- the requested method and accuracy are appropriate;
- the mark allocation rewards the required steps;
- no accidental second solution, degenerate case, or contradiction has been introduced.

Ask the AI to show its solution and a concise mark scheme. Verify the mathematics yourself; do not treat an AI answer as an answer key without checking it.

### 5. Typeset in the existing template

Insert the reviewed questions into a copy of the LaTeX source. Preserve the template's preamble, page frames, margins, typography, answer pages, marks boxes, spacing, and question numbering unless you deliberately choose to alter them. Add no commentary or explanatory text to the exam itself unless it is part of a question or the established template.

### 6. Compile and inspect

Compile the complete file, then inspect the PDF page by page. Check that no question is split from its diagram, no graph is distorted by unequal scales, no text or marks box is clipped, answer space is adequate, question totals match, and the paper ends cleanly. Fix the source and compile again after any layout change.

## Reusable prompts

Replace bracketed fields before use. Give the AI the current specification and reference-paper content when available.

### Prompt A — define scope and build the blueprint

```text
I am writing an original mock examination for [qualification and unit], using specification version [version]. The paper is [duration] minutes, [total] marks, with [calculator rules].

Use the attached current specification to decide what is in scope. The attached [session/year] official paper is for structural guidance only. Work through it one question at a time. For each question, record its topic, precise skill, part structure, approximate demand, mark allocation, and any important constraint. Do not copy or paraphrase its wording, values, diagram, or context.

Return only a blueprint table and flag any question that appears outside the supplied specification. Treat the specification, not your memory, as authoritative. Explicit exclusions: [list].
```

### Prompt B — write one new question

```text
Write one original question for [qualification and unit], corresponding to this blueprint entry:
[Paste one row of the blueprint.]

Match the same topic, core skill, broad part structure, and approximate mark demand. Use different values and a genuinely different mathematical setup from the reference. Do not reuse distinctive wording, numbers, contexts, or diagram design. Stay strictly within the attached specification. Exclusions: [list].

Return only the exam-ready question text, including part labels and marks. Do not include a solution, heading beyond the question number, teaching notes, or extra explanatory prose. Do not change the LaTeX style.
```

### Prompt C — solve and check the draft

```text
Audit this draft question for [qualification and unit] against the attached specification:
[Paste draft.]

First solve it fully, showing enough working to verify every result. Then check scope, ambiguity, mathematical consistency, exactness/rounding requirements, diagram data, and whether each part follows from earlier parts. Propose a concise mark scheme whose marks add to [marks]. Do not rewrite the question silently. List any defect and a minimal correction; if there is no defect, say so.
```

### Prompt D — place reviewed questions into my LaTeX file

```text
Edit the attached LaTeX source by replacing question content with the reviewed questions below.

[Paste approved questions and marks.]

Preserve my existing template exactly: preamble, page size, margins, frames, fonts, spacing, answer pages, margin notes, marks boxes, question numbering, and diagram conventions. Do not redesign or simplify the layout. Do not add text to the exam unless it is part of one of the approved questions or already exists in the template. Keep every question's marks and the overall total consistent. Return the complete LaTeX file only.
```

### Prompt E — final paper audit

```text
Audit the complete mock paper and its LaTeX source for [qualification and unit] using the attached current specification. Check every question in order for syllabus scope, correctness, ambiguity, marks, and alignment with the approved blueprint. Also inspect the compiled PDF page by page for clipping, awkward breaks, distorted diagrams, missing answer space, and inconsistent totals.

Do not change the layout or wording without identifying the exact problem first. Return a concise list of defects with question/page references and minimal fixes. If no source PDF is attached, do not claim to have visually inspected the layout.
```

## Teacher review remains essential

AI can help generate alternatives and expose inconsistencies, but it can misread a specification, invent invalid constraints, or produce a plausible but incorrect solution. The teacher remains responsible for syllabus alignment, mathematical correctness, accessibility, mark allocation, and the final compiled paper.
