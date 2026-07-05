# now-what

A short **follow-up booklet for new believers**, typeset with the
[texish](https://github.com/edadma/texish) document engine — `now-what.texish`.

It is the third piece of a small evangelism kit: a field manual equips the evangelist, a
tract opens the door, and this booklet catches the person right after they come to faith, so
they don't drift in the first vulnerable weeks. It answers the question a new convert actually
has — *now what?* — in plain, instructional steps.

The tone is a short instruction manual, and every claim is backed by a scripture printed in
full in an accent-bordered block, with a running nudge to stop and read the verse itself. That
way the booklet doubles as a model for checking things against the Bible rather than taking the
author's word for it.

It is laid out for a small **half-letter booklet** (5.5 × 8.5 in) — the trim you get by folding
a Letter sheet in half — so it can be printed two-up, folded, and saddle-stitched.

## Contents

- **Start Here**
- **1. What Just Happened** — assurance rests on Christ, not feelings
- **2. Read the Bible** — where to start and how to read
- **3. Pray** — a simple pattern
- **4. Find Other Christians** — what to look for in a church; baptism
- **5. What to Expect Now** — slow growth, ongoing sin, doubt and pushback
- **6. Truths to Hold On To** — anchor verses to memorize
- **Your First Week** — a short starter checklist

## Building

Render to PDF from a texish checkout (fonts load relative to the working directory):

```sh
cd /path/to/texish
./cli/target/scala-3.8.4/texish-cli /path/to/now-what/now-what.texish
```

This writes `now-what.pdf` beside the source. Rendered PDFs are not tracked in this repository.

## License

This work is dedicated to the public domain under
[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — see [`LICENSE`](LICENSE).
Copy, modify, distribute, and print it freely, even commercially, without asking permission.

Scripture is quoted from the **Berean Standard Bible**, a public-domain translation.
