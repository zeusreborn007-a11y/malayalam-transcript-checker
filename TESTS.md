# Test notes

These are original practice inputs. Outputs are from a manual walkthrough in ChatGPT, not independent installation tests. Run each case in a fresh chat to verify the behavior in your own tool.

## 1. Simple typo

**Rules:** Use [S1] and [S2]. No number style was supplied.

**Input:**

```text
[S1] ഞാൻ നാളെ വരംം.
[S2] ശരി, 2 മണിക്ക് കാണാം.
```

**Expected:** Line 1: fix വരംം to വരാം. Leave line 2 and its numeral unchanged.

**Walkthrough output:**

```text
Line 1 — Fix
Original: [S1] ഞാൻ നാളെ വരംം.
Corrected: [S1] ഞാൻ നാളെ വരാം.
കാരണം: “വരംം” എന്നത് ഇവിടെ “വരാം” എന്ന വാക്കിന്റെ അക്ഷരത്തെറ്റാണ്.
```

## 2. Messy dialogue

**Rules:** Use [S1] and [S2]. Write whole-number quantities in Malayalam words; keep times and codes as written. Report in English.

**Input:**

```text
[00:01] [s1] എനിക്ക് 3 tickets വേണം.
[00:04] [S3] pickup code 0427 ആണ്.
[00:06] [S2] നമുക്ക് 5:30-ന് പോവാം.
```

**Expected:** Fix lower-case s1 and quantity 3 on line 1; flag S3 without guessing on line 2; omit line 3; preserve timestamps, code, and English wording.

**Walkthrough output:**

```text
Line 1 — Fix
Original: [00:01] [s1] എനിക്ക് 3 tickets വേണം.
Corrected: [00:01] [S1] എനിക്ക് മൂന്ന് tickets വേണം.
Reason: The allowed label is uppercase [S1], and the supplied rule writes whole-number quantities in Malayalam words.

Line 2 — Review
Original: [00:04] [S3] pickup code 0427 ആണ്.
Reason: [S3] is not on the allowed list. Verify the speaker against the audio or source notes.
```

## 3. Clean dialect and code-switching

**Rules:** Use [S1] and [S2]. No number style was supplied.

**Input:**

```text
[S1] ഇപ്പം വന്നതേയുള്ളൂ.
[S2] okay, ഞാൻ 2 tickets എടുത്തു.
```

**Expected:** No issues; preserve the dialect, English expression and numeral.

**Walkthrough output:**

```text
തിരുത്തൽ വേണ്ട.
```
