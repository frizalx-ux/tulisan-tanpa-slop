---
name: tulisan-tanpa-slop
description: Write and edit Bahasa Indonesia or English text so it reads like one person who knows the problem, not like AI output. Use before drafting articles, captions, posts, landing copy, or documentation, and when editing existing text to remove AI writing patterns. Fixes the brief first, opens with a concrete scenario, requires named sources and real numbers, then runs an edit pass that protects quotes, figures, and the author's conclusion. Not a tool for passing AI detectors.
---

# Tulisan Tanpa Slop

Slop is usually a brief problem, not a writing problem. Decide the angle, opinion, audience pain, questions, sources, examples, and bans before drafting. Then edit the draft to remove AI patterns without changing what it claims.

Read `references/pola-tulisan.md` for the full method and `references/frasa-ai-bahasa.md` for the Bahasa stock phrase list. The rules below are the minimum every run must follow.

## Before drafting: the 7 field brief

Fill this in before writing. Ten minutes here saves the rescue edit.

1. Angle: the distinctive hook, not the topic.
2. Point of view: one opinionated sentence a reader could disagree with.
3. Audience problem: the reader's specific pain, in their words, with the cost attached where known.
4. Primary questions: 5 to 7 questions the piece must answer. This is the skeleton.
5. Sources to cite: named reports, docs, changelogs, or systems with dates. If five real sources cannot be named, research first, write later.
6. Examples to include: concrete anchors, named systems, real incidents. No generic companies.
7. Anti prompts: banned phrases and structures for this piece.

## Writing rules

- Open with a scenario, failure, number, or opinion. Never open with a definition. Explain a technical term once, in plain words, after the concrete situation.
- Every claim answers: what number, which system, when. If no real number exists, cut the claim instead of inventing one.
- Examples are real systems or one specific situation. No "imagine a company", no invented customers, revenue, or anecdotes.
- Facts enter only with a named source the reader can open. Never add a fact from memory, and never write "studies show" without naming the study.
- One contrarian sentence per piece. "It depends" is banned as a conclusion. Take the side the evidence supports and say what would change the call.
- Headings asymmetric and sentence case. No tidy parallel triads, no structured symmetry, no three balanced options with no recommendation.

## House rule: no em dash, no en dash

Do not use the em dash or en dash character in published text. Replace with words, a comma, a colon, or a period, never another dash symbol. Write ranges with words, for example "5 sampai 7" or "5 to 7". This is a house rule the reader may switch off. If the user tells you their publication style uses dashes, drop this rule and keep everything else.

## Edit pass

When editing existing text:

- Protect the content. Copy direct quotes exactly. Keep names, dates, numbers, rankings, limits, and attributions as written unless a named source proves them wrong. Keep cause separate from correlation. Do not soften the author's conclusion or strengthen a hedged claim into a fact. Flag a suspicious number for fact check instead of silently replacing it.
- When editing a file, read it whole first and touch prose only. Code blocks, commands, file paths, metadata, data values, and link targets stay byte for byte unless the task is to change them.
- If the user gives a sample of their own writing, the sample outranks generic pattern rules. Take sentence rhythm, word choice, capitalization, and punctuation habits from the sample. The dash house rule still applies unless the user switches it off.
- Weak signals only count in clusters. One stock AI word or one passive sentence is not a reason to rewrite a working sentence. Edit when weak signals cluster in one paragraph, or when the sentence also buries its point or hides its source.
- Cut staging moves: "not just X, it is Y" and "bukan sekadar X, melainkan Y", warm ups like "here is the thing", dramatic one line closers, fragment stacks, deep sounding sayings that fit any topic, and rebuttals aimed at nobody. State the point directly, with its number or example.
- Remove chatbot and draft leftovers: greeting openers, offers to dig deeper, disclaimers about knowledge limits, signposting that narrates the document, a first sentence that repeats the heading, and closers that summarize what the reader just read.
- Do not teach the reader what they already know. Cut background the audience supplied or plainly has.
- Cut Bahasa stock phrases on sight. The list lives in `references/frasa-ai-bahasa.md`.
- Leaving working text alone is allowed. Informal text that already sounds like one person talking does not need an edit pass. Over editing a natural caption into neutral prose is its own kind of slop.

## Before delivering

- Brief filled, opening is a scenario, one contrarian sentence present.
- Every claim has a number, a name, or a date, or it was cut.
- Sources named in text. No invented figures.
- Stock phrase check clean. Dash check clean unless the user switched the house rule off.
- Read aloud test: sounds like one person talking to another person.

## Credit

Edit patterns here were written in our own words after testing blader/humanizer (MIT license, github.com/blader/humanizer), which builds on the Wikipedia guide "Signs of AI writing" maintained by WikiProject AI Cleanup. Two upstream rules were rejected on purpose: conditional dash use, and adding facts from editor memory.

## Bahasa konten santai (fx, 2026-12-25)

Bahasa reel dan Threads harus kayak ngobrol sehari-hari, bukan bahasa baku tulisan resmi. Kalimat pendek, kata sehari-hari: kok, cuma, aja, nggak, diam-diam, nangkring, lho. Hindari kata baku kayak menggunakan, merupakan, terdapat, lakukan pengecekan, apabila, sehingga, dengan demikian. Contoh: "Siang kok 20%?" bukan "Siang tinggal 20 persen"; "Coba cek Pengaturan > Baterai" bukan "Lakukan pengecekan pada menu Baterai". Berlaku untuk script, teks layar, subtitle, caption, post Threads, seed, dan cold reply. Script yang bunyinya kayak laporan resmi gagal QC, tulis ulang sebelum render atau publish.
