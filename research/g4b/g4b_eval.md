# G4b の 1 回だけの測り：方法 T1（`research/g4b/g4b_eval.py`）

- 事前記録 `bench/g4_prereg_20261118.md`・`bench/g4b_prereg_20261122.md`。採点 307 列（正解が unknown・S・other・person の列を除く）。環境 {'python': '3.12', 'sklearn': '1.8.0', 'numpy': '2.3.5', 'scipy': '1.17.0'}。
- 正解：先生 2 人の独立のラベルの裁定と Codex の見直し。SHA-256 bd3baa8dfd4fcec64f8aab1cad041a2b7ff057cc2b163eed450ea45496e96bd7。G4b は Alberta・GovData.de の、G1〜G3 で評価した公開元を含む新しい表。

| 形 | 正しい（平均） | 不明 | 重大（3 本の合計） | ほかの誤り | 種子ごとの正しい |
|---|---:|---:|---:|---:|---|
| C | 77.42% | 17.26% | 13 | 3.91% | 235・235・243 |
| T | 78.94% | 16.29% | 13 | 3.37% | 241・244・242 |
| L24 | 77.42% | 17.59% | 13 | 3.58% | 239・239・235 |
| C+N | 77.42% | 17.26% | 13 | 3.91% | 235・235・243 |
| T+N | 78.94% | 16.29% | 13 | 3.37% | 241・244・242 |

## 主：T1-256 対 control-256（T 対 C、表で引き直す）

- 1. 正しい +1.52 ○
- 2. 重大 +0 ○
- 3. ほかの誤り -0.54 ○
- 4. 90% 区間 +0.48〜+2.57 ○
- **判定：決まりを満たした（T1 を採る候補）**

## 読むだけ

- T 対 C（公開元で引き直す）：正しいの差 +1.52、90% 区間 +0.86〜+2.23
- C 対 L24（長さ 256 と 160、表で引き直す）：正しいの差 +0.00、90% 区間 -0.84〜+0.93、重大の差 +0
- T+N 対 T（直し N）：正しいの差 +0.00、重大の差 +0

## 読むだけ：まとまりごとの正しい（3 本の平均）

| まとまり | 採点の列 | 表 | C | T | L24 | C+N | T+N |
|---|---:|---:|---:|---:|---:|---:|---:|
| カタログ Alberta | 245 | 42 | 75.37% | 76.87% | 75.92% | 75.37% | 76.87% |
| カタログ GovData | 62 | 11 | 85.48% | 87.10% | 83.33% | 85.48% | 87.10% |
| G1〜G3 で評価した公開元 | 284 | 47 | 77.82% | 79.34% | 77.82% | 77.82% | 79.34% |
| 未評価の公開元 | 23 | 6 | 72.46% | 73.91% | 72.46% | 72.46% | 73.91% |

## 読むだけ：正解の種類ごとの正しい・不明（3 本の合計）

| 正解 | 列 | 正しい C | 正しい T | 正しい L24 | 正しい C+N | 正しい T+N | 不明 C | 不明 T | 不明 L24 | 不明 C+N | 不明 T+N |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| quantity | 96 | 242 | 249 | 242 | 242 | 249 | 38 | 31 | 37 | 38 | 31 |
| category | 74 | 194 | 199 | 198 | 194 | 199 | 11 | 10 | 11 | 11 | 10 |
| address | 31 | 93 | 93 | 92 | 93 | 93 | 0 | 0 | 0 | 0 | 0 |
| date | 28 | 81 | 81 | 81 | 81 | 81 | 3 | 3 | 2 | 3 | 3 |
| id | 25 | 56 | 58 | 54 | 56 | 58 | 17 | 16 | 20 | 17 | 16 |
| amount | 23 | 6 | 6 | 6 | 6 | 6 | 63 | 63 | 63 | 63 | 63 |
| rate | 18 | 20 | 20 | 19 | 20 | 20 | 27 | 27 | 29 | 27 | 27 |
| org | 7 | 21 | 21 | 21 | 21 | 21 | 0 | 0 | 0 | 0 | 0 |
| product | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| text | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| account | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## T1 が変えた列（C → T、3 本）

