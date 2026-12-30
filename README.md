# FASTA File Parser

Upload a UTF-8 FASTA file to a Flask app and inspect one row per record. Biopython reads the identifiers and sequences. The table reports sequence length and GC percentage.

## Start locally

```sh
python -m pip install -r requirements.txt
python app.py
```

Open [the local app](http://127.0.0.1:5000) and upload this example saved as `demo.fasta`.

```text
>alpha
ATGC
>beta
GGCA
```

| ID | Length | GC |
| --- | ---: | ---: |
| alpha | 4 | 50% |
| beta | 4 | 75% |

Only G and C count in the numerator. Every sequence character, including N, contributes to the denominator. For example, GCN has 66.67% GC under this convention.

Use small DNA files. The upload is read into memory. Each record needs a header with an identifier and a nonempty sequence. The parser does not validate the DNA alphabet.
