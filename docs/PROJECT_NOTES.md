# Ros Colang — Project Notes

## Current authority

ROS Version 7.1 remains the authoritative published guide. The active inventory contains 512 lexical forms (509 single-word entries and three phrases). Version 7.1 restores the 30-noun category omitted from Version 7.0.

## Version 8.0 working specification

The repository now records an expanded V8.0 working specification in [docs/ROS_V8_0_WORKING_GUIDE.md](ROS_V8_0_WORKING_GUIDE.md). It explains the approved design decisions with use guidance, construction patterns, examples, and open validation notes.

The V8.0 design covers:
- Controlled word-class flexibility with explicit lexicon metadata
- Hyphenated modifier–head compounds; plural marking on the final head only
- Relative clauses reusing `ki`, `sa`, `we`, `wen`, and `ho`
- Content clauses introduced by `na`; direct and indirect speech
- Independent tense in reported clauses and embedded yes/no questions with `na ka`
- Existing conjunctions `i`, `o`, and `ba` used for clause linking
- Proposed progressive particle `nava`; habitual actions remain contextual
- Existing modality forms retained; no automatic expansion of modal verbs
- No question-tag particle; alternatives use `o`; proposed emphasis particle `yama`
- `no` retained as the sole negative marker
- Explicit near/far distinction for `ni` / `na`
- Pronoun clarity, standard punctuation, capitalization, and lexicon registration for new forms

### Boundaries and validation

- Counterfactual conditionals are explicitly deferred and are not specified.
- `nava` and `yama` are proposed V8.0 forms and need entries in the V8.0 lexicon.
- Complex relative-clause examples need readability validation.
- Exact compositional templates for negative meanings such as nobody/nothing/nowhere remain open.
- V8.0 has not replaced V7.1 as the authoritative published standard.

## Version 7.1 canonical examples

- `Mi wan aku.` — I want water.
- `Tun pa lo mi domo.` — You all saw my house.
- `Ka li fu ven en dia?` — Will he come during the day?
- `Dube nin ven.` — Some people come.
- `Mula nin be hi.` — Many people are here.
- `Mi ha hune.` — I am hungry.
- `Li ha goso.` — She is joyful.
- `Mi be sadi.` — I am sad.
- `Li be iga.` — He is angry.
- `Mi kapu go.` — I can go.
- `Nehi nin be hi.` — Nobody is here.
- `Mana dia be ma bon da hodi.` — Tomorrow's day is better than today.
- `Li be ma gura da mi.` — He is bigger than me.
- `Mi domo be gura.` — My house is big.

## Creator-confirmed conventions

- “Ros” is the one stated exception to the syllable pattern.
- Vowels are `a, e, i, o, u`; consonants are `p, t, k, b, d, g, m, n, s, f, h, l, r, w, y`.
- Syllable pattern: `(C)V(n)`; vowel-initial words are legal.
- Stress falls on the penultimate syllable.
- Feeling nouns use `ha`; `sadi` and `iga` are adjectives used with `be`.
- `liwe` means light in weight; `lumi` means light in brightness.
- Version 7.1 vocabulary and rename decisions remain unchanged.

## Editorial cautions

Preserve creator-supplied vocabulary and examples. Do not silently alter spellings or invent grammar. New forms must be registered and version-labelled. V8.0 working rules must not be described as official V7.1 rules.
