# GE B2 Games

A collection of short, classroom-ready HTML activities for **Gold Experience B2 (2nd edition)**.

**Teaching purpose:** check understanding of a newly taught language point or strategy **before** the main Student's Book activity. These are not replacements for listening, reading, writing, or speaking practice.

## Game library

| Unit | Focus | Game | Time |
| --- | --- | --- | --- |
| 4: The Heart of the City | Listening preparation: synonyms and paraphrases | [Say It Differently!](unit-4/say-it-differently.html) | 5–7 minutes |
| 4: The Heart of the City | Use of English 2: prepositional phrase production | [Finish the Sentence!](unit-4/finish-the-sentence.html) | 5–10 minutes |
| 6: Viewpoints | Reading preparation: blocking words | [Match the Pairs](unit-6/match-the-pairs.html) | 5–8 minutes |
| 1–5: Semester 1 revision | Harder vocabulary and phrases from the final test | [Test Vocabulary Hangman](revision/hangman-semester-1-test-vocab.html) | 10–15 minutes |
| Christmas | Verb + noun collocations | [Advent Calendar Pelmanism](fillers/christmas-advent-calendar.html) | 8–12 minutes |

## Five-minute fillers

For the teacher, not for a unit: a board of short games for when a few minutes are left.

| Board | Contents | Time |
| --- | --- | --- |
| [Five-minute fillers](fillers/five-minute-fillers.html) | 17 online games, filtered by Words, World, Guess or Repeatable | 1–5 minutes |
| [Christmas fillers](fillers/christmas-fillers.html) | 8 festive online games, Taboo cards, true or false, emoji decode | 2–15 minutes |
| [Guess That Cheese](fillers/guess-that-cheese.html) | 13 photo questions, four choices each; photos load from Wikimedia Commons | 5 minutes |
| [Cheese Pairings](fillers/cheese-pairings.html) | For teachers: 12 classic wine and food pairings | 5 minutes |

- **Pick one for us** chooses at random from whatever the filter is showing, and never repeats the previous pick.
- Games labelled **daily** give the same puzzle to all four classes and remember a finished round; **repeatable** ones give a new round each time. Wordle is linked as Wordle Unlimited for that reason.
- Each board has an offline section that needs no internet: letter challenge, word scramble and category sprint on the everyday board; Christmas Taboo, true or false and emoji decode on the Christmas board.
- The Christmas true-or-false round mixes six invented traditions with real ones, and each answer carries a one-line explanation.
- Both files are standalone, so they also work saved to the Desktop. Keep them in the same folder or the link between the two boards breaks.
- External sites were checked when the boards were built, but not on the school network. Open a game once before the lesson.

Other reusable templates planned: Pelmanism, Grammar Auction, Gameshow Quiz, Group Sort, and Open the Box.

## Self-study revision

| Units | Focus | Lesson | Time |
| --- | --- | --- | --- |
| 2 and 4 | Semester 1 final exam revision: fixed phrases, collocations, compound nouns, photo comparison | [Revision 2 at home](revision/revision-2-units-2-and-4.html) | about 45 minutes |

### Revision 2 at home

- Built for students who missed Revision 2 in class (9AB7) and for any class to replay before the final.
- One student, on a phone or computer: homework check, brain dump, Scavenger Hunt, worksheet Parts B–F, two recorded photo comparisons, Language Dice (6 rolls) and a one-try mini-test.
- Only the first try scores. Wrong answers come back at the end of each part until they are right.
- Progress saves in the browser on that device, so students can stop and come back.
- The results screen shows each part's score, active time and attempt number, ready to screenshot for Teams. Recordings are saved by the student and uploaded separately.
- Content matches the REV-L2 deck and worksheet. The answers are in the page code, so treat scores as practice evidence, not test results.

## How to run a game

Open [the game library](index.html), select a game, and click **Full screen**.

The Unit 4 game works offline once you save its HTML file. It needs no installation, account, server, external script, or internet connection.

### Unit 4 game: Say It Differently!

- 8 original practice examples on cities and public spaces.
- 2, 3, or 4 teams. Select a team by clicking its score panel.
- Correct answers award 10 points.
- After discussing why a tempting option is wrong, the teacher may award a 5-point explanation bonus.
- Reveal the answer without scoring if necessary.
- Keyboard: **1, 2, 3** to answer; **Enter** for the next question; **F** for full screen.
- The teacher clicks **Next question** to move forward; turns then rotate automatically.
- The practice examples are *not* excerpts from the copyrighted textbook recording and do not give away its answers.

### Unit 4 game: Finish the Sentence!

- Three progressive rounds: Fill It (1 point), Finish It (2 points), Make It Yours (3 points).
- Eight target prepositional phrases, contextual sentence prompts, teacher-controlled example reveals, 20-second timer, and two-team scoring.
- Students produce accurate sentences without combining unrelated random categories.
- Hosted as standalone HTML in this repository, playable offline after saving the file.
- Previous Canva Random Sentence Maker remains at https://wisers.my.canva.site/random-sentence-maker but is no longer linked on the library homepage.

### Revision game: Test Vocabulary Hangman (Units 1–5)

- 33 harder words and phrases from the Semester 1 final test: the vocabulary tasks, Use of English Task 2, the reading text *Working in the news* and the listening options.
- **Clue** button: the first press shows the meaning; the second shows the test sentence with a gap.
- 7 wrong guesses per word. Click the on-screen letters or type on a keyboard; **Enter** for the next word.
- **Reveal answer**, a Solved counter and **Full screen** for the classroom TV. Words come in a random order.
- The two listening phrases use original sentences, so they do not give away any listening answers.
- Edit the `ITEMS` list at the top of the script to change the words.

## Publish using GitHub Pages

In this GitHub repository:

1. Select **Settings**.
2. In the sidebar, open **Pages** (under Code and automation).
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main**, folder **/(root)**, then **Save**.

Once GitHub finishes publishing, the site should be available at:
https://richardmichael0000-cpu.github.io/GE-B2-Games/

GitHub Pages may take a little time to publish a newly configured site. The live address is **not verified** until GitHub Pages reports a successful deployment.

## Structure

- `index.html` — library homepage
- `fillers/five-minute-fillers.html` — five-minute filler games board
- `fillers/christmas-fillers.html` — Christmas filler games board
- `unit-4/say-it-differently.html` — Unit 4 listening warm-up
- `unit-4/finish-the-sentence.html` — Unit 4 Use of English 2 speaking game
- `revision/revision-2-units-2-and-4.html` — Revision 2 (Units 2 and 4) self-study lesson
- `revision/hangman-semester-1-test-vocab.html` — Units 1–5 test vocabulary hangman
- `README.md` — instructions and development notes

## Design principles

- Large, legible text for a classroom TV.
- Teacher-controlled pacing, scoring, and answer reveal.
- A specific learning purpose for every game.
- Original question sets, with feedback that explains the reasoning.
- Standalone static HTML, CSS, and JavaScript.
