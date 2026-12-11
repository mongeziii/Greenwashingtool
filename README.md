# Greenwashing Risk Detection Tool

> A Python-based Streamlit application that identifies potential greenwashing risks by analysing inconsistencies between corporate sustainability targets, reported ESG performance, disclosure quality, and external assurance.

## Overview

Greenwashing occurs when organisations present their environmental, social, and governance (ESG) performance in a misleading or overly positive manner without sufficient evidence to support their sustainability claims.

The Greenwashing Risk Detection Tool addresses this challenge by providing a structured, data-driven approach to identifying potential inconsistencies in corporate sustainability disclosures.

Developed as Phase 5, Solution Option 3 of the APFA802 brief, the application implements a Composite Greenwashing Risk Score (0–100) for each company using three measurable disclosure-related risk indicators.

The tool analyses sustainability target performance, reporting quality, and external assurance coverage to highlight areas that may require further investigation.

It is designed as a standalone companion application to the ESG-to-Financial Decision Intelligence Dashboard, using the same underlying six-sheet dataset while providing a different analytical focus.

**Important:** The application is a screening and risk-identification tool. It does not establish or prove that a company is engaging in greenwashing. Its results should be interpreted as indicators requiring further investigation and manual verification.

## Features

### 1. Composite Greenwashing Risk Scoring
- Calculates a composite risk score ranging from 0 to 100 for each company.
- Combines three weighted risk indicators:
  - Target Follow-Through Risk (40%).
  - Disclosure Quality Gap (35%).
  - High-Stakes Assurance Gap (25%).
- Categorises companies into three risk levels:
  - Lower Risk: Below 40.
  - Moderate Risk: 40–69.
  - Elevated Risk: 70 and above.

### 2. Target Follow-Through Analysis
- Evaluates disclosed sustainability targets.
- Identifies targets marked as not achieved or worsened.
- Flags targets where progress cannot be calculated using the available disclosures.
- Highlights potential gaps between sustainability commitments and reported outcomes.

### 3. Disclosure Quality Analysis
- Evaluates company reporting quality using the Reporting Quality Index (0–8).
- Identifies weakly scored sustainability indicators.
- Calculates the disclosure quality gap using the inverse of the average reporting quality score.

### 4. External Assurance Gap Detection
- Identifies sustainability indicators associated with stated targets or financial and operational narratives.
- Highlights high-stakes indicators that lack external assurance.
- Calculates the proportion of relevant indicators without external assurance.

### 5. Sustainability Language Analysis
- Performs supplementary keyword-based text analysis on materiality disclosures.
- Searches for vague or promotional sustainability terminology.
- Identifies excerpts that may require additional manual review.
- Keeps language analysis separate from the composite risk score.

### 6. Interactive Company Analysis
- Provides company-level drill-down functionality.
- Displays the specific targets, indicators, and disclosure excerpts contributing to identified risks.
- Maintains traceability to the original source reports and page references.

### 7. Flag Log and Data Export
- Consolidates individual risk flags across companies.
- Provides filtering functionality for reviewing identified issues.
- Supports CSV downloads for reporting, documentation, and further analysis.

### 8. Methodology and Limitations
- Documents the scoring formula and component weights.
- Explains risk classification thresholds.
- Communicates analytical assumptions and limitations.
- Emphasises the importance of reviewing original sustainability reports before drawing conclusions.



**Live Demo:** https://greenwashingtool.onrender.com/

## Technology Stack

- **Programming Language:** Python
- **Application Framework:** Streamlit
- **Data Processing:** Pandas
- **Data Visualisation:** Streamlit charting capabilities and supported visualisation libraries used in the application.
- **Data Sources:** CSV files derived from the underlying ESG dataset.
- **Data Analysis:** Composite risk scoring, indicator analysis, text mining, and disclosure assessment.
- **Version Control:** Git and GitHub
- **Development Environment:** Visual Studio Code

## Architecture

The application follows a data-driven architecture in which disclosed ESG information is processed into structured risk indicators and presented through an interactive Streamlit interface.

### Data flow

