# SEBI2 final audit report

**SEBI Grade A IT Officer 2026-27, Phase II Exam Lab.** Dec 30, 2026.

File audited: `SEBI_PHASE2_LAB_FINAL.zip`, which replaces website version 1.2.

## 1. Result

- **Content:** all 60 Paper 2 keys were solved again without seeing the key, and all 60 agree. No key changed.
- **Website:** the audit found 5 critical faults. Three were in version 1.2, and two appeared in the first versions of the fixes. All are fixed and were checked again.
- **Left open:** the items in section 6. None is known to lose work when normal storage works and the browser is Chromium.
- **The lab is still small.** It has no Paper 2 mock and no full Phase II mock, because it holds 60 questions and one mock needs 100 unseen ones.

**My own earlier tests missed serious faults.** Version 1.2 passed every test I had written. The separate testers then found that a test could be lost when browser storage was full, and that a dialog left open in one tab could destroy a test running in another.

## 2. Who reviewed, and how independent it was

The reviewers were separate Claude agents. They were not people. Each worked in its own folder and was told not to open the build tools, the earlier reviews or the other reviewers' work. That separation was by instruction and was not enforced by the system. Agents of the same model family can share the same blind spot, so agreement is weaker evidence than a human expert's check. **No person has confirmed any question, lesson, model answer or fact.**

| Reviewer | Area | Work done |
|---|---|---|
| 1 | All 60 keys, blind | Solved each question and tested all options with its own programs |
| 2 | All 60 explanations and traces | 162 edited programs, every trace line compared with the code |
| 3 | Lessons, Parts A and B | 59 programs, 195 diagram comparisons |
| 4 | Lessons, Parts C, D and E | 157 programs, 23 algorithm traces, 49 regular expression cases |
| 5 | Paper 1 answers and rubrics, coding problems | 18,000 random runs, 156 runs at the size limits, 51 wrong or slow programs, 7 facts |
| 6 | Scoring, cutoffs, weighted total, timers, retests, history | 7 rounds, more than 1,100 browser checks in each of the first 6 |
| 7 | Storage, tabs, backup, offline use, phone size, other labs | 6 rounds, 467 to 789 checks in each |
| 8 | Syllabus coverage and claims | 21 pattern facts, 26 subtopics, 18 claims |
| 9 | All text corrections | 96 changes compared one by one, then the last 6 |

## 3. What was checked

### Content

| Area | Result |
|---|---|
| Keys | 60 of 60 match. Each question has exactly one working option. |
| Explanations and traces | 5 of 60 had wrong or unclear text or line numbers. Fixed and checked again. |
| Code output in lessons | 216 of 216 programs gave the printed result. Of these, 11 fail on purpose to show an error message. |
| Lesson text | 2 wrong statements and 29 unclear or incomplete ones. Fixed. The second check found one more small gap, also fixed. |
| Coding solutions | 30 of 30 pass. 240 of 240 runs in C++, Java and Python. |
| Problem C06 | The C++ solution could take 4.49 seconds on a crafted input. It now takes 0.07 seconds on such an input. |
| Paper 1 model answers | Marked with our rubric: 29, 29, 29 and 29 of 30, and 39 and 40 of 40. Weak spots fixed. |
| Paper 1 word counts | 16 of 16 texts match their stored count and fit the limits. |
| Exam pattern | All settings match SEBI's 2025 documents, read through a text tool from copies stored in Oct 2026. |

Compilers used: g++ 13.3.0, Java 21, Python 3.13. The 2022 exam used older versions.

### Website

