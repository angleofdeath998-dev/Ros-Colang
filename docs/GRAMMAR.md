# ROS — Grammar and Sound System

## Version authority

**Version 8.0 is the active ROS grammar.** The V7.1 rules below form its inherited foundation, with the V8.0 changes and additions specified in this document and the [integrated V8.0 guide](ROS_V8_0_WORKING_GUIDE.md). The historical V7.1 source remains unchanged for reference.

## 1. Sounds and spelling

- Vowels: `a e i o u`.
- Consonants: `p t k b d g m n s f h l r w y`.
- Syllable pattern: `(C)V(n)`. A syllable has one vowel, may begin with one consonant, and may end in `n`. Vowel-initial syllables are legal (`ama`, `oko`, `ide`).
- Stress falls on the second-to-last syllable.
- Each letter has one sound, spoken as written.
- Exception: `Ros` is the only stated exception to the syllable pattern.

## 2. Word order and particles

Word order is subject, verb, object (SVO). There is no grammatical gender, no article, and no verb conjugation.

Particles go before the verb:
- `pa` — past
- `fu` — future
- `no` — not
- `ye` — let's

A negative past or future is `pa no` or `fu no`. The present has no tense particle.

`ka` at the start makes a yes/no question. Question words (`ki`, `sa`, `we`, `wen`, `ho`) stay where the answer would go. `po sa` means why.

`pele` means please. Commands use a bare verb: `Ven hi, pele.` Don't: `No go!`

`be` links a subject to a noun, adjective, name, or feeling: `Li be sensi.` / `Mi be feli.` / `Li be taka.`

Verb chains: `kapu` (can), `deba` (must), and `wan` (want) take a bare verb: `Mi kapu go.` `Mi deba kan.` `Mi wan ven.`

Time words go at the start of the sentence: `Ayi mi pa lo amiko.`

## 3. Plurals

Only nouns and personal pronouns take plural marking:
- Personal pronouns add `-n`: `mi → min`, `tu → tun`, `li → lin`.
- Nouns not ending in `n` add `-n`: `babi → babin`.
- Nouns ending in `n` add `-in`: `nin → ninin`.
- Verbs, prepositions, and demonstratives `ni` and `na` never take plurals.
- After a number or quantifier, the noun stays singular: `dua babi`, `dube nin`.

Derived pronoun forms `min`, `tun`, and `lin` are not separate base lexicon entries.

## 4. Possession