1. **Data Input:** The application loads the underlying ESG dataset, including target performance, reporting quality, and materiality disclosures.
2. **Data Processing:** Python and Pandas are used to organise and prepare the relevant datasets.
3. **Risk Calculation:** Three weighted indicators are calculated and combined into a composite greenwashing risk score.
4. **Text Analysis:** Materiality disclosures undergo supplementary keyword-based analysis to identify potentially vague or promotional language.
5. **Visualisation:** Streamlit presents company-level scores, risk breakdowns, individual flags, and supporting disclosure information.
6. **Export:** Users can filter identified flags and download the results as CSV files.

## Getting Started

### Prerequisites

Ensure the following software is installed:

- Python 3.10 or later (use the version supported by the project's dependencies).
- pip (Python package manager).
- Git.
- Visual Studio Code or another Python-compatible IDE.

### Installation

Clone the repository:

```bash
git clone https://github.com/mongeziii/REPOSITORY-NAME.git
```

Navigate into the project directory:

```bash
cd REPOSITORY-NAME/greenwashing_tool
```

Create a virtual environment:

```powershell
python -m venv venv
```

Activate the virtual environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

For Linux or macOS:

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

The application uses the underlying ESG dataset and its associated CSV files.

Ensure that the required data files are available in the expected project directories before running the application.

Relevant datasets include:

- `targets.csv` – sustainability target performance.
- `reporting_quality.csv` – reporting quality and external assurance information.
- `materiality.csv` – materiality disclosures and sustainability-related text.

No external API credentials are specified in the current project documentation.

Do not commit private credentials, database passwords, API keys, or sensitive company information to GitHub.

## Usage

After installing the dependencies, start the application:

```bash
streamlit run app.py
```

Streamlit will provide a local URL, normally:

```text
http://localhost:8501
```

Open the URL in your browser.

### Using the application

1. Open the Overview page to compare composite greenwashing risk scores across companies.
2. Examine the risk classification and component breakdown.
3. Navigate to Company Drill-Down to investigate the factors contributing to an individual company's score.
4. Open the Flag Log to review and filter identified disclosure risks.
5. Export the relevant flags as a CSV file for additional analysis.
6. Review Methodology & Limitations to understand the scoring assumptions and interpretation of results.

## Project Status

**Status: Implemented standalone analytical artefact.**

The documented application functionality includes:

- Composite greenwashing risk scoring.
- Target follow-through analysis.
- Reporting quality assessment.
- High-stakes external assurance gap detection.
- Supplementary sustainability language analysis.
- Interactive company-level investigation.
- Filterable risk flag reporting.
- CSV export functionality.
- Methodology and limitations documentation.

Future enhancements may extend the analytical capabilities and improve the integration between this application and the main ESG-to-Financial Decision Intelligence Dashboard.

## What I Learned

Through this project, I developed practical experience in applying data analytics to ESG reporting and corporate sustainability assessment.

Key learning areas include:

- **Data Processing:** Using Python and Pandas to prepare, structure, and analyse multiple datasets.
- **Risk Modelling:** Designing a weighted composite scoring model to quantify potential disclosure-related risks.
- **Data Quality Assessment:** Evaluating reporting completeness, disclosure quality, and external assurance gaps.
- **Text Mining:** Applying keyword-based content analysis to identify potentially vague or promotional sustainability language.
- **Data Visualisation:** Developing interactive dashboards that communicate complex analytical findings clearly.
- **Analytical Reasoning:** Translating sustainability disclosures into measurable indicators while considering data limitations and potential biases.
- **Explainable Analytics:** Maintaining traceability between calculated risk scores and the underlying disclosures that contribute to them.

The project strengthened my understanding of how data analytics and business intelligence can support more transparent, evidence-based corporate decision-making.

## Future Improvements

- Introduce more advanced natural language processing (NLP) to improve sustainability claim analysis.
- Incorporate historical ESG performance to identify changes in disclosure patterns over time.
- Develop automated comparisons between sustainability commitments and actual reported outcomes.
- Introduce sector-specific risk benchmarks to account for differences in ESG reporting maturity.
- Integrate additional ESG datasets and independent assurance information.
- Develop automated report generation for management and investment stakeholders.
- Explore machine learning techniques for identifying unusual patterns in corporate sustainability disclosures.
- Integrate the standalone application with the ESG-to-Financial Decision Intelligence Dashboard.

## Author

**Elihle Mongezi Shezi**

Aspiring Data Analyst | Business Intelligence | Data Analytics | Software Development

GitHub: https://github.com/mongeziii

## Licence

No licence has been selected yet. All rights reserved unless otherwise specified by the author.
