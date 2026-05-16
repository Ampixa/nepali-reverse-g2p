# Model Card: nepali-reverse-g2p-linguistic-v1

## Summary

`nepali-reverse-g2p-linguistic-v1` is a learned reverse-G2P model for Nepali.
It maps profile-canonical phone sequences to ranked Devanagari spelling
candidates.

The model is trained for the `spoken_nepali_linguistic` profile, aligned with
the project phonology notes and Wikipedia/Khatiwada-style affricate labels
`ts/tsh/dz/dzh`.

## Architecture

- source: phone-token sequence
- target: Devanagari akshara units
- model: GRU encoder-decoder with attention
- decoding: beam search

## Training Data

- 48,470 canonical rows
- profile: `spoken_nepali_linguistic`
- source: Google Nepali candidate lexicon passed through the selected forward
  profile
- target: akshara units

## Metrics

Selected checkpoint:

```text
best epoch: 19
test loss: 0.2878
test exact: 0.7795
test character error rate: 0.0486
test rows: 957
```

## Limitations

The model is a candidate generator, not a spelling oracle. Nepali reverse G2P is
inherently one-to-many because multiple spellings can share one phone sequence.
Candidates should be reranked with forward-G2P roundtrip distance, word
frequency, and source priority.

