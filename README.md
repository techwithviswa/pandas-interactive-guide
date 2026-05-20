# π · Pandas — A Visual Field Guide

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Pandas Version](https://img.shields.io/badge/pandas-%E2%89%A5%202.x-150458.svg?style=flat&logo=pandas)](https://pandas.pydata.org/)
[![Python Version](https://img.shields.io/badge/python-%E2%89%A5%203.8-3776AB.svg?style=flat&logo=python)](https://www.python.org/)

A friendly, beautiful, beginner-to-intermediate field guide to the Python **pandas** library. Every example shows real, rendered output — just like you would see in a Jupyter Notebook. No setup, no terminal, no fluff. Just read, see, and learn!

---

## 🌟 Interactive Experience

The core of this guide is the fully interactive, responsive, and visually stunning HTML app: [pandas-interactive-guide.html](pandas-interactive-guide.html). 

### Key App Features:
* **Rich Modern UI**: Sleek glassmorphism, dynamic glowing gradients, and full support for both **Light & Dark modes**.
* **Live Scroll Tracker**: Visual progress bar indicating your progress through the 20 chapters.
* **Smart Cheat Sheet**: Slide-out drawer with a comprehensive search-friendly Pandas cheat sheet covering all vital APIs.
* **Instant Code Copying**: One-click "Copy" buttons on every single code block.
* **SVG Visualizations**: Interactive custom-drawn charts representing data trends and operations.

To get started, simply open `pandas-interactive-guide.html` in any web browser of your choice!

---

## 📚 Table of Contents

The guide is divided into **20 chapters** taking you from your very first `DataFrame` to a complete, production-ready daily data processing pipeline:

1. **What is pandas?** — Tabular data, spreadsheets, and the magic of vectorization.
2. **Setup & Import** — Installation (`pip`/`uv`), standard imports, and notebook styling options.
3. **Series — The Labeled Column** — One-dimensional arrays with a memory and index alignment.
4. **DataFrame — The Labeled Table** — Selecting columns, double-brackets, and building from records.
5. **Reading & Writing Real-World Data** — Conquering messy CSVs, Excel, Parquet, and SQL.
6. **Inspecting Data** — Habitual checks: `.shape`, `.head()`, `.info()`, `.describe()`.
7. **Selecting with `.loc` and `.iloc`** — Label-based vs integer-position slicing (and avoiding chained assignment).
8. **Filtering with Boolean Masks** — Composing complex logical queries safely using `&`, `|`, `~`.
9. **Sorting** — Multi-key ordering, index sorting, and handling `NaN` positions.
10. **Adding & Modifying Columns** — Direct assignment, `np.where`, `.assign()`, renaming, and dropping.
11. **Missing Data** — Identifying, filling (`fillna()`), dropping (`dropna()`), and interpolating gaps.
12. **`apply` & `map`** — Lookup dicts, string manipulations, and row-wise escape hatches.
13. **Date / Time** — The powerful `.dt` accessor, datetime conversions, and time-zone localization.
14. **String Operations** — The `.str` accessor, pattern matching, splitting, and regex group extraction.
15. **GroupBy — Split, Apply, Combine** — Aggregating data, multi-keys, and custom named aggregations.
16. **Merge & Concat** — Left, right, inner, and outer joins, plus vertical stacking of DataFrames.
17. **Pivot & Melt** — Reshaping data between human-readable wide formats and machine-analyzable long formats.
18. **Quick Visualization** — One-liner matplotlib wrappers (`.plot()`) for immediate gut-checks.
19. **End-to-End Real-World Workflow** — A fully complete, 5-step daily ETL pipeline in Python.
20. **Final Challenge** — Put your skills to the test with a real e-commerce data exercise.

---

## ⚡ The Power of Vectorization

One of the key mental models in Pandas is **vectorization** — running operations on entire columns at C-speed instead of looping through rows in Python.

```python
# ❌ The slow way — looping like it's 1999
prices = [10.0, 25.0, 7.5, 99.0]
with_tax = []
for p in prices:
    with_tax.append(p * 1.2)

#  The pandas way — vectorized and blisteringly fast
import pandas as pd
prices = pd.Series([10.0, 25.0, 7.5, 99.0])
with_tax = prices * 1.2
```

---

## 🛠️ The 5-Step Pipeline Structure

Chapter 19 shows you how to structure a production-grade data pipeline:

1. **Load**: Read raw transactional CSVs and product catalogs with correct types.
2. **Clean**: Lowercase inputs, filter out internal/test data, drop zero-revenue rows, and deduplicate.
3. **Enrich**: Left-merge catalog details (`validate="many_to_one"`) and calculate revenue, cost, and margin.
4. **Aggregate**: Group by product categories and run custom named aggregations.
5. **Report**: Export to Excel for business users and Parquet for long-term storage.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

*Made with ❤️ to help Python developers master data manipulation.*