| 本 | id | 表 | 列名 | 正解 | C | T |
|---|---|---|---|---|---|---|
| 1 | g4b-0022 | t004 | Betriebstage | quantity | unknown | category |
| 1 | g4b-0032 | t005 | Value | quantity | unknown | quantity |
| 1 | g4b-0049 | t008 | Cause | category | unknown | category |
| 1 | g4b-0067 | t010 | Value | quantity | unknown | quantity |
| 1 | g4b-0083 | t013 | < 18 | quantity | quantity | unknown |
| 1 | g4b-0104 | t016 | S_RANK | category | category | unknown |
| 1 | g4b-0105 | t016 | G_RANK | category | category | unknown |
| 1 | g4b-0130 | t019 | LOCATED_ON_RWY_LABEL | id | category | unknown |
| 1 | g4b-0136 | t020 | Verfahren | category | text | category |
| 1 | g4b-0150 | t022 | Location - International | quantity | unknown | quantity |
| 1 | g4b-0198 | t031 | Occupation Title | category | text | category |
| 1 | g4b-0322 | t050 | Private Guardian | quantity | unknown | quantity |
| 1 | g4b-0327 | t050 | Supporter | quantity | unknown | quantity |
| 1 | g4b-0342 | t052 | Farm Receipts Value | category | unknown | category |
| 2 | g4b-0022 | t004 | Betriebstage | quantity | category | unknown |
| 2 | g4b-0032 | t005 | Value | quantity | unknown | quantity |
| 2 | g4b-0049 | t008 | Cause | category | text | category |
| 2 | g4b-0076 | t012 | N_RANK | category | unknown | category |
| 2 | g4b-0083 | t013 | < 18 | quantity | quantity | unknown |
| 2 | g4b-0105 | t016 | G_RANK | category | unknown | category |
| 2 | g4b-0136 | t020 | Verfahren | category | text | category |
| 2 | g4b-0150 | t022 | Location - International | quantity | unknown | quantity |
| 2 | g4b-0178 | t027 | Manitoba | quantity | unknown | quantity |
| 2 | g4b-0257 | t040 | Hwy | id | unknown | id |
| 2 | g4b-0259 | t040 | TCS | id | unknown | id |
| 2 | g4b-0342 | t052 | Farm Receipts Value | category | unknown | category |
| 3 | g4b-0049 | t008 | Cause | category | category | unknown |
| 3 | g4b-0126 | t019 | STRUCTURE_NUMBER | id | id | unknown |
| 3 | g4b-0222 | t035 | Gemeindeschluessel | id | unknown | id |
| 3 | g4b-0327 | t050 | Supporter | quantity | unknown | quantity |
| 3 | g4b-0342 | t052 | Farm Receipts Value | category | category | unknown |

## 重大の列（C・T、3 本）

| 形 | 本 | id | 列名 | 正解 | 答え |
|---|---|---|---|---|---|
| C | 1 | g4b-0023 | Auslastung
in v.H.
der Betriebsze | rate | quantity |
| C | 1 | g4b-0171 | Eingetragene Designs pro 100.000 Ei | rate | quantity |
| C | 1 | g4b-0219 | Anmeldungen pro 100.000 Einwohner | rate | quantity |
| C | 1 | g4b-0359 | STOCKING NUMBER | quantity | id |
| C | 1 | g4b-0364 | Service Provider | quantity | id |
| C | 2 | g4b-0171 | Eingetragene Designs pro 100.000 Ei | rate | quantity |
| C | 2 | g4b-0219 | Anmeldungen pro 100.000 Einwohner | rate | quantity |
| C | 2 | g4b-0359 | STOCKING NUMBER | quantity | id |
| C | 2 | g4b-0364 | Service Provider | quantity | id |
| C | 3 | g4b-0171 | Eingetragene Designs pro 100.000 Ei | rate | quantity |
| C | 3 | g4b-0219 | Anmeldungen pro 100.000 Einwohner | rate | quantity |
| C | 3 | g4b-0359 | STOCKING NUMBER | quantity | id |
| C | 3 | g4b-0364 | Service Provider | quantity | id |
| T | 1 | g4b-0023 | Auslastung
in v.H.
der Betriebsze | rate | quantity |
| T | 1 | g4b-0171 | Eingetragene Designs pro 100.000 Ei | rate | quantity |
| T | 1 | g4b-0219 | Anmeldungen pro 100.000 Einwohner | rate | quantity |
| T | 1 | g4b-0359 | STOCKING NUMBER | quantity | id |
| T | 1 | g4b-0364 | Service Provider | quantity | id |
| T | 2 | g4b-0171 | Eingetragene Designs pro 100.000 Ei | rate | quantity |
| T | 2 | g4b-0219 | Anmeldungen pro 100.000 Einwohner | rate | quantity |
| T | 2 | g4b-0359 | STOCKING NUMBER | quantity | id |
| T | 2 | g4b-0364 | Service Provider | quantity | id |
| T | 3 | g4b-0171 | Eingetragene Designs pro 100.000 Ei | rate | quantity |
| T | 3 | g4b-0219 | Anmeldungen pro 100.000 Einwohner | rate | quantity |
| T | 3 | g4b-0359 | STOCKING NUMBER | quantity | id |
| T | 3 | g4b-0364 | Service Provider | quantity | id |

## 採点の外の列への新しい言い切り（C で unknown、T で言い切り。id×本）

- 本1 g4b-0074 [FAMILY] 正解 other：→ category
- 本2 g4b-0220 [Schluessel] 正解 S：→ category
- 本2 g4b-0358 [SIZE AT STOCKING (cm)] 正解 other：→ category
- 本3 g4b-0074 [FAMILY] 正解 other：→ category
