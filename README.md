# LangChain CV Parser

A Kaggle project that extracts structured profile information from a CV PDF and returns it as a Python dictionary (JSON-compatible).

## What it does

1. Loads CV text from a PDF using LangChain's `PyPDFLoader`.
2. Sends the text to the `mistralai/Mistral-7B-Instruct-v0.2` model.
3. Uses a LangChain `PromptTemplate` and `StructuredOutputParser` to request fields such as name, email, education, skills, and experience.
4. Serves the parser through a FastAPI endpoint.
5. Provides a Streamlit interface for uploading a PDF and viewing the parsed profile.

## Tools used

- Python
- Kaggle Notebooks
- Hugging Face Transformers
- LangChain
- FastAPI
- Streamlit
- Ngrok

## Running the project

1. Open the notebook in Kaggle and attach the CV PDF dataset.
2. Enable a GPU accelerator if available.
3. Run the notebook cells in order to install packages, load the model, define the parser, and start the API and Streamlit app.
4. Open the Ngrok URL printed by the notebook.
5. Enter the API key configured in the notebook, upload a CV PDF, and select **Extract profile**.

The Kaggle session must remain active while using the app. The Ngrok URL may change when a new tunnel starts.

## Output format

The parser returns a dictionary with this general structure:

```json
{
  "full_name": "Candidate name",
  "email": "candidate@example.com",
  "education": [
    {
      "degree": "Degree",
      "institution": "Institution",
      "year": "Year"
    }
  ],
  "skills": ["Skill 1", "Skill 2"],
  "experience": [
    {
      "role": "Job title",
      "company": "Company",
      "years": "Dates"
    }
  ]
}
