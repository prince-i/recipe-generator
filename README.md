# 🍲 Recipe Generator

Turn a photo of a dish or ingredient into a recipe with this lightweight Streamlit app. Upload a JPG or PNG, select **Generate Recipe**, and the app uses Google Gemini to produce recipe details.

## ✨ Features

- 🖼️ Upload a dish or ingredient photo
- 🤖 Generate a recipe using the Gemini API
- 📝 View the recipe name, ingredients, and instructions
- ⚡ Simple browser-based interface powered by Streamlit

## 🧰 Requirements

- Python
- A Google Gemini API key

Install the project dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Configure `GEMINI_API_KEY` in your environment or secret manager, then start the app:

```bash
streamlit run main.py
```

Do not put the API key in source code, README files, screenshots, or commits. If a key has ever been committed, revoke or rotate it; deleting it from the latest version does not remove it from Git history.

## 🔒 Privacy

- The app does not require a database; no database credentials or connection details are needed.
- When you request a recipe, the uploaded image is sent to Google Gemini for processing. Avoid uploading photos containing personal, confidential, or otherwise sensitive information.
- Keep API credentials in environment variables or an approved secret manager, and restrict access to them.

## 📁 Project files

- `main.py` — Streamlit interface and Gemini image-to-recipe request
- `requirements.txt` — Python dependencies
