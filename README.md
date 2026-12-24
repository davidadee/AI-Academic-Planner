# AI Academic Planner

[**Try the live demo**](https://ai-academic-planner.streamlit.app/)

An early-stage Streamlit portfolio prototype that helps students organize assignments from course syllabi. It uses Google's Gemini API to extract assignments from uploaded PDFs, and also supports manual entry and calendar export.

## Features

- Upload a syllabus PDF and ask Gemini to extract exams and homework.
- Add assignments manually.
- View due dates, days remaining, urgent assignments, and the next upcoming deadline.
- Identify possible same-course, same-date conflicts.
- Download dated assignments as an `.ics` calendar file.
- Represent an uncertain due date as `null` rather than asking Gemini to guess.

## How due dates are determined

The app uses dates stated in the syllabus for exams. For weekly homework without an explicit date, it uses the first Friday on or after the configured semester start date as Week 1's due date, then advances by seven days for each subsequent week. AI-extracted dates should be reviewed against the syllabus.

## Evaluation
Tested against my 4 Fall 2026 NJIT syllabuses (**60 exams and homeworks total**) using `gemini-3.5-flash-lite` with `temperature=0.0` (so outputs are deterministic and reproducible) and JSON output mode. Graded like a quiz on three questions: *Did it find the item? Did it add any junk? Did it get the due date right?*

| Class | Total Items | Found | Extra / Junk | Right Due Date | Completely Correct |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **PHYS 111** | 18 | 18 | 0 | 18 | **18 / 18 (100%)** |
| **CS 100** | 15 | 15 | 0 | 11 | **11 / 15 (73%)** |
| **MATH 111** | 9 | 5 | 0 | 4 | **4 / 9 (44%)** |
| **PSY 210** | 18 | 18 | 0 | 18 | **18 / 18 (100%)** |
| **Total** | **60** | **56 / 60 (93%)** | **0** | **51 / 56 (91%)** | **51 / 60 (85%)** |

* **Exams:** **14 / 14 (100%)** completely right, including leaving all 4 unscheduled final exams blank instead of guessing.
* **No junk:** **0** fake or off-topic items added (100% precision; 93% recall).

### What Went Wrong (9 Mistakes Total)
1. **CS 100 (4 mistakes):** `HW09`–`HW12` were shifted **1 week too late** because a `Midterm Exam 2` row between Week 10 and Week 11 caused the AI to count an extra week.
2. **MATH 111 (4 mistakes):** Chapters 2–5 homework were **missed** because the syllabus lists them by *lecture and section* (e.g., `2.1`, `2.2`) instead of `"Chapter X Homework"`.
3. **MATH 111 (1 mistake):** `Chapter 1 Homework` got a due date (`Sep 4`) even though the syllabus never gave one (should have been left blank).



## Run locally

Requires Python and a Gemini API key.

1. Clone this repository and open its folder.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