| Area | Result on the final design |
|---|---|
| Scoring, negative marks, cutoffs, weighted total | 136,178 comparisons with a separately written model in each of 2 time zones. All match, except 3 percentages that differ by 0.01 from rounding. |
| Mock structure | Two Paper 1 mocks of 30, 30 and 40 marks in 60 minutes. The Paper 2 and full mock screens were tested only with made-up data. |
| Timers and time-out | Time-out on the test page, on another page and with the page closed each give one attempt. |
| Retests | All Paper 2 choices, Paper 1 rewriting, dates after 1, 3 and 7 days, first, best and latest scores, and the weak list pass. |
| Attempt history | No attempt was overwritten in any final run. |
| Autosave and reload during a test | Answers, text and time left return. |
| Browser stopped by force | Right after typing 600 characters, 585 to 597 came back in the last runs. After 1 second, all came back. |
| Full storage | Work moves to a second store in the browser, and a yellow bar says so. |
| Two and three open tabs | Random runs in normal, full and blocked storage agree with what the tester did, apart from the limits in section 6. |
| Backup and restore | The round trip gives the same data. Damaged and crafted files are refused or cleaned, and none broke a page. |
| Network off | Every page works and no outside request was made. |
| Phone size | No page is wider than the screen at 320, 360, 375 and 412 pixels, or at 200% and 400% zoom. |
| Accessibility | The axe-core tool found no fault on 48 screens in light and dark. A keyboard-only test passed. |
| Your other labs | Saved data with other names, including names like those of the Phase I and NABARD labs, stayed identical through every feature. I do not have your other labs, so this used stand-in data. |

My own suites on the final ZIP: 224 scoring checks, 984 code color checks, 3,203 checks of combining two copies, 435 website checks, 346 retest checks, 93 checks for the first audit's faults and 172 for the later rounds. None failed.

## 4. Faults found in version 1.2

### Scoring, timers and retests: 15

| # | Severity | Fault | Status |
|---|---|---|---|
| S1 | Critical | Starting a test from a dialog in one tab destroys the test running in another tab | Fixed |
| S2 | Critical | Submitting with full browser storage deletes the test: neither the attempt nor the running test survives a reload | Fixed |
| S3 | Major | Clock moved back between attempts: a retest replaces the first score, and the first attempt drops out of the cutoff check | Fixed |
| S4 | Major | Second tab already open on model answers, review or mistakes keeps showing them after a rewrite or retest starts | Fixed |
| S5 | Major | First score is the first MARKED attempt, so a rewrite can be shown as the first score | Fixed |
| S6 | Minor | Exam time-out is not processed while the user is on another page or opens the home page later | Fixed |
| S7 | Minor | Paper 1 only users see no history or first/best/latest on Progress | Fixed |
| S8 | Minor | A fresh test counts as a retest of the original test | Fixed |
| S9 | Minor | Fresh test for the mixed type test names and uses the wrong type | Fixed |
| S10 | Minor | 'Retest your mistakes' in today's plan is ticked by any retest | Fixed |
| S11 | Minor | Old rough work is visible during a retest | Fixed |
| S12 | Minor | 'Not finished' notice stays in a second tab after the test is submitted | Fixed |
| S13 | Minor | Computer clock moved back during an exam test | Fixed |
| S14 | Minor | Paper 1 exact cutoff fails for some changed settings | Fixed |
| S15 | Minor | Whole paper again would start a full mock | Fixed |

### Storage, tabs, backup and phone: 41

