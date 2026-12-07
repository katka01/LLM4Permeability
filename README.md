# LLM4Permeability: Extracting Permeability Data with Context from Literature Using Large Language Models

Code accompanying the manuscript *LLM4Permeability: Extracting Permeability Data with Context from Literature Using Large Language Models* (Storchmannová, Juklová, Yesylevskyy, Berka).

The pipeline extracts experimental Caco-2 permeability values and their experimental conditions (transport direction, donor concentration, pH, temperature, stirring, transporter inhibitors, transport medium, cell culture and assay duration) from scientific articles and their supplementary information. It uses a large language model (GPT-oss-120b) in two steps: a summary of the experimental methodology, followed by a structured extraction guided by a JSON schema. Compound structures (SMILES) are retrieved from ChEMBL 36.

## Repository contents

| File | Purpose |
|---|---|
| `01_download_europepmc.ipynb` | Step 1: downloads full-text JATS XML and supplementary files from Europe PMC |
| `02_prepare_inputs.ipynb` | Step 2: reduces the articles, extracts tables, converts SI files and collects the inputs of each paper |
| `03_llm_extraction.ipynb` | Step 3: two-step LLM extraction for one paper and SMILES lookup in ChEMBL |
| `04_postprocessing.ipynb` | Step 4: merges the per-paper outputs, converts units, standardizes structures and names |
| `05_data_analysis.ipynb` | Analysis: extraction accuracy and variability of permeability values (Figures 3–5) |
| `06_efflux_inhibitors.ipynb` | Analysis: effect of efflux inhibitors on the efflux ratio (Figure 6) |
| `INSTRUCTIONS_1_FreeText.txt`, `INSTRUCTIONS_2_Tables.txt` | System prompts of the first and second LLM step |
| `json_schema.json` | JSON schema of the structured output |
| `Table of permeability units.xlsx`, `Table of concentration units.xlsx` | Unit-conversion tables used in step 4 |
| `dois.xlsx` | The 100 articles of the proof-of-concept dataset (`file_name`, `DOI`) |

The raw article texts extracted from the papers cannot be shared due to publisher copyright - they can be analyzed only locally. However, they can be regenerated from the paper DOIs in `dois.xlsx` as described below.

## Installation

The results reported in the article were produced with Python 3.11.15; Python 3.11 is recommended.

```bash
pip install -r requirements.txt
```

The ChEMBL 36 SQLite database (several GB) is downloaded automatically by `chembl_downloader` on first use.

Optional tools:
- [GROBID](https://github.com/kermitt2/grobid) to convert PDF articles and PDF supplementary files to XML.
- [LibreOffice](https://www.libreoffice.org/) to convert legacy Word (`.doc`) supplementary files. On Windows, an installed Microsoft Word can be used instead (requires `pip install pywin32`).

## Model access

The notebooks call GPT-oss-120b through the OpenAI-compatible API of the Czech national e-infrastructure for research ([e-INFRA CZ](https://www.e-infra.cz/)). Set your API key as an environment variable before starting Jupyter:

```bash
export EINFRA_API_KEY="your-key"         # Linux/macOS
$env:EINFRA_API_KEY="your-key"           # Windows PowerShell
```

Without e-INFRA access, the same open-weight model can be run locally with any OpenAI-compatible server, such as [Ollama](https://ollama.com/), [LM Studio](https://lmstudio.ai/) or [vLLM](https://docs.vllm.ai/). Change `base_url`, `api_key` and `model` in `03_llm_extraction.ipynb`. GPT-oss-120b needs a GPU with about 80 GB of memory; the smaller GPT-oss-20b runs on consumer hardware. The results in the article were obtained with GPT-oss-120b (temperature = 0, top_p = 1); other models may give different extraction quality.

## Running the pipeline

All paths are relative to the repository root. Run the notebooks in this order:

1. **`01_download_europepmc.ipynb`** reads `dois.xlsx` and saves each available article as `data_for_analysis/{file_name}.xml`. Supplementary files are unpacked into `data_for_analysis/SI/` and prefixed with the paper's `file_name`.
   Articles that are not available in Europe PMC must be obtained as PDF, converted to XML with GROBID and saved as `data_for_analysis/{file_name}.xml`. Their supplementary files go to `data_for_analysis/SI/`, with names starting with `{file_name}_`. PDF supplementary files must also be converted with GROBID.
2. **`02_prepare_inputs.ipynb`** creates `data_for_analysis/final_inputs/{file_name}/` for every paper. Tables are first extracted into Excel files; check and correct them manually before they are converted to Markdown (see the Supporting Information of the article for the corrections we made).
3. **`03_llm_extraction.ipynb`** processes one paper at a time: set `INPUT_FOLDER` to the paper's folder in `data_for_analysis/final_inputs/` and run the notebook. It writes `output_text.txt` (first LLM step) and `output_table.csv` (extracted records with SMILES) into that folder.
4. **`04_postprocessing.ipynb`** merges all `output_table.csv` files into `final_dataset/merged_output_table.csv` and writes the final dataset to `final_dataset/final_dataset.xlsx`.

## Reproducing the figures without rerunning the extraction

The final dataset and the manual evaluation of the extraction are part of the Supporting Information of the article. Copy these two files into a `final_dataset/` folder in the repository root:

- `final_dataset.xlsx`
- `Accuracy of Data Extraction.xlsx`

Then run `05_data_analysis.ipynb` and `06_efflux_inhibitors.ipynb`. The figures are saved as PNG files (300 dpi) in `final_dataset/`.

LLM outputs are not fully deterministic, even with temperature = 0, so rerunning step 3 may give slightly different records.

## Citation

If you use this code, please cite the article (citation will be added after publication). 

The code is archived on Zenodo: version v1.0.0, used for the results reported in the article, [doi:10.5281/zenodo.24945899](https://doi.org/10.5281/zenodo.24945899); all versions, [doi:10.5281/zenodo.24945898](https://doi.org/10.5281/zenodo.24945898).

## License

MIT