The owner comes first, with no particle: `mi domo` (my house), `amiko nami` (the friend's name).

## 5. Adjectives and comparison

In a phrase, the adjective follows the noun: `domo gura`. As a predicate, keep `be`: `Domo be gura.` / `Li be taka.`

- More: `ma`
- Less: `me`
- Than: `da`
- As: `kuma`

Examples:
- More than: `Li be ma gura da mi.`
- Less than: `Li be me gura da mi.`
- As…as: `Li be gura kuma mi.`
- Superlative: `be + ma + adjective + da tota`: `Ni buku be ma bon da tota.`

## 6. Numbers

`sero` 0, `uni` 1, `dua` 2, `tiga` 3, `kuwa` 4, `pano` 5, `seki` 6, `sapa` 7, `oto` 8, `nobi` 9, `deka` 10, `kenta` 100, `mili` 1000, `hafu` half.

- Teens: `deka + digit`; 11 = `deka uni`.
- Tens: `digit + deka`; 20 = `dua deka`; 21 = `dua deka uni`.
- Hundreds: `digit + kenta`; 200 = `dua kenta`.
- Descending place values: 350 = `tiga kenta pano deka`.
- Order matters: `deka dua` = 12; `dua deka` = 20.

## 7. Prepositions and quantifiers

Prepositions: `en` in/at, `su` on, `de` of, `ko` with, `te` to, `da` from/than, `bepu` by, `atu` after, `fore` before, `gewi` through, `rudo` around, `ewa` over, `sin` without, `po` for, `sobe` about, `baho` under, `enti` between.

Phrases: `te indo` (into), `da afu` (out of).

Quantifiers: `dube` some/any, `kada` each, `nehi` none, `tota` all/every, `mula` many. They go before a singular noun: `Dube nin ven.` / `Nehi nin be hi.`

`mula` and `tota` are quantifiers only, not adjectives.

## 8. Feeling words

Feeling nouns used with `ha`: `goso` (joy), `doli` (pain), `hune` (hunger), `sede` (thirst), `pudo` (shame), `obo` (pride), `fida` (trust), `sope` (surprise). Examples: `Mi ha hune.` / `Li ha goso.`

Feeling adjectives used with `be`: `sadi` (sad), `iga` (angry). Examples: `Mi be sadi.` / `Li be iga.`

## 9. Vocabulary decisions

- `liwe` is light in weight; `lumi` is light in brightness.
- “Kill” is the phrase `fa mo`; standalone `mata` is retired.
- Retired standalone forms: `sensa`, `nuwe`, `mati`, `kami`, `mata`.
- Current forms: `tidi` news, `wiso` meaning, `hiru` morning, `rimu` paper, `ewa` over, `pemu` allow, `guyo` help, `tawo` hair, `yade` weak, `yafi` arm, `dumi` grass, `kemu` seed, `fepo` decide, `tapu` stop.

## 10. Count audit

The active inventory contains 512 lexical forms: 509 single-word entries and three multiword phrases (`te indo`, `da afu`, and `fa mo`).

## Version 8.0 sound and spelling additions

- The V7.1 consonant inventory above remains unchanged in this historical foundation.
- V8.0 adds **v**: `p t k b d g m n s f h l r w y v`. This resolves the inherited mismatch that V7.1 already contains `ven` (“come”) although `v` is absent from its listed consonants.
- V8.0 working spellings: `sugi` (“dirty”), replacing `suji`; and `unba` (“shadow”), replacing `umba`.

## Version 8.0 working extension

See [ROS Version 8.0 — Integrated Expanded Working Guide](ROS_V8_0_WORKING_GUIDE.md) for explanations, usage conditions, patterns, and examples for the approved V8.0 working decisions. It covers word-class metadata, compounds, relative and content clauses, reported speech, conjunctions, progressive aspect, emphasis, demonstrative distance, negation policy, reference, punctuation, and lexicon registration. Counterfactual conditionals remain deferred. V8.0 is the active standard; V7.1 is retained as historical source material.


## Version 8.0 approved grammar additions

### Counterfactual conditionals — `vu`

`vu` is the counterfactual/irrealis particle. It follows an optional tense particle and precedes `no`, `nava`, and the lexical verb.

**Order:** `(pa/fu) + vu + no + nava + verb`. Tense is optional.

- `Se mi vu ha dina, mi vu bu domo.` — If I had money, I would buy a house.
- `Se tu pa vu ven, mi pa vu lo tu.` — If you had come, I would have seen you.
- `Mi pa vu no lo tu.` — I would not have seen you.

Use `se` to introduce the conditional clause. Mark counterfactuality with `vu` in each clause independently. Ordinary open or future-possible `se` conditionals do not require `vu`.

### Sentence-initial adverbs

Adverbs may appear at the beginning of a sentence, before the subject, alongside the existing sentence-initial time-expression convention.

- `Denu mi fu lo tu.` — I will see you again.
- `Yete li be hi.` — He is still here.

When both a sentence adverb and a time expression occur, use sentence adverb + time expression + subject as the default order.

### Place and manner nouns

- `pare` — place [noun]
- `wayo` — way/manner [noun]

These nouns support place and manner relative clauses:

- `Pare we mi wi be hi.` — The place where I live is here.
- `Wayo ho li fa ni be bon.` — The way he does this is good.
- `Mi wan go te dube pare.` — I want to go somewhere.

### Reciprocal and reflexive pronouns

- `mutu` — each other [reciprocal pronoun]
- `oti` — self [reflexive pronoun]

They do not take the personal-pronoun plural suffix.

- `Li lo oti.` — He sees himself.
- `Lin lo mutu.` — They see each other.

### Sentence-adverb vocabulary and word-class notes

Adverbs are sentence-initial when used as sentence-level modifiers. The entries `tiro` (early) and `dewo` (late) are adjectives, not adverbs.

## Version status

V8.0 is the active version. The original V7.1 guide is retained unchanged as a historical source; its inherited rules remain in force except where V8.0 explicitly modifies or extends them.
