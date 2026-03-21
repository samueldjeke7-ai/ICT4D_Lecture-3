# The 7-Step Data Pipeline Methodology

Based on the [Civic Literacy Initiative](https://civicliteraci.es/data-pipeline/), the Data Pipeline is a modular, structured approach to managing data projects of any scale.

## The Seven Steps

1.  **Define**: Translates broad themes into specific, testable hypotheses. The key objective is creating a "horizon table"—a blueprint of the exact variables (columns) needed before data collection begins.
2.  **Find**: Identifies where the necessary data lives (open portals, APIs, archives). If exact data is unavailable, "proxy indicators" are identified to approximate the required information.
3.  **Get**: The technical extraction of data. Methods range from simple downloads (CSV, JSON) to complex tasks like web scraping, OCR for PDFs, or manual field surveys.
4.  **Verify**: A rigorous check for trustworthiness and structural integrity before processing. This includes creating a "data dictionary" and using statistical checks to flag anomalies or missing values.
5.  **Clean**: Transforms raw data into a populated "horizon table" through **Tidying** (fixing structure), **Editing** (correcting values/handling missing data), and **Consolidation** (merging datasets).
6.  **Analyze**: Cleaned data is tested against the original hypotheses. A formal "analysis plan" ensures the process is reproducible, using descriptive, inferential, or predictive methods.
7.  **Present**: Communicates findings by balancing **Data** (precision), **Design** (impact), and **Message** (narrative) through effective mediums like visualizations or reports.

---

## Overall Process Summary

The Data Pipeline is not a strictly linear path but a **dependency graph of discrete tasks**. It emphasizes **"tabular thinking"**—designing the final output first to guide the entire workflow. 

While the steps provide a logical sequence, the process is highly iterative, often involving parallel tracks (e.g., cleaning two datasets simultaneously) and frequent loops (e.g., returning to "Define" if data gaps are discovered during the "Find" stage). This methodology ensures that every analytical insight is grounded in a documented, verifiable, and reproducible workflow.
