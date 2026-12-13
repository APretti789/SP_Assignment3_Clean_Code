# My view on clean code: *a title of your own*

<!--
The template for your report in Assignment 3: copy it to report.md in the root of your repo and write there, never
in this file. Keep the headings. Replace each comment with your text.

You write the report as you go: most exercises end with a step "Your findings on ..." that tells you which chapter
to add a few lines to. Bullets are fine while you work; rewrite them into prose before you hand in.

Every claim about your own work needs evidence that only you have: a commit (its SHA, linked), a line of code, a
number you measured, a mistake you made. A general definition without an example of your own does not count.

doc/writing-the-report.md explains what each part should contain, and how it is graded.
-->

- **Name:** *Alessandro Antonio Pretti Marin*
- **Email:** *aprettimarin@gmail.com*
- **Education program:** *Bachelor Programme in Software Development, TBSE3 2025*
- **Group in Assignment 2:** *Group 42, https://github.com/CatDruid/SPAssignment2*
- **Video:** *link to your video, 5 to 7 minutes*

## 1 What I think clean code is, version 1

Based from past experience, my presuppositions are these. It is simpler to modify and understand programs that facilitate the formation of theories regarding their functioning (Naur, 1992), for this, standarization of formats and modularization comes in handy for another programmer to utilize.

From our experience earlier into the course, Functional Programming offers an example of what makes code more easily testable: few-to-no side-effects, a constrained scope, parametrization, utilizing the composition of functions (thus enabling us to test each separately before testing their composition). 

To this there are metrics that I have stumbled upon in my personal reading such as Cyclomatic Complexity (Richards & Ford, 2020, pp. 80–81) that have rendered an intuition into a number, namely, that long code with a myriad branches within is simply harder to truly analyze. It's harder to ensure all branches are properly tested of a gigantic function, whereas it is a far more feasible task when faced with multiple small functions (this is about code coverage, but it is also in great part about knowing *which* tests to make).

Generally, the KISS principle gets one most of the way there. Each section made small, well-contained, modularized (yet connected in understandable forms and architectures), utilizing consistently-named, descriptive functions and being prefferably loosely-coupled enough as to not have to understand the complete system to understand a part thereof.

## 2 The project and its tools

<!--
How a Python project is set up in the course, and the tools that keep it in order: uv, poe, ruff, pytest, coverage.
Which helped you, which got in your way, and which would you keep in your next project?
-->

### What I did

### An open question

### What I think now

## 3 Unit tests

<!-- Writing tests: what to test, arrange-act-assert, fixtures, parametrize, coverage and what it does not show. -->

### What I did

### An open question

### What I think now

## 4 TDD

<!-- Test-driven development: red, green, refactor, and what it did to your code and the way you worked. -->

### What I did

### An open question

### What I think now

## 5 Code that is hard to test

<!--
Code that was not written to be tested: what made it hard (input, output, randomness, time, globals),
characterisation tests, seams, test doubles and monkeypatch.
-->

### What I did

### An open question

### What I think now

## 6 Clean code

<!-- Names, functions, structure, smells and refactorings: the code you made cleaner, and the rules you broke. -->

### What I did

### An open question

### What I think now

## 7 Metrics

<!-- The numbers from ruff, radon, complexipy and coverage: what they showed, and what they did not. -->

### What I did

### An open question

### What I think now

## 8 Teamwork in Assignment 2

<!--
What you saw of your own and your group's work: what was hard or a challenge, in the code and between you, and a
part of your own work you are pleased with. From your diary and the group's history.
-->

## 9 My own refactoring

<!--
A small refactoring of your own, in this repo: the code before, the tests you put around it first, the steps, and
the code after, measured before and after. Link the commits, and the tags before and after.
-->

## 10 The whole quiz

<!--
For grade 4 and 5: the rest of the quiz after chapter 9, under test and refactored, both bugs fixed test first,
measured before and after. If you aim for grade 3, write "Not done." here.
-->

## 11 What I think clean code is, version 2

<!--
Written last. What you think clean code is now, set next to version 1: what changed, what did not, and why. Point to
the chapters that changed your mind.
-->

## 12 References

- Naur, P. (1985). Programming as theory building. Microprocessing and Microprogramming, 15(5), 253–261
- Richards, M., & Ford, N. (2020). Fundamentals of software architecture: An engineering approach. O'Reilly Media.

<!-- The sources you refer to in the text: at least one from the course and one from outside it. -->
