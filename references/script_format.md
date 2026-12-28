# Discovery Script Format

The script is a teacher's reference beside the written lesson, not a second
copy of it. Keep every meaning; cut every word the teacher does not need.

## File

- Always save to `outputs/<path>/<lesson_slug>_discovery.md` inside the skill
  folder, where `<path>` is the name of the lesson's subject or series folder,
  such as `fiqh`, `aqeedah`, `anbiya`, or `tajweed`, and `<lesson_slug>` is the
  source lesson's file name without `.md`. A script in another language than
  its source lesson adds that language's code before `_discovery`, such as
  `_ar_discovery`. A script built on a student file adds `_personal-<n>` before
  `_discovery`, with the next free number.
- Write the whole file in the student's language, line labels included (for
  German: `L`, `S`, `Tipp`, `Anderer Weg`, `Antwort`, `L (erklären)`,
  `L (vormachen)`, `Erfolg`; for Arabic: `المعلم`, `الطالب`, `تلميح`,
  `طريق آخر`, `الجواب`, `المعلم (شرح)`, `المعلم (نموذج)`, `النجاح`). An Arabic
  script is pure Arabic: no foreign words, and the lesson named by its Arabic
  title.

## Header

```markdown
# Discovery Session: <Lesson Title>

Audience: <age band>. Level: <level>.
Context: one-to-one, online. Lesson: <source lesson file name>.

Goal: <one to three outcomes the student reaches by the end>
```

The script sets no duration and no minutes; the teacher paces the session.

## Segments

One segment for each section of the lesson, in the lesson's order by default.
Reorder when the discovery needs it, such as the concept before its details;
every point stays covered. In a tajweed lesson the segments follow the Joker
plan instead, and every point of the lesson falls in one of them.

```markdown
## <n>. <Section topic>: <Strategy label>

**T:** <a question, written in full>
**Answer:** <the correct answer, when the question does not give it away>
**Hint:** <one line> → **Answer:** <one line>
**S:** <a likely wrong answer the script corrects next>
**T (explain):** <at most two short lines>
**T (model):** <a Quran word to listen to, repeat, and read>
```

- **Questions in full, as spoken.** A discovery question's wording is the
  tool, so write it exactly as the teacher will say it aloud:
  - One question per `**T:**` line, one answer per question. A follow-up
    question gets its own line, after the student's answer.
  - No yes-or-no question: it gives no evidence. Ask what, which, or what
    differs ("What did you hear?", not "Did you hear it?"). Never "Do you
    understand?" or any equivalent check. A choice between two options is
    allowed.
  - The script's first question is easy, with an answer the student is sure
    to have.
  - No confrontation, threat, or comparison with another person. Correct the
    answer, never the student.
  - One case per question. In case sorting, give the cases one after another,
    never as a list in one line.
  - About fifteen words at most.
  - Everyday spoken words, not the lesson's written or translated vocabulary
    ("He knows everything", not "His knowledge encompasses everything"). A
    tajweed script in a language other than Arabic keeps the lesson's own
    language level, in short sentences; A2 if the lesson sets none.
  - No reference to the script itself, such as segment numbers. Point back
    with the student's own words instead ("Think of the person you respect.").
  - The question comes first or after one short lead-in, never after a
    paragraph. Put story or background in a `**T (explain):**` line before it.
  - Concrete before abstract. Instead of an abstract comparison, tie the
    question to something the student already said, or let the student finish
    the teacher's sentence ("Same with Allah. The more you know Him…").
- **Answers only when needed.** Write `**Answer:**` when the correct answer is
  not obvious from the question; the teacher says it only after the student has
  tried. Drop it when the question gives the answer away or is open. Write
  `**S:**` only for a likely wrong answer the script corrects next.
- **One hint line.** Where the student is likely to stumble, put a hint before
  the answer, on the same line. The hint is plan B. At a central discovery,
  add plan C between them: `**Hint:** … → **Another way:** … → **Answer:** …`.
- **No teacher notes.** The script holds only the line types above; it never
  tells the teacher what to read or do. Outside recitation lessons, no
  question asks the student to listen to a verse, a hadith, or a sentence of
  the lesson. A list the student
  completes ends in an `**Answer:**` line holding the full list.
- No per-segment goal line: the heading and the questions show it.
- Separate the lines with blank lines so each renders as its own paragraph.

## Discovery First

- Every point in every section of the lesson is reached by discovery, except
  the rulings the Islamic Boundaries give to Direct Teaching. A segment with
  no explain line is the best segment.
- Order the questions of a discovery: observe, compare, conclude.
- Word no simplified rule as absolute when the lesson gives an exception to it.
- Discover a definition from examples: the student sorts or describes cases,
  then states the rule in their own words.
- Discover a list by asking first: the student proposes the items, then the
  teacher completes what is missing from the lesson.
- What reason cannot reach:
  - **A term or name:** after the discovery, one explain line that names it,
    first in words the student understands, then the Arabic term; then a
    question that makes the student use it. In tajweed for non-Arabs, no
    question tests the Arabic name.
  - **A ruling, a number, or a text reason cannot reach:** provoke it from
    what the student already knows ("How many rak'ahs does Fajr have?", "What
    have you heard about the first thing we are asked about?"). If the student
    does not know, an `**Answer:**` line gives it as the lesson states it. No
    explanation follows.
- **Quran performance is the one exception.** In a recitation lesson, one
  `**T (model):**` line names the words the teacher pronounces: listen, repeat,
  read. It comes before the question that compares them and before the student's
  first performance; the student then discovers the letter, the condition, and
  the rule by questions. Nothing outside recitation is modeled. To find the rule, a question may ask the
  student to recite a verse they have memorised; the script writes no text
  outside the lesson.
- An explain line has at most two short lines and carries only a term, a
  story's facts, a ruling's source, a bridge between two questions, or a ruling
  given by Direct Teaching.
- Cover every point of the lesson, and add nothing beyond what the discovery
  needs: no extra hint, explain line, or example.

## Motivation in the Questions

Build these into the questions, with no separate game, points, or time limit:

- One question opened in the first segment and answered near the end. The
  student guesses at the start, then compares the guess with what they found.
- One point where the student chooses or brings their own way.
- One point built on the student's own example from their life.
- One question closing each segment, where the student sums up in one sentence
  what that segment discovered.
- One question in a later segment that makes the student use what an earlier
  segment discovered.

## Closing

The script ends in this order: the answer to the curiosity question opened in
the first segment, the Performance Check, the `Success:` line, the return to
the book, then the Reflection question.

- The last segment is a Performance Check. The teacher hears, not sees, the
  student: the student narrates each step aloud while performing it, or retells
  the lesson's key point in their own words. In one question the student
  becomes the teacher and explains the rule or key point to you. Include one new
  case the session did not show, so the student transfers the idea. In a
  recitation lesson, the student recites again the first verse of the session,
  and one question asks "What changed?". End it with one `Success:` line.
- After it, one question sends the student to the written lesson to find what
  they discovered ("Find in your lesson the rule you found today.").
- Then one Reflection question links the lesson back to Allah, such as
  "What does this lesson teach you about your Lord?" It ends the file.
