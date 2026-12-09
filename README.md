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

Board selection organises local progress. Shared foundation packs are useful across courses but are not a substitute for a board-specific specification check. GCSE Biology now has mapped packs for all three boards; A-Level AQA Biology: Cells is the only explicitly board-specific A-Level pack.

## Content coverage

The app lists 121 level, subject and topic combinations. Revision packs are now available for 30 topics across AQA, Pearson Edexcel and OCR, including all seven GCSE Biology topic pages mapped to each board's specification. One additional combination has the A-Level AQA Biology: Cells pack. GCSE Biology packs show the selected board's topic reference and link to its official specification. The other 90 combinations still need topic-specific notes, flashcards and quizzes. Shared content in other subjects is a broad foundation, not a claim that every detail appears on every board's specification; check the selected board for exact depth, options, texts and practicals.

The shared foundations cover GCSE Maths: Number; English Language: Reading skills; English Literature: Poetry; Biology: all seven topic pages; Chemistry: Atomic structure and Bonding; Physics: Energy, Electricity and Atomic structure; Geography: Natural hazards; History: Medicine through time; A-Level Mathematics: Proof; Economics: Introduction to economics, Supply and demand, and Macroeconomic objectives; Psychology: Social influence, Relationships, and Research methods; Biology: Biological molecules; Chemistry: Atomic structure; Sociology: Education and Research methods; Geography: Water and carbon cycles; and History: Historical interpretation. GCSE Biology uses a separate topic map for AQA Biology (8461), Pearson Edexcel Biology (1BI0) and OCR Biology A Gateway (J247). The other shared foundations still need checking against a student's selected board.

## Progress storage

Progress is stored locally in the browser using `localStorage`; it is not synchronised between devices. Board and qualification are part of each progress key. Older records that can be matched to one unique level and topic are migrated; ambiguous older records are left out rather than assigned to the wrong qualification.

## Free hosting

This is a static HTML project and can be hosted on GitHub Pages without a server or paid hosting plan. In the repository's GitHub settings, enable Pages and publish the `main` branch from the repository root.
