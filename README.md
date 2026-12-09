# CommonWealth-Bank-proj — Introduction to Data Science (Forage)

Deliverables from the **Commonwealth Bank (CommBank) Introduction to Data Science Virtual Experience Program (Forage)**—spanning transaction aggregation, synthetic customer data anonymization, and social-media analytics proposals.

---

## Intent

Built to practice practical banking data science workflows: structuring retail transaction tables, masking/anonymizing sensitive PII attributes in customer records, and translating social-media engagement signals into actionable business proposals.

---

## Files & Workflow

| Deliverable | Description |
|---|---|
| `Task1.xlsx` | Supermarket transaction dataset (`supermarket_transactions` worksheet) capturing `quantity`, `product_name`, `unit_price`, `total_amount`, `store`, `payment_method` (`cash`, `contactless`, `credit card`, `debit card`), and `customer_type` (`non-member`, `member`, `gold`, `corporate`, `staff`, `premium`). |
| `Task2.csv` | **10,000-row** anonymized synthetic customer dataset (17 columns) demonstrating PII masking patterns across `username`, `email`, `credit_card_number`, `credit_card_security_code`, bucketed `age` / `salary` ranges, and encoded `employer` / `job` identifiers. |
| `Task 3.png` | Strategy submission outlining 5 CommBank Twitter data applications: customer sentiment classification, hate-speech/issue detection, hashtag topic summarization, market/competitor trend tracking, and views/likes/retweets engagement analysis. |
| `Task 4.png` | Twitter engagement proposal prioritizing polls, repost signals, mention/hashtag outreach, and views-to-engagement conversion diagnostics. |

---

## Requirements

- **Spreadsheet / Data Inspection:** Microsoft Excel, LibreOffice Calc, or Python (`pandas` / `openpyxl`) for `Task1.xlsx` and `Task2.csv`.
- **Images:** Any image viewer for `Task 3.png` and `Task 4.png`.

---

## How to Clone & Inspect

```bash
git clone https://github.com/KarthikeyaSuppa/CommonWealth-Bank-proj.git
cd CommonWealth-Bank-proj
```

Example quick inspection of `Task2.csv` in Python:

```python
import pandas as pd
df = pd.read_csv("Task2.csv")
print(df.shape)
print(df.head())
```

---

## Version Changes & Evolution

- **July 5, 2024:** Initial upload of all four CommBank Data Science program deliverables (`Task1.xlsx`, `Task2.csv`, `Task 3.png`, `Task 4.png`).

---

## License

Distributed under the [MIT License](LICENSE).
