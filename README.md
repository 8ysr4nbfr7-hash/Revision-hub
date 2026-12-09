# ReviseMate

ReviseMate is a lightweight revision website for GCSE and A-Level students.

## Run it

Open `index.html` in a browser. The project has no build step, paid service, account requirement or external dependency.

## Features

- GCSE and A-Level subject dashboards with level-appropriate topic lists.
- AQA, Pearson Edexcel and OCR course selection.
- Topic notes, flashcards and multiple-choice quizzes where a reviewed pack exists.
- Visible content status for topics without a real revision pack; generic prompts are not shown as subject content.
- Quiz feedback, score, restart and completion tracking.
- Topic completion and quiz attempts saved in the browser on the student's device, separated by level and exam board.
- Responsive dark theme for desktop, tablet and mobile screens.

Board selection organises local progress. Shared foundation packs are useful across courses but are not a substitute for a board-specific specification check. The only explicitly board-specific pack currently available is A-Level AQA Biology: Cells.

## Content coverage

The app lists 121 level, subject and topic combinations. At this revision, 25 have a shared foundation pack and one additional combination has the A-Level AQA Biology: Cells pack. Available packs now have expanded notes with explanations, worked examples, common mistakes or exam-answer guidance where relevant. Shared notes are broad foundations, not a claim that every detail appears on every board's specification. The other 95 combinations do not yet have topic-specific notes, flashcards and quiz questions. The topic dashboard marks those gaps and explains when a pack is unavailable instead of generating generic questions.

The shared packs cover GCSE Maths: Number; English Language: Reading skills; English Literature: Poetry; Biology: Cell biology and Organisation; Chemistry: Atomic structure and Bonding; Physics: Energy, Electricity and Atomic structure; Geography: Natural hazards; History: Medicine through time; A-Level Mathematics: Proof; Economics: Introduction to economics, Supply and demand, and Macroeconomic objectives; Psychology: Social influence, Relationships, and Research methods; Biology: Biological molecules; Chemistry: Atomic structure; Sociology: Education and Research methods; Geography: Water and carbon cycles; and History: Historical interpretation. Some of these are broad revision foundations; check the selected board's current specification for required texts, options, terminology and depth.

## Progress storage

Progress is stored locally in the browser using `localStorage`; it is not synchronised between devices. Board and qualification are part of each progress key. Older records that can be matched to one unique level and topic are migrated; ambiguous older records are left out rather than assigned to the wrong qualification.

## Free hosting

This is a static HTML project and can be hosted on GitHub Pages without a server or paid hosting plan. In the repository's GitHub settings, enable Pages and publish the `main` branch from the repository root.
