# ROS Version 8.0 — Integrated Expanded Working Guide

> **Status:** Version 8.0 is the active and approved ROS standard. Version 7.1 is retained as the historical foundation and source record.
>
> **Scope:** This file records the approved Version 8.0 design decisions with explanations, use cases, construction patterns, and examples. The original Version 7.1 grammar and lexicon remain the foundation. Counterfactual conditionals are defined in this guide under the approved `vu` construction.

## How to use this guide

Rules identified as **V7.1 foundation** already exist in the official Version 7.1 guide. Rules identified as **V8.0 extension** are approved additions to the working specification. Examples preferentially use V7.1 vocabulary; new forms approved for V8.0 are included in the V8.0 lexicon.

## 1. Word classes and lexical records — Decision 1

**Rule (V8.0):** Every word has a default grammatical category. Any additional category must be explicitly recorded in the lexicon. Category labels are lexicon metadata, not endings, and do not change the spelling of a word.

**When to use:** Use a word in its default category unless a secondary use is explicitly approved in the lexicon. Do not assume that an English translation's noun/verb flexibility automatically applies to its ROS equivalent.

**How:** Each entry records the ROS form, meaning, default category, and any approved secondary category. No new word-class suffixes are introduced.

Example: `kan` = eat (verb); `koma` = food (noun).  
`Mi kan koma.` — I eat food.

Do not use `koma` as a verb unless the lexicon explicitly authorizes that use. Audit words such as `ama`, `suno`, and `luwi` before assigning additional categories.

## 2. Compounds and noun phrases — Decisions 2–4 and 21–24

### 2.1 Hyphenated compounds

**Rule (V8.0):** Use a hyphen between compound components. Retain each component's spelling and pronounce the components separately. The compound behaves as one noun.

**When to use:** Use a compound when two or three concepts form one named object, type, or category. Do not hyphenate an ordinary phrase just because its English translation is one word.

**Order:** Modifier + head. The final component is the head and determines the compound's basic category. Context determines whether the modifier indicates material, purpose, location, type, or another relation.

Illustrative structure only: `amiko-buku` — friend-book, a book associated with a friend. This illustrates the form; it is not asserted to be an established lexicon entry.

### 2.2 Plural marking

A compound is one noun. Attach the plural ending to the final head only, applying the V7.1 rule:
- If the head does not end in `n`, add `-n`.
- If the head ends in `n`, add `-in`.

Keep the hyphen. These are morphological templates; verify the actual head before forming a plural.

### 2.3 Length and multiword components

A compound may contain up to three components. A multiword phrase may be used as one compound component only if it is explicitly registered for compound use in the lexicon.

### 2.4 Multiple adjectives

The V7.1 adjective-after-noun rule remains. Multiple adjectives may follow the noun, and their order is flexible rather than fixed.

`domo gura lindi` — a big beautiful house.  
`domo lindi gura` — a beautiful big house.

Use context and emphasis to clarify the intended description. Rewrite the phrase if the adjective sequence becomes hard to parse.

### 2.5 Relative clause attachment to compounds

A relative clause following a compound modifies the compound as a whole by default, not only its final head.

`Amiko-buku sa mi pa lo.` — The friend-book that I saw.

The compound is a structural illustration, not a newly approved vocabulary item.

## 3. Relative clauses — Decisions 5–6 and 13–20

A relative clause describes or identifies a noun, as in “the person who came” or “the book that I saw.” V8.0 reuses V7.1 question words as relative markers; no new relative-pronoun forms are needed.

| Marker | Relative meaning | Use |
|---|---|---|
| `ki` | who | Person |
| `sa` | that / which | Thing |
| `we` | where | Place |
| `wen` | when | Time |
| `ho` | how / in the manner that | Manner or way |

### 3.1 Placement and obligatory marking

The relative clause immediately follows the noun phrase it modifies. The relative marker is mandatory, even when English permits omission. **The relative marker is fronted to the beginning of its relative clause.** This is distinct from embedded questions, where question words remain in-situ under the V7.1 rule.

