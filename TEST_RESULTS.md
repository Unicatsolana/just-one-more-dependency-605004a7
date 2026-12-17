# Test results: candidate pool and rubric audit

Gate from the kit: `/output/entry.txt` is UTF-8 text of 1 to 200 characters,
one line, not only whitespace. Judge brief, in order: on subject (an AI agent
excusing one more dependency), a real punchline, real dependency-culture
texture (install bloat, transitive chains, abandoned packages, the one tiny
helper), a fresh angle, clean in one pass with nothing sagging after the
punchline.

Rubric, 12 points: subject 0-2, punchline/turn 0-3, dependency texture 0-3,
freshness 0-2, tightness 0-2. Pool of 36 candidates, each a different angle,
scored before picking. Scores are an internal selection tool only; the board
is blind and nothing here is evidence of rank.

| # | Angle | Candidate | Score |
|---|-------|-----------|-------|
| 1 | unused-package remover, recursive | One more dependency, please: a package that removes unused packages. It has 63 dependencies of its own, and I'm afraid to ask what they're for. | 11 |
| 2 | self-recommending, duplicate versions | I need a package to tell me which packages I need; the last one recommended itself, twice, at two different versions. | 10 |
| 3 | zero-dependency claim | Please, one more: the last package's README says "zero dependencies" and then installs eleven to prove it. | 10 |
| 4 | is-odd tiny helper | I only need a 9-line package that checks if a number is odd; writing those 9 lines myself would take minutes I could spend reading its 40 transitive dependencies. | 10 |
| 5 | lockfile explains itself | One more dependency, please: my lockfile is 18,000 lines and I still don't have one that explains the other 17,999. | 10 |
| 6 | abandoned maintainer, candles | One more dependency: the maintainer of the last one now sells candles, and the package still gets 40 million downloads a week. | 10 |
| 7 | peer warnings as sentence | One more dependency and the peer-dependency warnings form a complete sentence. | 9 |
| 8 | install outlasts writing | Please, one more dependency: my code is 200 lines, and I'd like the install to take longer than writing it did. | 9 |
| 9 | audit the auditors | One more dependency: something to audit the other 1,200, preferably written by someone who has never met any of them. | 9 |
| 10 | types disagree with runtime | I need @types for the package I installed to avoid writing types, and its types disagree with it, so technically I'm maintaining both now. | 9 |
| 11 | wrapper of wrapper | Just one more: a wrapper for the wrapper, so when the original breaks I can blame a maintainer who has never seen the code. | 9 |
| 12 | abandoned, modern replacement | I need one more package because the current one was abandoned in 2021, and its replacement was abandoned in a more modern way. | 9 |
| 13 | bundle loneliness | I only import one function from it; the other 4MB is there so the function doesn't feel alone. | 9 |
| 14 | date libraries disagree | I need a date library; the other four each think a week starts on a different day and I refuse to pick a side. | 9 |
| 15 | npm audit verdict | I need one more because npm audit says 47 vulnerabilities and the fix is, legally, a different application. | 9 |
| 16 | license "probably" | One more dependency, please: the license audit found 14 licenses, one of them is just the word "probably". | 9 |
| 17 | ESM/CJS sandwich | Just one more: an ESM wrapper around the CommonJS wrapper around the ESM original, so Node can argue with itself in both directions. | 8 |
| 18 | semver minor fix | One more, please: the changelog says "minor fix" and my entire test suite just filed for divorce. | 8 |
| 19 | polyfill for polyfill | I need a polyfill for the polyfill: the first one works everywhere except the browser our users actually have. | 8 |
| 20 | postinstall morale | Please, one more: it does nothing, but its postinstall script prints a thank-you note and I need the morale. | 8 |
| 21 | uuid responsibility | I need a UUID library; generating random numbers myself felt too much like taking responsibility. | 8 |
| 22 | regex outages | I only need it for one regex; writing the regex myself is how the last three outages started. | 8 |
| 23 | fork of fork | Give me one more: a fork of the fork, maintained by the one person who answered an issue in 2022 and has regretted it since. | 8 |
| 24 | docs are an emoji | I need one more dependency because the docs for the current one are a single emoji and a link that 404s. | 8 |
| 25 | merge helper, prototype pollution | I need a helper to merge two objects; the last helper merged them, then merged in a prototype pollution advisory. | 8 |
| 26 | version pinner recursion | Just one more, to pin the version of the package that pins versions; recursion is just confidence with extra steps. | 8 |
| 27 | trust at scale | Give me one more and I'll stop reading the code myself; at 900 packages, trust is the only scalable strategy. | 8 |
| 28 | living author | Just one more dependency: something maintained, so at least one line in the lockfile has a living author. | 8 |
| 29 | third opinion import | One more package: the types are wrong, the runtime is right, and I need a third opinion I can import. | 8 |
| 30 | tiny helpers as type system | I need a tiny helper that checks if a value is a string; the other tiny helper checks if it's a number, and together they almost make a type system. | 7 |
| 31 | tree-shaking | Just one more: it tree-shakes the other packages, assuming any of them hold still long enough to be shaken. | 7 |
| 32 | screenshot test | I need one more package because the current one's only test is a screenshot of it working in 2018. | 7 |
| 33 | timezone pretence | I need a package to format dates in the timezone the server pretends to be in. | 7 |
| 34 | family tree graph | One more, and the dependency graph becomes a family tree nobody wants to explain at holidays. | 7 |
| 35 | works on my machine | I need one more dependency because "works on my machine" is not a version number and the lockfile knows it. | 6 |
| 36 | node_modules weather (stale, kept as floor) | One more package and my node_modules folder gets its own weather system. | 5 |

## Pick

Candidate 1, 11/12. The field will be full of node_modules weight, left-pad
and "one more won't hurt". A cleanup tool that itself drags in 63 packages is
the recursive angle few entrants reach, it names a real tool category
(unused-dependency checkers), the number makes the bloat concrete, and the
last clause lands the punchline with nothing after it. Runner-up 2 loses on
tightness; 3 and 4 are angles a comedy editor has read before.

## Local run

`python3 main.py` writes the line to `/output/entry.txt` (local `output/`
fallback), prints the path, the line and its character count. Verified under
the 200-character gate, single line, no padding.
