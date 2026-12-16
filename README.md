# Guvi-Project
# Cart2Insights | Decoding E-Commerce Performance

Cart2Insights analyses marketplace sales, buyers, sellers, products, delivery performance and customer reviews. It uses Python, Pandas, SQLAlchemy, SQL, SciPy, Plotly and Streamlit.

**Dataset:** The nine uploaded Cart2Insights source CSVs match the [Olist public dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) byte for byte. Their fingerprints are in [source_sha256.txt](docs/source_sha256.txt). The project reports ZIP contains derived outputs. The data loader requires the nine original CSVs.

## Start in Colab

- Open **Cart2Insights_Analysis.ipynb** in Google Colab. It has 11 bold step headings. Each subheading has a short executable code cell followed by a saved blue output. To reproduce the results, run Setup and then the cells in order. Upload this submission ZIP when prompted. The setup fetches the verified public data if the nine source files are absent.
- Open **Cart2Insights_Presentation.html** in a browser. Use the arrow keys or the on-screen controls.
- Open [the ER diagram](docs/er_diagram.svg) and [data dictionary](docs/data_dictionary.csv) as references during the demo.
- The public [HCL GUVI AI/ML syllabus](https://www.guvi.in/mlp/artificial-intelligence-and-machine-learning-course) aligns this project with modules 2–7, covering Python, file handling, Pandas, SQL, EDA and visualization.

## Run on Windows

1. Extract this project, open PowerShell in the `Cart2Insights` folder, and use Python 3.11 or 3.12.

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
2. Run the project and open the dashboard. The first command uses the nine CSVs in `data/raw/` or retrieves the matching public data. To use a source ZIP, add `--zip "C:\path\source.zip"` to the first command.

   ```powershell
   .\.venv\Scripts\python.exe run_project.py
   .\.venv\Scripts\python.exe -m streamlit run app.py
   ```

Open [http://localhost:8501](http://localhost:8501) if no browser tab opens. Scripts also work on macOS/Linux with `python -m venv .venv` and `.venv/bin/python`.

## MySQL 8 setup

The default setup uses a local SQLite database. For a MySQL evaluation, create a dedicated project database and user in MySQL before you run the build and dashboard commands:

```sql
CREATE DATABASE cart2insights CHARACTER SET utf8mb4;
```

Give your project user schema creation, view creation and row read/write permissions in that database. Set the connection string in the same PowerShell session:

```powershell
$env:DATABASE_URL = 'mysql+pymysql://YOUR_USER:YOUR_URL_ENCODED_PASSWORD@localhost:3306/cart2insights?charset=utf8mb4'
```

The loader creates the nine tables and refreshes their contents on rerun. Use a database dedicated to the project. For a hosted dashboard, use a separate read-only database account and configure the connection string using environment secrets.

## Walk through the project

| Step | What to review |
| --- | --- |
| 1. Business questions | Which categories and states drive revenue? How many buyers repeat? Do delivery and payment outcomes matter? |
| 2. Dataset and ER diagram | [Methodology](docs/methodology.md) and [data dictionary](docs/data_dictionary.csv). |
| 3–5. Load, audit and clean | `pipeline.py` plus the raw, clean and IQR audit CSVs. |
| 6–7. SQL and features | `pipeline.py` defines primary/foreign keys. `sql/features.sql` defines order, buyer and seller views. |
| 8–9. EDA and hypotheses | `analytics.py` generates the interactive HTML EDA, Spearman matrix and JSON results. Open `outputs/eda.html` in a browser. |
| 10. SQL demo and dashboard | `sql/analysis.sql` contains joins, grouping and HAVING, a subquery, CTEs and window functions. `app.py` supplies six filterable views. |
| 11. Business actions | [Findings and recommendations](docs/business_insights.md) and the [demo walkthrough](docs/demo.md). |

The nine public CSVs loaded 99,441 orders and 96,478 had delivered status. Delivered merchandise revenue was R$13.22 million. Delivered order value averaged R$159.83 including freight. An observed delay corresponded to a 2.02-point lower average review in the inferential sample. The practical association with payment type was small.

## Git and submission

The source excludes raw data, credentials, local databases and regenerated outputs. In your own GitHub repository, use a private repository if your coursework requires it. The included Git bundle can be cloned to recover the local commit history:

```powershell
git clone .\Cart2Insights.git.bundle Cart2Insights-repository
```

