# Supported Modes

## Analog

| family | modes |
|--------|-------|
| Robot | Robot 36, Robot 72 |
| Scottie | S1, S2, S3, S4, DX |
| Martin | M1, M2, M3, M4 |
| PD | PD50, PD90, PD120, PD160, PD180, PD240, PD290 |
| Wraase | SC2-60, SC2-120, SC2-180 |
| Pasokon | P3, P5, P7 |
| other | FAX480 (black and white) |

Without a VIS, S3 / S4 and M3 / M4 cannot be told apart from S1 / S2 and M1 / M2 (same
timing); the full-height variant is shown then.

The MMSSTV-specific modes (MP, MR, ML, extended 16-bit VIS) are not supported yet.

## Digital (HamDRM)

EasyPal / QSSTV / WinDRM compatible:

- robustness modes **A**, **B**, **E**,
- **4 / 16 / 64-QAM**, protection **High / Norm**, bandwidth **2.3 / 2.5 kHz**,
- JPEG and JPEG 2000 pictures, other files are saved as received,
- Reed-Solomon protected files `.rs1` ... `.rs4`,
- repeat requests (BSR).

See [Digital SSTV](Digital-SSTV).