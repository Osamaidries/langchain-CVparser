# LangChain CV Parser

A Kaggle notebook that extracts profile information from a CV PDF and returns it as structured JSON using Hugging Face Transformers and LangChain’s output parser.

## What it extracts

- `full_name`
- `email`
- `education`: degree, institution, and year
- `skills`: a list of skills
- `experience`: role, company, and years

## How it works

1. Load the CV PDF with LangChain’s `PyPDFLoader`.
2. Load the `mistralai/Mistral-7B-Instruct-v0.2` model and tokenizer from Hugging Face.
3. Create a prompt with `PromptTemplate` and the parser’s format instructions.
4. Generate a response from the model.
5. Use `StructuredOutputParser` to parse the JSON response into a Python dictionary.

## Run in Kaggle

1. Create a Kaggle notebook and attach your CV PDF as an input dataset.
2. Set the notebook accelerator to **GPU**.
3. Install the required packages using the notebook’s install cell.
4. Set `pdf_path` to the location of your PDF under `/kaggle/input`.
5. Run the notebook cells in order.

The model weights are downloaded from Hugging Face when the model is first loaded. Model access may require signing in to Hugging Face.

## Example output

The example below uses fictional data:

```json
{
  "full_name": "Jordan Lee",
  "email": "jordan.lee@example.com",
  "education": [
    {
      "degree": "B.Sc. Computer Science",
      "institution": "Example University",
      "year": 2024
    }
  ],
  "skills": ["Python", "Machine Learning"],
  "experience": [
    {
      "role": "Data Analyst",
      "company": "Example Company",
      "years": "2022–2024"
    }
  ]
}
