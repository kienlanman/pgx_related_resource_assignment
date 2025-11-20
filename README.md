# PharmGKB Variant Data Retrieval Tool

A pharmacogenomics (PGx) data retrieval system that enables natural language querying of PharmGKB (Pharmacogenomics Knowledge Base) data using LangChain SQL agents. This tool allows researchers and clinicians to interact with variant-drug relationships, clinical annotations, and gene-drug associations through conversational queries.

## Overview

This project provides:
- **Data Import Pipeline**: Imports PharmGKB TSV data files into a SQLite database
- **Natural Language Query Interface**: Uses LangChain SQL agents to answer pharmacogenomics questions in plain English
- **Multi-LLM Support**: Compatible with OpenAI GPT models, Anthropic Claude, Google Gemini, and other LangChain-supported LLMs

## Requirements

- **Python**: 3.12
- **Dependencies**: See Installation section below

## Project Structure

```
pgx_related_resource_assignment/
├── import_database/
│   ├── data_file/
│   │   ├── variant_drug_clinical.tsv          # Clinical variant-drug associations
│   │   ├── variant_drug_annotation.tsv        # Variant-drug annotations
│   │   └── variant_gene_drug_relationship.tsv # Gene-drug relationships
│   ├── import_pharmGKB_data.ipynb            # Data import notebook
│   └── pharmgkb_clinical_nov2025.sqlite      # Generated SQLite database
└── variant_data_retrieval_tool.ipynb         # Main query interface notebook
```

## Installation

1. **Clone or navigate to the project directory**:
   ```bash
   cd pgx_related_resource_assignment
   ```

2. **Install required Python packages**:
   ```bash
   pip install pandas sqlite3 langchain langchain-openai langchain-community langchain-experimental streamlit
   ```

   Or install individually:
   ```bash
   pip install pandas
   pip install langchain langchain-openai langchain-community langchain-experimental
   pip install streamlit  # Optional, for future web interface
   ```

3. **Set up your LLM API key**:
   - For OpenAI: Set `OPENAI_KEY` in the notebook or as an environment variable
   - For Anthropic Claude: Set `ANTHROPIC_API_KEY` environment variable
   - For Google Gemini: Set `GOOGLE_API_KEY` environment variable
   - For XAI Grok: Set `XAI_API_KEY` environment variable

## Usage

### Step 1: Import Data into Database

1. Open `import_database/import_pharmGKB_data.ipynb`
2. Ensure the TSV data files are present in `import_database/data_file/`
3. Run all cells in the notebook
4. This will create `pharmgkb_clinical_nov2025.sqlite` with three tables:
   - `variant_drug_clinical`: Clinical variant-drug associations (5,190 rows)
   - `variant_drug_annotation`: Variant-drug annotations (12,763 rows)
   - `variant_gene_drug_relationship`: Gene-drug relationships (61,832 rows)

### Step 2: Query the Database

1. Open `variant_data_retrieval_tool.ipynb`
2. Configure your LLM API key in the configuration section
3. Choose your preferred LLM model (default: GPT-4)
4. Run the cells to initialize the SQL agent
5. Ask questions in natural language, for example:
   - "Tell me about UGT1A1*1, UGT1A1*28 with irinotecan"
   - "What are the clinical implications of CYP2C19*2 for clopidogrel?"
   - "Show me all variants associated with warfarin"

## Features

- **Natural Language Queries**: Ask pharmacogenomics questions in plain English
- **Evidence-Based Responses**: Prioritizes Level 1A and 1B evidence according to CPIC, DPWG, FDA, and EMA guidelines
- **Star Allele Interpretation**: Correctly interprets diplotypes (e.g., CYP2C19*2/*3)
- **Multiple LLM Support**: Works with GPT-4, Claude, Gemini, Grok, and other LangChain-compatible models
- **Safe Query Execution**: Prevents destructive SQL operations (INSERT, UPDATE, DELETE, DROP)
- **Memory Efficient**: Uses chunked data import for large datasets

## Data Sources

The project uses data from **PharmGKB** (Pharmacogenomics Knowledge Base), a comprehensive resource that curates knowledge about the impact of genetic variation on drug response. The database includes:

- **Clinical Variants**: Variant-drug associations with evidence levels
- **Annotations**: Detailed variant-drug annotations
- **Gene-Drug Relationships**: Comprehensive gene-drug interaction data

## Database Schema

The SQLite database contains three main tables:

1. **variant_drug_clinical**: Clinical variant-drug associations
   - Columns: variant, gene, type, level of evidence, chemicals, phenotypes

2. **variant_drug_annotation**: Variant-drug annotations
   - Contains detailed annotation data

3. **variant_gene_drug_relationship**: Gene-drug relationships
   - Contains comprehensive gene-drug interaction data

## Example Queries

- "What variants affect warfarin metabolism?"
- "Tell me about CYP2D6 variants and codeine"
- "What is the evidence level for UGT1A1*28 and irinotecan?"
- "Show me all drugs affected by CYP2C19*2"

## Notes

- The agent is configured to limit results to 10 rows by default unless explicitly requested otherwise
- All SQL queries are verified before execution for safety
- The system prompt is optimized for clinical and research use cases
- Database file (`pharmgkb_clinical_nov2025.sqlite`) is generated after running the import notebook

## Troubleshooting

- **Database not found**: Ensure you've run the import notebook first
- **API key errors**: Verify your API key is correctly set in the notebook
- **Import errors**: Check that all TSV files are present in `import_database/data_file/`
- **Memory issues**: The import process uses chunked reading, but very large files may require additional memory

## License

This project is for educational and research purposes. Please refer to PharmGKB's terms of use for data usage guidelines.

## Acknowledgments

- **PharmGKB**: For providing the pharmacogenomics data
- **LangChain**: For the SQL agent framework
- **OpenAI/Anthropic/Google**: For LLM APIs