`Amiko ki pa ven.` — The friend who came.  
`Buku sa mi pa lo.` — The book that I saw.  
`Domo we mi wi.` — The house where I live. (`we` is fronted from the locative position.)

### 3.2 Grammatical roles and prepositions

A relative marker may represent a subject, direct object, or object of a preposition. Put a preposition immediately before the relative marker to preserve V7.1 preposition-before-object order.

`Amiko ki pa ven.` — The friend who came. (`ki` is the subject.)  
`Buku sa mi pa lo.` — The book that I saw. (`sa` is fronted from the object position.)  
`Amiko ko ki mi pa habu.` — The friend with whom I talked. (`ko ki` = the fronted “with whom” phrase.)

### 3.3 Time and manner markers

Use `wen` for a time noun and `ho` for a manner/way noun. These uses are accepted in the design, but need more natural-sentence testing.

`Dia wen mi pa ven.` — The day when I came.

The approved noun `wayo` means “way/manner” and supplies a natural manner-relative construction: `Wayo ho li fa ni be bon.` — The way he does this is good.

### 3.4 Multiple roles, nesting, compounds, and possessors

Multiple markers may occur in one relative construction when they have different grammatical roles. Nesting is limited to one embedded relative-clause level. A relative clause may describe a possessor within a larger noun phrase. A relative clause following a compound modifies the compound as a whole.

Structural test:
`Amiko ki mi pa lo i ko ki mi pa habu.` — The friend whom I saw and with whom I talked.

Both relative phrases are fronted: `ki` (“whom”) and `ko ki` (“with whom”).

Nested structural test:
`Amiko ki pa lo nin ki pa ven.` — The friend who saw the person who came.

These complex examples need readability review. Repeated `ki` can make attachment unclear. If more than one noun could be modified, repeat the noun or split the sentence. The one-level nesting ceiling is a limit, not a recommendation to write long nested sentences.

## 4. Content clauses and reported speech — Decisions 7–12

A content clause is a complete subordinate clause used as the content of thinking, saying, knowing, asking, or a similar verb. V8.0 extends the existing form `na` with a clause-introducing function. This is distinct from demonstrative `na` (“that”).

### 4.1 Basic content clauses

**Pattern:** main clause + `na` + subordinate clause. The subordinate clause retains its own explicit subject and verb.

`Mi pen na li be feli.` — I think that he is happy.  
`Li di na li pa ven.` — He says that he came.

Use demonstrative `na` before a noun (“that”); use complementizer `na` before a complete subordinate clause. Syntax and context distinguish them.

### 4.2 Direct speech

Use quotation marks when reproducing the speaker's exact words.

`Li di: "Mi be feli."` — He says, “I am happy.”

### 4.3 Indirect speech and independent tense

Use reporting verb + `na` + reported clause. Keep an explicit subject and verb in the reported clause. The main clause and embedded clause each use their own `pa` or `fu`; there is no automatic tense backshift.

`Li pa di na li fu ven.` — He said that he will come.

Here `pa` marks the reporting event and `fu` marks the future event in the reported content.

### 4.4 Embedded yes/no questions

Use `na ka` before an embedded yes/no question. The complete sentence is a statement and ends with a period.

`Mi pen na ka li be feli.` — I think about whether he is happy.  
`Mi ke na ka tu fu ven.` — I ask whether you will come.

### 4.5 Embedded questions with question words

Unlike relative clauses, embedded questions retain the V7.1 in-situ rule. Keep `ki`, `sa`, `we`, `wen`, and `ho` where the answer would occur; do not front them.

`Mi ke na li wan sa.` — I ask what he wants.
`Mi no kon na li wan sa.` — I do not know what he wants.

This follows the V7.1 pattern `Tu wan sa?` (“What do you want?”). Treat it as a model for embedded word order; validate further examples with different main verbs.

### 4.6 `na` ambiguity and reading strategy

Because `na` means both demonstrative “that” and content-clause “that,” a sentence can briefly be ambiguous while being read. Resolve it from the completed syntactic structure.