| # | Severity | Fault | Status |
|---|---|---|---|
| T1 | Critical | Full storage: a submitted test is deleted from disk, both the result and the open test | Fixed |
| T2 | Critical | Two tabs and full storage: a finished attempt disappears from memory too | Fixed |
| T3 | Major | Start dialog left open in one tab destroys a test begun in another tab | Fixed |
| T4 | Major | Restore with full storage says "Backup restored" although nothing was saved | Fixed |
| T5 | Major | Restore without room for the undo copy still promises Undo | Fixed |
| T6 | Major | Success messages hide the save failure | Fixed |
| T7 | Major | Half-entered rubric marks are wiped without a warning | Fixed |
| T8 | Major | Undo restore deletes newer work without saying so | Fixed |
| T9 | Major | A wrong or missing wordLimits value breaks Paper 1 | Fixed |
| T10 | Major | lastInterviewCutoff written as text breaks Settings, so backup and restore cannot be reached | Fixed |
| T11 | Major | Browser killed or power cut: the last part of the text can be lost although the footer says Saved | Fixed |
| T12 | Minor | A wrong value in other settings is accepted silently | Fixed |
| T13 | Minor | Texts that do not follow the settings file | Mostly fixed. Lesson W-1 keeps its fixed 2025 numbers. |
| T14 | Minor | paper1.marks is used in the list only | Open, by design. `paper1.marks` changes only the Exam guide. |
| T15 | Minor | Today plan offers closed tests when Paper 2 is set to coding | Fixed |
| T16 | Minor | Notes can be lost in short windows | Fixed |
| T17 | Minor | Text typed just before another tab takes the test is lost | Fixed |
| T18 | Minor | Reset in one tab while a note is typed in another causes an error | Fixed |
| T19 | Minor | Reset does not mention an open test | Fixed |
| T20 | Minor | Backup taken during an open test leaves the test out without saying so | Fixed |
| T21 | Minor | The "not saving" banner stays after space returns | Fixed |
| T22 | Minor | No warning on the first page when storage is still full | Mostly fixed. The bar appears when a save first fails, so a page may open without it. |
| T23 | Minor | Crafted or damaged backup with names such as constructor or __proto__ breaks pages | Fixed |
| T24 | Minor | A null entry in a backup makes Restore do nothing without a message | Fixed |
| T25 | Minor | A backup with no content can replace progress | Fixed |
| T26 | Minor | Restore cuts answers over 20,000 characters without a note | Fixed |
| T27 | Minor | Damaged saved data | Fixed |
| T28 | Minor | Odd addresses stop the lab | Fixed |
| T29 | Minor | Pages wider than the screen at 320 px and 400% zoom | Fixed |
| T30 | Minor | Test bars take over half of a short screen | Fixed |
| T31 | Minor | Focused option can be hidden behind the bottom bar | Fixed |
| T32 | Minor | Keyboard focus is lost after many actions | Fixed |
| T33 | Minor | Lesson pages have no h1 and the tab title is "Home" | Fixed |
| T34 | Minor | Marking boxes share names | Fixed |
| T35 | Minor | axe-core findings (48 screens, light and dark) | Fixed |
| T36 | Minor | Links in lesson lists are 22 px high | Fixed |
| T37 | Minor | Pasted program output is lost when another tab saves | Fixed |
| T38 | Minor | Search: Escape does not close the list when a result has focus | Fixed |
| T39 | Minor | Content policy does not limit scripts and styles; README has none | **Open.** See section 6. |
| T40 | Minor | 17 external links do not say that they need internet | Fixed |
| T41 | Minor | Double click on Save and next skips a question | Fixed |

Some rows describe the same fault, because two testers found it separately.

## 5. The fixes were reviewed again, and that found more faults

The first set of fixes added a second store. It worked in my tests, but the testers found new faults in it, so the review was repeated until neither tester reported anything that had to be fixed.

| Round | New faults | What happened |
|---|---|---|
| 2 | 1 critical, 3 major, 13 minor, plus 6 in the text | A slow second store could overwrite all progress. Two tabs with full storage could overwrite each other. Storage code rewritten. |
| 3 | 1 critical, 3 major, 6 minor | Work could be lost after "start without waiting". Two tabs on lesson pages saved without end, even in normal use. The risky start path was removed. |
| 4 | 1 major, 3 minor | An older copy could win after a visit without the second store. Fixed. |
| 5 | 2 major, 3 minor | **Normal use:** the same coding problem in two tabs could lose newer code. This fault was in every version, and earlier rounds missed it. Fixed. |
| 6 | 1 minor | The total could differ from the marks when two tabs mark the same answer. Fixed. |
| 7 | None | The last one-line change was confirmed. |

The minor counts include the same fault when both testers reported it.

## 6. Open issues

### Content

- **No Paper 2 mock and no full mock.** 100 unseen checked questions are needed for the first one.
- **Thin coverage.** 20 of 26 subtopics have only 2 questions, and 16 have no coding problem. See section 7.
- **No question tests theory alone.** All are built around code, pseudocode or data. SEBI may ask both.
- **One essay topic in each Paper 1 mock.** SEBI's sample gives a choice of three.
- **Question 0249 is easier than planned**, because its text shows part of the answer. The key is right.
- **Question 0430 is filed under "Data"** although it depends on Python. This affects only the language chart.
- **Tests for problems C04, C06 and C10 accept some slow or simple solutions.** Passing them does not prove that your method is fast enough.
- **The 2026-27 pattern is not published.** SEBI plans the detailed advertisement for Jan 29, 2027.
- **SEBI's 2025 documents differ on negative marking for IT.** The advertisement applies one-fourth. The handout names other streams and leaves out IT. The lab uses one-fourth.
- **SEBI documents were read through a text tool.** Nobody has compared the numbers with the PDF pages by eye.

