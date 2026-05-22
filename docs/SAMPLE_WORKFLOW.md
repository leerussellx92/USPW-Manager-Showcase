# Sample Workflow

This is a sanitized example of the kind of workflow USPW Manager supports. It uses fictionalized data and does not include private save output.

## 1. Show Intake

The user starts with a raw results source, such as:

```text
Show: Example TV Episode
Date: Week 3, August
Segment 1: Opening promo
Match 1: Worker A defeated Worker B
Segment 2: Backstage interview
Main Event: Worker C defeated Worker D
Overall Rating: 82
```

USPW Manager parses the source and presents a review screen.

## 2. Review Before Save

The user checks:

- show name
- date
- segment order
- match winners
- ratings
- parser warnings
- missing or suspicious fields

Nothing becomes permanent until the user saves the reviewed show.

## 3. Past Shows Archive

After save, the show is grouped into a Past Shows library. The archive can show the latest run, past analyses, and available metadata.

## 4. Analysis Wizard

The user selects a saved show and runs analysis. Because the analysis reads from saved data, the result is tied to a known source instead of an ad hoc text paste.

## 5. Corrections

If something is wrong, the user can use an edit workflow to correct the saved show record before rerunning analysis.

## 6. Long-Term Value

The important outcome is continuity:

- less manual searching through old notes
- fewer repeated booking beats
- clearer show history
- safer separation between source data, generated output, and reviewed archive records