`Mi kon na amiko pa ven.` — I know that the friend came.  
`Mi pen na na buku be bon.` — I think that that book is good.

In the second sentence, the first `na` introduces the content clause; the second is the demonstrative modifying `buku`. Test longer noun phrases for readability. If the sequence is difficult to parse, rewrite with a clearer clause boundary or repeat the noun.

## 5. Conjunctions and clause linking — Decisions 25–29

The forms already present in V7.1 are used: `i` = and, `o` = or, `ba` = but. V8.0 formalizes their use for words, phrases, independent clauses, and subordinate clauses. No new conjunctions are added.

| Form | Meaning | Function |
|---|---|---|
| `i` | and | Adds or coordinates |
| `o` | or | Presents alternatives |
| `ba` | but | Contrasts or qualifies |

`Mi pa kan i li pa bi.` — I ate and he drank.  
`Ka tu wan aku o koma?` — Do you want water or food?  
`Mi wan ven, ba mi no kapu.` — I want to come, but I cannot.

Conjunctions may join independent or subordinate clauses. A subordinate clause may appear before or after the main clause; retain its marker and internal grammar.

`Se tu ven, mi fu lo tu.` — If you come, I will see you.  
`Mi fu lo tu se tu ven.` — I will see you if you come.

## 6. Tense, aspect, habitual meaning, and modality — Decisions 30–33

### 6.1 Progressive aspect: proposed `nava`

`nava` is the proposed V8.0 progressive aspect particle. It presents an event as underway at the relevant time. It does not replace tense.

**Positive pattern:** subject + ( `pa` / `fu` ) + `nava` + verb. Present progressive has no tense particle.

`Mi nava kan.` — I am eating.  
`Mi pa nava kan.` — I was eating.  
`Mi fu nava kan.` — I will be eating.

Use `nava` to emphasize an action in progress. Compare `Mi kan` (“I eat”) and `Mi nava kan` (“I am eating”).

**Lexicon note:** `nava` is an approved V8.0 progressive aspect particle (PART).

### 6.2 Progressive negation: explicit particle order

Use the order **(pa / fu) + (no) + (nava) + lexical verb**.

`Mi no nava kan.` — I am not eating.
`Mi pa no nava kan.` — I was not eating.
`Mi fu no nava kan.` — I will not be eating.

Do not place `no` after `nava`; `Mi pa nava no kan` is not the defined pattern.

### 6.3 Modals with progressive verbs

V7.1 modal-like verbs `kapu`, `deba`, and `wan` take a bare verb. When the complement is progressive, `nava` precedes the lexical verb:

`Mi wan nava kan.` — I want to be eating.
`Mi no wan nava kan.` — I do not want to be eating.

Here `no` negates the modal (`wan`). The combined pattern for negating only the progressive event inside a modal complement is not yet defined; avoid inventing an order for that meaning.

### 6.4 Habitual actions

No dedicated habitual marker is introduced. Use context and time expressions, which V7.1 places at the beginning of the sentence.

`Semu mi kan koma.` — I always eat food.

### 6.5 Modality

Retain V7.1 `kapu` (can), `deba` (must), and `wan` (want), which take a bare verb directly after them. Do not add new modal verbs without a demonstrated need and a lexicon entry.

`Mi kapu go.` — I can go.  
`Mi deba kan.` — I must eat.  
`Mi wan ven.` — I want to come.

## 7. Questions and emphasis — Decisions 34–36

### 7.1 Question tags

No dedicated question-tag particle is introduced. Use an ordinary `ka` yes/no question for confirmation.

`Ka tu be feli?` — Are you happy?

### 7.2 Alternative questions

Use existing `o` inside the ordinary `ka` question.

`Ka tu wan aku o koma?` — Do you want water or food?

### 7.3 Emphasis: proposed `yama`

`yama` is a proposed general emphasis particle. Place it immediately before the constituent being emphasized. It does not change basic clause order.

`Yama mi pa lo li.` — I myself saw him.  
`Mi yama pa lo li.` — I really did see him.

