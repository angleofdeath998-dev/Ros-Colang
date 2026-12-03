# Ros Colang — Project Notes

## Current authority

ROS Version 8.0 is the active standard. Version 7.1 remains the historical foundation and is preserved unchanged as a source record. The active inventory contains 512 lexical forms (509 single-word entries and three phrases). Version 7.1 restores the 30-noun category omitted from Version 7.0.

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

- Counterfactual conditionals are approved with `vu` following optional tense and preceding negation/aspect/verb.
- `nava`, `yama`, and `vu` are approved V8.0 grammar particles.
- Relative markers are fronted at the start of relative clauses; embedded-question words remain in-situ.
- Progressive negative order is `(pa/fu) + (no) + (nava) + verb`; in modal complements, `no` before the modal negates the modal.
- V7.1 `nehi` supports `Nehi nin be hi` (“Nobody is here”); `Nehi kosa` (“Nothing”) is a compositional extension needing validation.
- “Nowhere” still needs a general noun meaning “place”; no form has been coined or approved.
- V8.0 adds `v` to the consonant inventory, resolving the mismatch with existing `ven`.
- Complex relative-clause examples and longer `na` content-clause sequences need readability validation.
- V8.0 is the active standard; V7.1 is retained as historical source material.

### V8.0 spelling and phonology corrections

- `suji` → `sugi` (“dirty”).
- `umba` → `unba` (“shadow”).
- V8.0 adds `v` to the consonant inventory to account for inherited `ven`.
- The original V7.1 consonant list remains unchanged as historical source material.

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


### Approved V8.0 grammar and vocabulary additions

- `vu` marks counterfactual/irrealis meaning: `(pa/fu) + vu + no + nava + verb`; tense is optional.
- Sentence-level adverbs may be sentence-initial. With both an adverb and time expression, default to adverb + time + subject.
- `pare` = place [noun]; `wayo` = way/manner [noun].
- `mutu` = each other [reciprocal pronoun]; `oti` = self [reflexive pronoun]. These do not take personal-pronoun plural marking.
- All 53 entries in V8.0 Batch 1 are approved and active. The inherited 512-form foundation plus 53 additions gives 565 lexical forms.