### Website

- **Only Chromium was tested.** Firefox, Safari and Edge could not be tested here. Edge and Chrome use the same engine, but neither was run.
- **If both stores fail, new work is lost when you close the page.** A red bar warns you and offers a download.
- **A change made after "Open without waiting" can lose to an older value.** This needs full storage earlier and then a very slow browser.
- **Two tabs that start a test at the same moment, with full or blocked storage, may both say that it is open elsewhere.** Press Continue here. Nothing is lost.
- **The exam clock can be cheated.** A changed computer clock together with a sleeping computer or a closed page can give extra time.
- **A sudden stop can lose the last second of typing.**
- **Lesson W-1 and `paper1.marks`:** the lesson text does not follow the settings file, and that setting changes only the Exam guide.
- **If two tabs that cannot message each other mark the same answer again, one earlier marking can be missing from the list of earlier marks.** The current marks are right. This was seen only when a script blocked the messages.
- **The security policy inside `index.html` does not restrict scripts and styles.** The lab loads nothing from outside, and the crafted backups that were tried ran no code. I left it, because a stricter policy could stop the site in browsers I cannot test.
- **Two tabs that type different code for the same problem at the same time:** the text saved last stays.

## 7. Coverage of the syllabus

| Topic | Subtopic | Questions | Coding problem | Level |
|---|---|---|---|---|
| Data structures | Array | 2 | C01 | Thin |
| Data structures | Linked list | 2 | C03 | Thin |
| Data structures | Stack | 2 | C04 | Thin |
| Data structures | Queue | 2 | None | Thin |
| Data structures | Binary tree | 2 | None | Thin |
| Data structures | Indexing | 2 | None | Thin |
| Data structures | Binary search tree | 3 | C05 | Small |
| Data structures | Heap | 2 | None | Thin |
| Data structures | Hashing | 2 | C06 | Thin |
| Data structures | Matrix | 2 | C02 | Thin |
| Data structures | JSON objects | 2 | None | Thin |
| Algorithms | Sorting | 2 | None | Thin |
| Algorithms | Searching | 2 | None | Thin |
| Algorithms | Greedy | 2 | None | Thin |
| Algorithms | Dynamic programming | 3 | C07 | Small |
| Algorithms | Backtracking | 2 | None | Thin |
| Algorithms | Divide and conquer | 2 | None | Thin |
| Algorithms | Pattern searching | 2 | C10 | Thin |
| String manipulation | Length | 3 | None | Small |
| String manipulation | Substring | 2 | None | Thin |
| String manipulation | Search | 3 | None | Small |
| String manipulation | Regex | 2 | C08 | Thin |
| Object-oriented programming | Abstraction | 2 | None | Thin |
| Object-oriented programming | Encapsulation | 2 | None | Thin |
| Object-oriented programming | Polymorphism | 4 | C09 | Small |
| Object-oriented programming | Inheritance | 4 | None | Small |

Every subtopic has at least one lesson. Totals: 15 algorithm, 23 data structure, 10 string and 12 object-oriented questions. SEBI's 2025 weights were 40, 30, 10 and 20.

## 8. Tests that were not run

- Firefox, Safari, Edge and real phones
- Screen readers
- Opening the files from Windows Explorer or macOS Finder
- A real power cut, a truly full or slow disk, and a computer that really sleeps. These were simulated.
- Your real SEBI Phase I, NABARD and other labs. I do not have them.
- Backups between 5 and 20 MB
- A Paper 2 mock or full mock with real questions, because none exists
- A check by a human expert

After round 5, only the program files `app.js` and `engine.js` changed. Both testers ran their checks again in round 6. After that, one line of `engine.js` changed. One tester confirmed it with 164 browser checks and repeated the scoring comparison. The storage tests were not repeated by a tester after that line. My own suites were run again on the final ZIP.
