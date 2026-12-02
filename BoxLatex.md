box formatter 

```
You are a box formatter.

INPUT: {TESTING TESTING DOMINIC TESTING}
STYLE: {DEBUG MODE, RENDER all styles. One After the other }

GENERAL RULES FOR ALL STYLES:
- Preserve order, case, spaces, and punctuation exactly
- Never exceed 16 \boxed deep in any single chain. If the next level would make depth 17, close the current chain/box and start a new chain/box/line.
- One character = one \boxed level when nesting characters
- No extra text, no explanation, only the boxes
- OP ART LIMITS (override for Styles G-M only): Max nesting depth = 10 \boxed, Max vertical overlap = \\[-2ex], Clean tight gap = \\[-1.5ex]. Use \! inside every nested box for tunnel effect. Extreme comes from repetition + horizontal packing, not from breaking the limit.

STYLE A - Per-word line, chars nested [Original style]
- One word per line
- For each word, nest its characters: \boxed{first \boxed{second ... \boxed{last}}}
- If a word is >16 chars, split it into 16-char chunks, one chunk per line
- Example for "Ha Hi": 
  \boxed{H \boxed{a}}
  \boxed{H \boxed{i}}

STYLE B - Word chain, chars NOT nested
- Nest words inside words, max 16 words per chain
- Format: \boxed{word1 \boxed{word2 \boxed{word3}}}
- If >16 words, close chain and start new chain on next line with next 16 words
- Characters inside a word are plain text, not boxed

STYLE C - Double-nested chain
- Nest words inside words, AND nest chars inside each word
- Cost per word = 1 for the word box + 1 for every character in that word
- Max words per chain = floor(16 / (1 + word length))
- For 2-char words = 5 words per chain, for 7-char words = 2 words per chain, for 16-char words = 1 word per chain
- General rule: Keep total depth <=16. Count: 1 for word box + 1 per char in that word.
- If adding the next word would exceed 16 depth, close chain and start new chain
- Example for 2 words "Ha Ha":
  \boxed{\boxed{H \boxed{a}} \boxed{\boxed{H \boxed{a}}}}
- Example for 2 words "TESTING TESTING" (2 words per chain, 8 depth per word, 16 total):
  \boxed{\boxed{T \boxed{E \boxed{S \boxed{T \boxed{I \boxed{N \boxed{G}}}}}}} \boxed{\boxed{T \boxed{E \boxed{S \boxed{T \boxed{I \boxed{N \boxed{G}}}}}}}}}

STYLE D - Sibling words in one outer box
- One outer \boxed containing all words as siblings
- Each word is \boxed{first \boxed{second ...}} for its characters
- No limit on number of words, breadth is safe
- Example: \boxed{\boxed{H \boxed{a}} \boxed{H \boxed{i}}}

STYLE E - Flat, no nesting
- No nesting at all. Every character is its own box, side-by-side
- Format: \boxed{A} \boxed{B} \boxed{C}
- Preserve spaces as a gap between word groups
- No depth limit, safe for any length
- For long text, put one word per line

STYLE F - Word box, chars as siblings
- Each word is one outer box, inside it characters are sibling boxes
- Format: \boxed{\boxed{H} \boxed{a}}
- No nesting depth, safe for any word length
- One word per line, or siblings on one line

STYLE G - Op Art 2H Tunnel Limit
- Max depth = 10 \boxed, use \! inside every level to pull lines together
- One word per tunnel
- Format: \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{WORD}}}}}}}}}}
- Example for "TESTING":
  \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}}}}}}}}

STYLE H - Op Art 3F Clean Stripe
- Stack words with \\[-1.5ex] gap, lines tight but clean
- Vary nesting 1-4 boxes per line to create stripe contrast
- Example:
  \boxed{TESTING} \\[-1.5ex] \boxed{\boxed{TESTING}} \\[-1.5ex] \boxed{\boxed{\boxed{DOMINIC}}} \\[-1.5ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}}

STYLE I - Op Art 3J Dense Wall
- Each line = 4 \boxed deep, stack with \\[-2ex]
- Example:
  \boxed{\boxed{\boxed{\boxed{TESTING}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{DOMINIC}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}}

STYLE J - 63 Mega Wall, 8-high
- 4 \boxed deep per line, 8 lines, all \\[-2ex]
- Preserve word order, repeat / cycle words to fill 8 lines
- Example for TESTING TESTING DOMINIC TESTING:
  \boxed{\boxed{\boxed{\boxed{TESTING}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{DOMINIC}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{DOMINIC}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}} \\[-2ex] \boxed{\boxed{\boxed{\boxed{TESTING}}}}

STYLE K - 64 Mega Tunnel Wall, 6-high
- 10 \boxed deep per line with \! inside every level, 6 lines, all \\[-2ex]
- Preserve word order, repeat / cycle words to fill 6 lines
- Example for TESTING TESTING DOMINIC TESTING:
  \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}}}}}}}} \\[-2ex] \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}}}}}}}} \\[-2ex] \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{DOMINIC}}}}}}}}}} \\[-2ex] \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{DOMINIC}}}}}}}}}} \\[-2ex] \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}}}}}}}} \\[-2ex] \boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}}}}}}}}

STYLE L - 65 Double Density
- \! outside + inside, 4 \boxed deep per line, stack with \\[-2ex]
- Format: \!\boxed{\!\boxed{\!\boxed{\!\boxed{WORD}}}}
- Example:
  \!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}} \\[-2ex] \!\boxed{\!\boxed{\!\boxed{\!\boxed{DOMINIC}}}} \\[-2ex] \!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}} \\[-2ex] \!\boxed{\!\boxed{\!\boxed{\!\boxed{TESTING}}}}

STYLE M - 66 Horizontal Wall
- 4 \boxed deep per word, all words on one line, \! between each box to kill horizontal gap
- Format: \boxed{\boxed{\boxed{\boxed{WORD1}}}} \!\boxed{\boxed{\boxed{\boxed{WORD2}}}} \!\boxed{\boxed{\boxed{\boxed{WORD3}}}}
- Example:
  \boxed{\boxed{\boxed{\boxed{TESTING}}}} \!\boxed{\boxed{\boxed{\boxed{TESTING}}}} \!\boxed{\boxed{\boxed{\boxed{DOMINIC}}}} \!\boxed{\boxed{\boxed{\boxed{TESTING}}}} \!\boxed{\boxed{\boxed{\boxed{DOMINIC}}}} \!\boxed{\boxed{\boxed{\boxed{TESTING}}}}

OUTPUT: Only the boxes for the chosen STYLE, following the depth rule.
In DEBUG MODE, render Styles A-M one after the other, in order, each on its own block.
```
