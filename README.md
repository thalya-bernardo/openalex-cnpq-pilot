# OpenAlex x CNPq pilot

Pilot code for a study of recording bias in health research funding data. It checks how complete the OpenAlex award records are, and how far duplicated records and missing amounts can change conclusions about who gets funded. CNPq, Brazil's federal research council, is the test case.

**Author:** Thalya Bernardo, University of Pernambuco (UPE), Brazil

## What the notebook does

1. Measures how many OpenAlex health awards have amounts, by year and country.
2. Normalises CNPq award numbers (hyphen and spacing variants) and counts duplicates.
3. Links them to public CNPq payment data from [Base dos Dados](https://basedosdados.org), through BigQuery.
4. Audits the link: distinct awards, totals without double counting, and institution matches against a random-permutation baseline.

## Main results (29 December 2026)

| Indicator | Result |
|---|---|
| CNPq records in OpenAlex | 110,969 (none with an amount) |
| Records with a recognised award number | 84,122 |
| Distinct awards among them | 58,549 |
| Distinct awards opened 2010–2021 found in payment data | 95.8% |
| Distinct awards with recovered payments | 42,688 (5,025 in the health sciences) |
| Institution match in a sample of 300 | 65.7% (8.0% expected by chance) |

## Limits

- Amounts are payments made in 2010–2022, not full award values.
- The institution match indicates consistency, not precision.
- OpenAlex is updated often, so a new run may give slightly different numbers.

## How to run

1. Open `openalex_cnpq_pilot.ipynb` in Google Colab.
2. Enter a free OpenAlex API key when Cell 1 asks for it. The key is not saved in the notebook.
3. Fill in your own Google Cloud project ID in Cell 7.
4. Run the cells in order.

Code comments are in Portuguese. No beneficiary names are loaded.

## Use of AI

The code was written with AI support. The author ran it and reviewed the results.
