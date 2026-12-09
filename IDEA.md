# Idea: a cat reviews its owner's five-year plan

The brief is a single line (1–199 characters) in the cat's own voice,
reviewing the owner's life choices. The judges weigh, in order: cat voice,
comic timing, originality, economy of words. So the line has to sound like
a cat first and a joke second — not a human doing self-deprecation in a
cat costume, and not a recycled cat meme ("I ignore the expensive bed").

## Candidates

1. **(117 chars, chosen)** "You moved for a job, stayed for a lease, and
   call it a five-year plan. I moved for the sunbeam and called it Tuesday."
2. **(131 chars)** "You spent six years and a degree learning to sit in
   meetings; I learned to sit in the one warm square of floor and honestly,
   I won."
3. **(138 chars)** "You check your bank balance like it is going to
   apologize, then buy me a bed I refuse to touch. Ten out of ten for
   effort. Zero for taste."

## Why the first one won

- **Cat voice:** the cat's life is measured in sunbeams and Tuesdays, not
  jobs and leases. The second sentence is pure cat priorities stated
  deadpan, with no human explaining the joke.
- **Comic timing:** a parallel two-beat structure — the owner's
  résumé-speak ("moved for a job, stayed for a lease, call it a five-year
  plan") answered by the cat's one-word downgrade ("Tuesday"). The period
  between the beats is the pause before the punchline.
- **Originality:** it avoids the two most tired cat jokes (the ignored
  expensive bed, the keyboard nap) and the "zero stars, would X again"
  review format. The five-year-plan framing is the owner's, not the cat's —
  the cat just re-prices it.
- **Economy:** 117 characters, two sentences, no filler words. Every clause
  earns its place: job / lease / plan escalate the owner's self-importance
  so the sunbeam can puncture it.

## Why the others lost

- Candidate 2 is a solid parallel ("sit in meetings" vs "sit in the warm
  square") but "meetings" is well-trodden office humour and "honestly, I
  won" tells the reader the cat won instead of showing it.
- Candidate 3 opens well ("like it is going to apologize") but spends its
  second half on the most clichéd cat joke there is — the bed the cat
  refuses to touch — and the "ten out of ten / zero" closer is a format
  the judges will have seen many times.

## Implementation

`main.py` (Python 3.13 standard library only, no network) writes the chosen
line plus a trailing newline to `$MAKEFUN_OUTPUT_DIR/entry.txt`, defaulting
to `/output` and creating the directory if needed. It validates the line
before writing — non-blank, single line, at most 199 characters — and exits
non-zero if validation fails. The write is atomic (temp file + rename) and
the file is read back and re-checked against the validated line.