The first emphasizes the subject; the second emphasizes the predicate/action. Keep tense immediately before the lexical verb (`pa lo`).

**Lexicon note:** `yama` is an approved V8.0 emphasis particle (PART).

## 8. Negation, demonstrative distance, reference, punctuation, and word creation — Decisions 37–42

### 8.1 Negation

`no` remains the sole general negative marker. Preserve V7.1 order: before the present verb; after the tense marker in past/future (`pa no`, `fu no`). No separate negative-pronoun inventory is introduced.

`Mi no kan.` — I do not eat.  
`Mi pa no kan.` — I did not eat.  
`Mi fu no kan.` — I will not eat.

V7.1 already provides `nehi` (“none”) as a quantifier, so negative nominal meanings are not wholly unspecified.

`Nehi nin be hi.` — Nobody is here. (V7.1 example.)  
`Nehi kosa.` — Nothing / no thing. (Compositional extension using V7.1 `nehi` + `kosa` “thing”; validate its use as a standalone nominal phrase.)

For “nowhere,” V7.1 has no clearly identified general noun meaning “place.” A noun meaning “place” is a candidate V8.0 lexicon addition; it is not coined or approved here. Do not invent a form before the creator selects it.

### 8.2 Demonstrative distance: `ni` and `na`

V7.1 already defines `ni` as this and `na` as that. V8.0 makes the distance contrast explicit:
- `ni`: this, near the speaker or current discourse center.
- `na`: that, farther away.

Both are uninflected and never pluralize.

`Ni buku be bon.` — This book is good.  
`Na buku be bon.` — That book is good.

Remember that `na` also introduces content clauses before a complete subordinate clause.

### 8.3 Pronoun reference

Use a pronoun when its referent is clear. Repeat the noun when two or more possible referents would make the sentence ambiguous. This is particularly important in reported speech and nested relative clauses.

`Li pa di na li fu ven.` — He said that he will come.

If both instances of `li` might refer to different people, repeat a name or noun.

### 8.4 Punctuation and capitalization

Use standard international punctuation: periods for statements, question marks for direct questions, commas where they help separate clauses, quotation marks for direct speech, and colons where introducing a quotation or list. Capitalize sentence beginnings and proper names.

`Ka tu fu ven?` — Will you come?  
`Li di: "Mi be feli."` — He says, “I am happy.”

An embedded question does not make the whole sentence a direct question: `Mi pen na ka li be feli.` ends with a period.

### 8.5 Coined words and derivations

Both independently coined forms and systematic derivations are permitted. Every new form must be registered with its meaning and grammatical category. A predictable-looking form is not official until registered.

Each lexicon record should contain:
- ROS spelling
- English meaning
- Default grammatical category
- Approved secondary categories, if any
- Derivation or compound structure, if relevant
- At least one validated example sentence

V7.1's consonant list omits `v`, even though the established V7.1 lexicon contains `ven` (“come”). V8.0 resolves this internal mismatch by adding `v` to the consonant inventory.

**V8.0 consonants:** `p t k b d g m n s f h l r w y v`. Vowels remain `a e i o u`; the syllable pattern remains `(C)V(n)` and stress remains penultimate. `ven` is therefore valid under the corrected V8.0 inventory, and proposed `nava` also uses permitted sounds. This is a V8.0 correction; the historical V7.1 source remains unchanged.

## 9. Practical construction workflow

When composing or reviewing a V8.0 sentence:

1. Identify the main clause and preserve SVO order unless a known V7.1 construction applies.
2. Check the lexicon category; do not assume an unrecorded secondary use.
3. Place tense, negation, aspect, and lexical verb in the defined order: `(pa/fu) + (no) + (nava) + verb`.
4. For modal complements, put `nava` before the lexical verb; use `no` before the modal when negating the modal.
5. Use `na` for content clauses, `se` for conditionals, and front relative markers at the beginning of relative clauses.
6. Keep question words in-situ in embedded questions.
7. Use `i`, `o`, or `ba` to coordinate phrases or clauses.
8. For compounds, use hyphens and modifier–head order; pluralize only the final head.
9. Check pronoun reference, clause attachment, punctuation, and every new word against the lexicon.

