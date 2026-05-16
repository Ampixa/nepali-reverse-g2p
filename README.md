# Nepali Reverse G2P

Learned reverse grapheme-to-phoneme tooling for Nepali:

```text
phone tokens -> ranked Devanagari spelling candidates
```

This package targets the `spoken_nepali_linguistic` profile, which keeps the
Wikipedia/Khatiwada-style affricate labels:

```text
च  -> ts
छ  -> tsh
ज  -> dz
झ  -> dzh
```

It intentionally does not use the separate TTS affricate-rewrite profile
(`ch/chh/j/jh`) because that profile does not align with the linguistic /
Wikipedia target for this model.

## Model

The trained checkpoint is published on Hugging Face:

```text
ampixa/nepali-reverse-g2p-linguistic-v1
```

Metrics for the selected checkpoint:

```text
best epoch: 19
test exact: 0.7795
test character error rate: 0.0486
test rows: 957
```

Training corpus:

```text
48,470 profile-canonical rows
profile: spoken_nepali_linguistic
target units: akshara
ambiguous phone sequences: 1,878
```

## Install

```bash
python -m pip install -e .
```

## Predict

After downloading `checkpoint.pt` from the Hugging Face model repo:

```bash
python scripts/predict_reverse_g2p_model.py \
  --checkpoint checkpoint.pt \
  --phones "aa . dz ax" \
  --beam-size 8 \
  --top-k 5
```

Batch mode:

```bash
python scripts/predict_reverse_g2p_model.py \
  --checkpoint checkpoint.pt \
  --phones-file examples/phones.txt \
  --beam-size 8 \
  --top-k 5 \
  --jsonl
```

## Train

The trainer expects canonical JSONL rows with at least:

```json
{
  "text": "आज",
  "profile": "spoken_nepali_linguistic",
  "canonical_phones": ["aa", ".", "dz", "ax"],
  "akshara_units": ["आ", "ज"]
}
```

Training command used for v1:

```bash
python scripts/train_reverse_g2p_model.py \
  --training-corpus-jsonl reverse_g2p_corpus_v1/rows.jsonl \
  --profile spoken_nepali_linguistic \
  --target akshara \
  --out-dir artifacts/reverse_g2p_linguistic_v1 \
  --epochs 40 \
  --batch-size 128 \
  --embedding-dim 128 \
  --hidden-dim 256 \
  --dropout 0.15 \
  --learning-rate 0.001 \
  --device cpu
```

## Notes

Reverse G2P is one-to-many in Nepali because the forward profile intentionally
collapses several orthographic distinctions:

- `श/ष/स -> s`
- `ञ/ण/न -> n`
- written `ि/ी -> i`
- written `ु/ू -> u`

Use the model as a candidate generator and rerank with forward-G2P roundtrip,
frequency, and source priority before promoting spellings into a lexicon.

