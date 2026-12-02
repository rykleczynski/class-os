# Drafting brief: ECON 106F final review, one module per chapter (slug `econ106f-final`)

Repo: /Users/ryankleczynski/class_OS. Everything under content/ is gitignored; never commit anything, never run git.
The process doc is .claude/commands/exam-review.md; read its sections 2 (depth bar) and the honesty rules.

## The ask

Ryan wants final-exam modules organised **by textbook chapter** (the ECON 134 final is organised by lecture). Each
chapter is exactly **one section** in its own part file. Do not split a chapter into several sections and do not
merge chapters.

| Part file (content/reviews/econ106f-final/parts/) | Section id | Chapter | Taught |
|---|---|---|---|
| 01-ch02.json | `ch02-financial-statements` | Ch 2 Financial statements and ratios | Sep 30 |
| 02-ch03.json | `ch03-npv-arbitrage` | Ch 3 Financial decision making and the law of one price | Oct 5 |
| 03-ch04.json | `ch04-time-value` | Ch 4 Time value of money | Oct 7, Oct 12 |
| 04-ch05.json | `ch05-interest-rates` | Ch 5 Interest rates | Oct 14 |
| 05-ch06.json | `ch06-bonds` | Ch 6 Valuing bonds (incl. credit risk, spreads) | Oct 19, Oct 21, Oct 26 |
| 06-ch08.json | `ch08-capital-budgeting` | Ch 8 Capital budgeting | Nov 2, first half of Nov 4 |
| 07-ch09.json | `ch09-stock-valuation` | Ch 9 Valuing stocks | second half of Nov 4, slides |
| 08-ch10.json | `ch10-risk-return` | Ch 10 Capital markets and the pricing of risk | slides only |
| 09-ch11.json | `ch11-portfolio-capm` | Ch 11 Optimal portfolio choice and the CAPM | slides only |
| 10-ch12.json | `ch12-cost-of-capital` | Ch 12 Estimating the cost of capital (Beta) | slides only |
| 11-ch13.json | `ch13-investor-behavior` | Ch 13 Investor behavior and capital market efficiency (alpha) | slides only |

Ids: practice question ids `ch0N-q1`, `ch0N-q2`, ... (`ch10-q1`, `ch11-q1`). Keep them stable once written.
Set the section's `lectures`/dates field (whatever the schema calls it) to the dates in the table that exist as
lectures in sources/README.md; leave it empty for slide-only chapters if the schema allows, otherwise use the
nearest dated lecture and say so in the summary.

## Exam facts (settled; do not re-derive)

Source: course-files/ECON 106F (Fall, 2026) - Notes for Final Exam.pdf (posted Dec 1; supersedes the syllabus).

- Monday 2026-12-07, 3:00 PM PT, **2 hours**, Dodd 147. 45% of the grade (syllabus).
- **All multiple choice, about 35-40 questions** (about 3 minutes each). Bring student ID, pencil, calculator.
- Coverage: comprehensive, "Chapter 13 and everything before that". **Roughly 60-70%+ is material after the midterm**
  (Ch 8 onward: Ch 8 was taught after the midterm, on Nov 2 and 4). So Ch 2-6 share about 12-15 questions and
  Ch 8-13 about 23-28 questions. Weights: Ch 2 low, Ch 3 low/medium, Ch 4 high, Ch 5-6 medium, Ch 8-13 high.
- Aids: a 2-page formula sheet, anything on it, front and back (four sides).
- Calculator type is not restated for the final; the midterm allowed a simple non-financial calculator. Keep
  questions doable with y^x (no TVM keys, no solving for a rate).
- Professor: Dr. Patrick Convery. Textbook: Berk, Corporate Finance, 6th ed.
- Nov 4 decision: **dividend discount model calculations are not on the exam**; know only the concept (firms pay
  dividends when out of positive-NPV investments). Efficient market hypothesis: "not tested now; revisited after the
  midterm with portfolio theory". WACC detail "beyond this course".
