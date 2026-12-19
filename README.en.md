# Mémoire de classe
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25426369.svg)](https://doi.org/10.5281/zenodo.25426369)

**From observation to rule: teaching with an AI that doesn't forget your class.**

*Français : [README.md](README.md). The French version is the reference; the method and the example are in French.*

An AI remembers nothing from one conversation to the next. It fills in what it doesn't know about your class and produces worksheets that look good and say little. This method gives it a memory: what you observe in class gradually becomes short, dated rules, kept in a few text files. The AI rereads them before every lesson it helps you prepare.

The method works for any subject. It was born in French as a foreign language, but nothing in it is specific to languages, except one module about the textbook, which you replace.

This is not a finished product. It is a working version that evolves with the classroom.

---

## What a rule looks like

```
C3 · Only the first minutes are teacher-led. Ceiling: 8 minutes
     per lesson, everything done as a whole class included.
     Why: beyond 8', part of the class drops out.
     ✓ Observed: 12' of whole-class time did not hold (class B, 23.11).
     ◆ Decision: ceiling set at 8' (23.11).
```

A rule has an ID (C3), a reason, and a status that says where it comes from: observed in class (✓), decided by the teacher (◆), still to be checked (⚠). What was tried and did not work is kept separately (✗), so it is not tried again. Here, a first ceiling of 10 minutes was dropped.

## Try it without installing anything

You need neither GitHub nor a computer to start.

1. After a lesson, spend three minutes noting what happened: what worked, where the class dropped out, what surprised you. A phone note is enough.
2. Before preparing the next lesson with your AI, paste your notes and ask it to take them into account.
3. When the same thing comes back across several lessons or classes, ask it to phrase it as a short rule, with its reason. Keep these rules in a single document that you paste each time.

That already is the method. The files in this repository help you keep it up over a whole year.

## The problem

Working with an AI over time raises four problems:

- the AI does not remember from one conversation to the next;
- a rule written in two places ends up diverging, and the outdated version wins when it is time to produce;
- an old document left as an example gets imitated, flaws included;
- the AI fills what it doesn't know about your context with assumptions.

## The principle

Three kinds of files, one place for each piece of information.

| File | Contains | Changes |
|---|---|---|
| Project **instructions** | where each rule lives, the order of work, what wins in a conflict | rarely |
| **patterns** | the design rules, like C3 above | when an observation recurs |
| **teaching_context**, one per class | what is true of that class: timetable, rooms, group, field log | when the class changes |

The loop:

1. **Observe.** After the lesson, the teacher notes what happened, in three minutes.
2. **Record.** The observation goes, dated, into the log of the class's teaching_context.
3. **Formalise.** An observation that recurs becomes a patterns rule with a stable ID.
4. **Cite.** Lesson documents cite the ID ("→ C3") instead of copying the rule.
5. **Revise.** A rule is confirmed, reworded or retired. A retired rule leaves a line in its place; its ID is never reused.

Details (in French): [`methode/boucle.md`](methode/boucle.md).

## What it takes

Discipline, above all: taking notes after each lesson. Without classroom observation, the files stay empty. The AI formalises; it does not observe.

And human time. A rule is born from repetition, not from a single lesson. An AI tends to propose updates too quickly; the method has to hold it back.

## Where it comes from

A real case: French as a foreign language, teenagers in commercial vocational training in German-speaking Switzerland. One teacher, one AI (Claude, by Anthropic) used in "projects", that is, spaces that keep files from one conversation to the next. Other AIs offer a similar space.

The method was born in one class in spring 2026. Since August 2026, it has run in parallel in two projects, five classes in all: two beginner classes (A1–A2, textbook *Français.com*) and three more advanced classes (A2 working with a B1 textbook). Both rule files are published, with a comparison of what converges between the two projects, what diverges and what moved from one to the other (in French): [`exemples/convergences.md`](exemples/convergences.md).

The improvement in lessons, both materials and delivery, was clear according to the teacher. It has not been measured.

## What we don't know

- One teacher. Nothing shows that the method holds with another teaching style.
- The effect of the method cannot be separated from the effect of making things explicit: writing down your rules forces you to think them through.
- Tested with a single AI.
- The AI that helped build this system is not a neutral judge of its value.

## Using the files

1. Copy the `gabarits/` (templates) folder.
2. Fill in one teaching_context per class, starting with §0: timetable, rooms, class size, materials.
3. Start from an empty patterns. You can also reuse one of the examples, but then every rule goes back to ⚠ "to be checked", decisions included: these are another teacher's observations and choices, and nothing has been checked in your classroom yet. Some rules are tied to the original case (instructions in German, textbook, two rooms) and need rewriting or removing.
4. Adapt `gabarits/instructions_projet.md`, paste it into your AI project's instructions, and add the files to the project.

teaching_contexts contain data about students: they stay private.

## Contents

```
README.md                  French README (reference)
README.en.md               this file
AGENTS.md                  for an AI reading this repository or applying the method
CHANGELOG.md               how the method evolves, by version
CONTRIBUTING.md            how to take part
methode/boucle.md          the method in detail, and its pitfalls
gabarits/                  empty templates to copy
exemples/patterns_h1.md    the real patterns of the two beginner classes, anonymised
exemples/patterns_h3.md    the real patterns of the three more advanced classes, anonymised
exemples/convergences.md   what converges and diverges between the two projects
```

## Taking part

Welcome: teachers trying it elsewhere, in another subject or at another level; researchers in teaching and learning or in AI in education. Contributions in French, German or English. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

This repository contains no student data, no internal school documents, no textbook excerpts.

## Author

Pierre Vaucher, teacher of French as a foreign language, Switzerland. The rules in the examples cite "Pierre": that is him.

## How to cite

Vaucher, P. (2026). *Mémoire de classe : du constat à la règle, enseigner avec une IA qui n'oublie pas votre classe*. Zenodo. https://doi.org/10.5281/zenodo.25426369

## Licence

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): reuse and adapt freely, credit the source, and share under the same licence.
