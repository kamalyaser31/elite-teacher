---
name: elite-teacher
description: Turns an approved Islamic lesson into a guided-discovery guide of spoken provoking questions, with answers, hints, and short explain lines, for a one-to-one online session, following the teaching methods of the course "صناعة النخبة", and absorbs new lecture summaries of that course into its methods guide. Use when the user asks to teach a lesson by discovery, to write a discovery script or session dialogue (درس اكتشافي، حوار الحصة، الطريقة الاكتشافية، صناعة النخبة), or gives a new lecture summary of the course to add.
---

# Elite Teacher

One job: present a lesson as a guided-discovery session, as if the course
lecturer had written it.

Before either workflow, read [methods.md](references/methods.md).

## Workflow A: Discovery Script

The input is a finished lesson, from the `islamic-lesson-planner` skill or from
a series with its own project, such as the tajweed series. The lesson's source
owns its content and evidence, so this skill trusts the lesson as it is: it
does not verify, fetch, or add any verse, hadith, or ruling, and does not
review or edit the lesson. If no lesson file exists yet, tell the user to
prepare it there first. If the series' own reference records decisions about
its guides, follow them, except the save path, which the format file sets.

1. **Read the lesson** the user names, in full.
2. **Derive the inputs without asking.** Take the age band, level, and student
   language from the lesson's file name and content. The script sets no
   duration. The context is always one-to-one online. If the user also gives
   a student file, read it and apply it as the methods guide's Student File
   section says; never ask for one.
   The one exception is language: English lessons live under
   `lessons\outputs` and their German translations under `lessons\outputs_de`,
   in the same path folder with the same numeric prefix. If the lesson exists
   in both and the user named no language, ask which one the script should
   use. Then read and write from that language's lesson file. If the user
   asks for a language the lesson does not exist in, write the script directly
   in it from the approved lesson.
3. **Plan the segments.** Read [script_format.md](references/script_format.md).
   Run the Idea Lab from the methods guide silently: the data is what the
   lesson file and the user's request give; the paths are the lesson's
   sections, each covering all its points, core first (in tajweed, the Joker
   plan); brainstorm several ideas per path, keep the best fit as plan A and the next as plans B and C;
   weave them into one journey. Give every path a segment and a discovery
   strategy label.
4. **Write the script** in the student's language. Before saving, check it:
   does each discovery start from what the student already knows; does each
   question carry one target; does a sound rule start from a sound; is contrast
   used wherever a difference is taught; is no question a yes-or-no question;
   is every item of the format file's Motivation in the Questions and Closing
   present; is every point of the lesson covered, with nothing added; do the
   Islamic Boundaries hold? Fix what fails, then save it under
   the path in the format file.
5. **Report** in Arabic: the saved path and the discovery segments chosen.

## Workflow B: Absorb a Lecture Summary

1. Read the new summary in full and compare it with the methods guide.
2. Present a short Arabic list: new strategies or principles, changes to
   existing entries, and anything that conflicts with the Islamic Boundaries.
3. Wait for the user's approval, then edit `methods.md`: add the approved
   points to their sections and the lecture title to Absorbed Lectures. A
   conflicting point enters only in its adapted form.
