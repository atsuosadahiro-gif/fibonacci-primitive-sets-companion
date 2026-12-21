# Fibonacci bounds for primitive sets with additive relations

Verification package v1.0.0 for [Atsuo Sadahiro, Hexagon 2612.05667v1](https://hexagonmath.org/2612.05667v1) · [ORCID](https://orcid.org/0009-0007-0245-0426)

The four submitted files are preserved as main.tex and anc/ (two CSV tables and verify.py). The submitted ZIP has SHA-256 f83f8d47bae30a786fca0d235473c99b4d9e9b0a2c2927992cc82d349c2a01bc. This distribution adds instructions, reference logs and a checksum manifest. See the paper for the proof and disclosure of AI assistance.

## Reproduction

Extract QSPACE-UNIT-v1.0.0.zip. In the extracted directory, use Python 3.10 or later with assertions enabled. Only the standard library is needed. Tested with CPython 3.12.16.

```sh
sha256sum -c SHA256SUMS
python3 -EB anc/verify.py
python3 -EB anc/verify.py --enumerate 3
python3 -EB anc/verify.py --enumerate 4
python3 -EB anc/verify.py --enumerate 5
```

Compare output with logs/verify.txt and logs/enumerate-3.txt through logs/enumerate-5.txt. The five columns report t, k, number of sets, largest element attained and number of equality cases. No row is printed for an empty group.

The default run checks the 2,634 supplied sets, including rank over the rationals, bounds, group totals and equality cases. The optional runs regenerate and compare the bounded lists for t = 3, 4, 5. The list for t = 3 is empty. For t = 6, 7, 8 this release checks the supplied entries only. Regenerating those lists may take considerable time. The computations do not prove the general bounds.

## License

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