## 10. Implementation status and open validation

| Area | Status |
|---|---|
| Decisions 1–42 | Approved as the current V8.0 working design register and documented here. |
| Relative-clause marker placement | Relative markers are fronted; embedded-question words remain in-situ. |
| `nava` and `yama` | Proposed new forms; add to the V8.0 lexicon and validate across sentence environments. |
| Progressive negation | Explicit order: `(pa/fu) + (no) + (nava) + verb`. |
| Modal + progressive | `modal + nava + verb`; `no` before modal negates the modal. Other scope remains open. |
| `nehi` nominal use | `nehi nin` is supported by V7.1; `nehi kosa` is a compositional extension to validate. |
| “Nowhere” | Requires a general noun meaning “place”; candidate lexicon addition, not yet coined. |
| V8.0 phonology | Adds `v`, resolving the mismatch with existing `ven`. |
| `na` ambiguity | Syntax resolves it; longer strings need readability testing. |
| Relative clauses | Core placement rules defined; complex nesting and multiple-role examples need readability testing. |
| Negative expressions | `no` remains the sole negative marker; exact compositional templates for nobody/nothing/nowhere remain open. |
| Compound morphology | Rule defined; test real compounds, especially heads ending in `n`. |
| Counterfactual conditionals | Approved: `se` introduces the condition; `vu` marks counterfactuality in each clause. |
| Version status | V8.0 is active; V7.1 remains as historical foundation. |

This is the active V8.0 specification. It defines the approved grammar and lexicon additions; open edge-case validation is explicitly identified rather than treated as settled.

## V8.0 spelling corrections

| Previous spelling | Active V8.0 spelling | Meaning |
|---|---|---|
| `suji` | `sugi` | dirty |
| `umba` | `unba` | shadow |

Use `sugi` and `unba` in new V8.0 working material. The previous spellings are historical cross-references only.

## Source authority

The original ROS Version 7.1 Corrected Complete Guide is retained as a historical source. Where V8.0 explicitly changes or extends the inherited system, this V8.0 guide and lexicon take precedence.


## 11. Counterfactual conditionals — approved `vu` construction

`vu` marks counterfactual or irrealis meaning. It follows an optional tense particle and precedes negation, progressive aspect, and the lexical verb.

**Order:** `(pa/fu) + vu + no + nava + lexical verb`. Tense is optional.

`Se mi vu ha dina, mi vu bu domo.` — If I had money, I would buy a house.  
`Se tu pa vu ven, mi pa vu lo tu.` — If you had come, I would have seen you.  
`Mi pa vu no lo tu.` — I would not have seen you.

The conditional marker `se` introduces the condition. Counterfactual marking is expressed independently in each clause. Ordinary open or future-possible conditionals continue to use `se` without `vu`.

## 12. Sentence-initial adverbs

Sentence-level adverbs may appear before the subject. When a sentence adverb and a time expression are both present, use sentence adverb + time expression + subject as the default order.

`Denu mi fu lo tu.` — I will see you again.  
`Yete li be hi.` — He is still here.

## 13. Place and manner nouns

`pare` means “place” [noun]; `wayo` means “way/manner” [noun]. They enable natural place and manner relative clauses:

`Pare we mi wi be hi.` — The place where I live is here.  
`Wayo ho li fa ni be bon.` — The way he does this is good.  
`Mi wan go te dube pare.` — I want to go somewhere.

## 14. Reciprocal and reflexive pronouns

`mutu` means “each other” [reciprocal pronoun]. `oti` means “self” [reflexive pronoun]. Neither takes the personal-pronoun plural suffix.

`Li lo oti.` — He sees himself.  
`Lin lo mutu.` — They see each other.

## 15. Version 8.0 Batch 1 vocabulary

The 53 approved entries are recorded in [the active V8.0 lexicon](VOCABULARY.md). The V8.0 inventory combines the inherited 512-form foundation with these 53 additions for a total of 565 lexical forms, including the three inherited multiword phrases.
