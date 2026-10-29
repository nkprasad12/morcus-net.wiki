# Status Quo

Running the pipeline through the 474,376 words in Cicero gives:

| | Tokens | % of analysed |
|---|---:|---:|
| Exactly one reading | 447,470 | 94.3% |
| … estimated correct (audited by hand) | | 93-94% |
| Several readings | 948 | 0.2% |
| Lemma found, LASLA tags don't fit | 3,308 | 0.7% |
| No usable Morceus lemma | 22,650 | 4.8% |

Note: many of the incorrect findings are easy to fix:
   - Interrogative `-ne` always rendered nē (830 words)
   - Automatically adding long vowels in our tables before -ns/nf* and before -nct/nx (~1000 words)

# Main categories of ambiguity

1. **Lemma aliases** (≈16.8k tokens, 872 lemmata)
   - LASLA's lemma choices (`ac`→atque, `quod`→qui, `uos`→tu).
   - Spelling variants (`intelligo`).
   - Adverbs and participle-adjectives lemmatised apart from their base word.
2. **Morceus data gaps** (≈3k tokens)
   - Adverbs that are case forms: `primum`, `solum`, `forte`, … (≈2.4k tokens).
   - Missing proper nouns (274).
   - Unassimilated prefixes (`adsentior`) and shortened perfects (`audisse`).
   - Vocative -ī of -ius names; some pronoun forms; Greek endings (`Socraten`).
3. **Policy decisions**
   - Vowels Morceus marks as doubtful quantity (`_^`, 5.3k tokens, mostly short vowels before stop + l/r, as in pătria).
   - LASLA noun and proper-noun gender is sometimes wrong, so it should be ignored for nouns.
   - `idem` is tagged masculine-or-neuter, so both īdem and idem fit (258 tokens).

# Work estimates (for Latinists)

| Review item | Example / what the reviewer does | Units | Per Unit | Hours |
|---|---|---:|---:|---:|
| Lemma aliases: mostly obvious / common | Confirm LASLA `nec` = Morceus `neque`; `intelligo` = `intellego`; `certe` is the adverb of `certus` | 200 lemmata | 1 min | 3 |
| Lemma aliases: remaining | Same, for rarer ones. Reject bad ones, e.g. `ueneo` ("be sold") ≠ `venio` (vēnīre vs venīre) | 672 lemmata | 3 min | 34 |
| Adverbs that are case forms | Give the quantities for `primum` → prīmum, `forte` → fortĕ, `paulo` → paulō, or approve "use the neuter/ablative form's quantities" | ~60 | 6 min | 6 |
| Missing proper nouns | Add them into the Morceus tables | 274 | 12 min | 55 |
| Missing common words | Add entries Morceus lacks, e.g. `insum` (īnsum), `obsum`, `gratis` (grātīs), `noctu` (noctū) | ~105 | 3 min | 5 |
| Multiple matching lemmata | Pick the right one: `plaga1` in Cicero is plāga "blow", not plăga "net"; `odio` is odiō, not the rare ōdium | 57 lemmata | 3 min | 3 |
| Several readings within one lemma (`utrum`, `fide`, `oritur`) | Morceus has both `oritur` and `orītur`: choose one | 43 lemmata | 5 min | 3 |
| `idem` īdem/idem, token by token in context | LASLA tags `idem` as masculine-or-neuter: decide īdem (masc.) or idem (neut.) | 258 tokens | 1.5 min | 7 |
| Multiple markings| Morceus marks `patria`, `mihi` with a macron and a breve - we need to choose | 174 lemmata | 3 min | 9 |
| Correct long-by-rule words | Approve long vowels before ns/nf/nct/nx where it's currently unmarked - needs review because I am not sure whether this is universal | 90 lemmata + ~5 | 4 min | 8 |


