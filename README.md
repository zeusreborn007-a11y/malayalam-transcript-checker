# Malayalam Transcript Checker

A reusable AI skill for checking written Malayalam and Malayalam-English transcripts. It flags clear spelling mistakes, speaker-label issues, and number-format violations. It preserves dialect and meaning and does not guess speakers.

## Use the skill

- In a skill-enabled tool, install the `malayalam-transcript-checker` folder as a skill and invoke it by name. The folder only needs `SKILL.md`.
- To run it manually in ChatGPT, start a fresh chat, paste the contents of [SKILL.md](malayalam-transcript-checker/SKILL.md), and say “Apply these instructions to the transcript below.” Paste the transcript below a separate heading, with optional style rules above it.
- Use only transcripts you have permission to share. No client material is included here.

## Example run

This is an original, fictional practice transcript, not a recording or client transcript. The output below came from applying the skill instructions in ChatGPT as a text-only walkthrough; it was not a test of automatic skill installation or activation.

**Style rules:** Use [S1] and [S2]. Write whole-number quantities in Malayalam words; keep times and codes as written. Report in English.

**Input**

```text
[00:01] [s1] എനിക്ക് 3 tickets വേണം.
[00:04] [S3] pickup code 0427 ആണ്.
[00:06] [S2] നമുക്ക് 5:30-ന് പോവാം.
```

**Output**

```text
Line 1 — Fix
Original: [00:01] [s1] എനിക്ക് 3 tickets വേണം.
Corrected: [00:01] [S1] എനിക്ക് മൂന്ന് tickets വേണം.
Reason: The allowed label is uppercase [S1], and the supplied rule writes whole-number quantities in Malayalam words.

Line 2 — Review
Original: [00:04] [S3] pickup code 0427 ആണ്.
Reason: [S3] is not on the allowed list. Verify the speaker against the audio or source notes.
```

The timestamp and pickup code remain untouched. The third line is clean and is not repeated.

## Testing notes

See [TESTS.md](TESTS.md) for three inputs, expected checks, and the walkthrough outputs. During review, I narrowed the number rule to the types explicitly covered by the user's style guide. That prevents a request like “write whole-number quantities in words” from altering pickup codes and times. I also separated **Fix** from **Review** so an invalid speaker label can be flagged without assigning a speaker.