- Ryan stopped attending after Nov 4, so there are no recordings after that; the lectures still happened (the
  "cancelled" notes in content/_inbox are wrong, ignore them). Ch 10 and Ch 11 come from the slides only: say so in the
  section summary ("built from the posted slides; Ryan has no recording of this lecture") and lean on the slide
  examples. Ch 12 and Ch 13 slides were downloaded Dec 1 and are in materials/econ-106f/; they are slides-only too.

## Sources (read in full, in chunks; tool output truncates silently)

- content/reviews/econ106f-final/sources/README.md (index, lesson digests, exam mentions) and sources/transcripts/.
- **Reuse the midterm review for Ch 2-6.** content/reviews/econ106f-midterm/parts/*.json already holds deep, checked
  material for Ch 2-6 (sections: financial-statements, financial-ratios, npv-rule, arbitrage-law-of-one-price,
  tvm-timelines, perpetuities-annuities, ear-apr, loans-amortization, rates-and-risk, zero-coupon-bonds, coupon-bonds,
  bond-price-dynamics, credit-risk, exam-toolkit-oct26, spreads-sovereign). Merge the relevant ones into the one chapter
  section, re-key ids to this brief, tighten for a cumulative final (it now shares time with 8 other chapters), and
  re-check every number with python3. Its BRIEF.md has the Wispr meeting ids for Oct 7-26.
- Wispr Flow recordings (read with ToolSearch "select:mcp__claude_ai_Wispr_Flow__get_meeting", then
  get_meeting(meeting_id, view_transcript {start_char, char_limit: 40000}), following the continuation offset to the
  end; never copy transcripts to disk; quote a sentence or two at most):
  Nov 2 `9ff52a27-c458-4b66-a8b4-dfa245601c04` (Ch 8 HomeNet, incremental earnings, FCF, sunk costs, terminal value,
  make vs buy) · Nov 4 `5dc90213-2f42-4f55-8765-c1c245a5fb46` (Ch 8 wrap: tax loss carryforwards, breakeven,
  sensitivity/scenario; Ch 9 DCF/FCF model, enterprise value, terminal value, comparables).
- Generated lessons: content/econ106f-<date>/lesson.json (and lib/fixtures/lessons/ for Sep 28/30, Oct 5).
- Slides: materials/econ-106f/Econ 106F Chapter N final.pdf (Read tool with `pages`, 20 max per call; read every page).
- Midterm practice files (calibrate style only, never copy textbook questions):
  content/reviews/econ106f-midterm/course-files/.

## Contract

- lib/review/assemble.ts `reviewPartSchema`; lib/review/schema.ts (sections, practice questions); blocks are the
  lesson kit in lib/lesson/schema.ts (use only block types it defines).
- Validate: `npm run validate:review -- --part <your file>`. Fix every error and warning before you finish.

## Depth bar, per chapter section

Full summary in the professor's framing and notation; every defined term; every formula with what each symbol means;
one to three visuals; two to four worked problems with every number computed by python3 (paste nothing you did not
compute); pitfalls; intact professor quotes where a recording exists; four to six exam-level mcq checks (five options,
distractors built from classic mistakes, vary the correct index); a weight (high/medium/low) with the reason.

Practice questions: three to five per chapter, each a five-option (A)-(E) MC calculation or concept question in the
prompt, closest-answer convention, full worked model answer ending with the letter, rubric lines, difficulty 1-5, one
point each, at least one in a setting not worked in class. Also flashcards (5-8), selfCheck "I can ..." items (3-6),
and notesSheet blocks (terse lines for a two-sheet allowance: formulas first, then traps).

Honesty: everything traces to the sources. Drop numbers that cannot be reconciled. Say when an example is illustrative.
Where transcript and slides disagree, follow what the professor said and note it.

## Assigned book questions (Dec 1)

course-files/Book Q&A - Chapter N ... .pdf holds the professor's assigned textbook questions with solutions; the
yellow-highlighted ones are assigned (Ch 9: only 9-20, 9-21, 9-24, 9-28; no dividend questions). Use them to
calibrate difficulty and weight, cite them by number in study advice, and never copy their text or solutions.
Ryan has printable worksheets of them in worksheets/.
