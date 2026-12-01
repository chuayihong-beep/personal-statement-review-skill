# uk-personal-statement-review

A Claude skill that gives harsh, honest feedback on UK UCAS personal statements for STEM applicants.

It runs three reviewers (a lecturer, an admissions office reader, and an education guidance officer), checks UCAS rules and the language used, and applies a subject track for Maths, Physics, Computer Science, Engineering and other sciences.

## What it does

- Checks length, institution names, spelling and regional English, grammar and originality.
- Flags generic and cliché language, with at least two fixes for each flag.
- Scores the statement from three reviewer views and ranks the consensus issues.
- Produces an action list. It gives feedback only and never writes the statement for the applicant.

## Scope

UK undergraduate applications through UCAS only.

## Installation

Copy the folder into your Claude skills directory, for example `~/.claude/skills/uk-personal-statement-review/`.

## Usage

Paste the statement and say which subject you applied for. If you answered UCAS's preset questions separately, paste them with their question headings.

## Files

- `SKILL.md`: the skill instructions.
- `README.md`: this file.
