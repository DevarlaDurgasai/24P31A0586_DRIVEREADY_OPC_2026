# Day 1 — LLM chatbot with LangChain and Groq

## Files
- `main.py` — Python code cells from Day 1 of the supplied notebook, kept in their original order.

## Setup
1. Install Python 3.10 or newer.
2. Create and activate a virtual environment (recommended).
3. Install the packages used in this day:
   ```bash
   pip install -r requirements.txt
   ```
4. Set your Groq API key as an environment variable named `GROQ_API_KEY`.
   - Windows PowerShell: `$env:GROQ_API_KEY="your_api_key"`
   - macOS/Linux: `export GROQ_API_KEY="your_api_key"`
5. Run:
   ```bash
   python main.py
   ```

## Important notes
- The original notebook was written for Google Colab. Some cells use `google.colab.userdata` and Google authentication. Those cells need to be adapted when running locally; see comments in `main.py`.
- Run code in order. Some days build on tools or variables created in earlier days, as in the original notebook.
- Day 4 uses Google Sheets and requires Google account authentication and Sheets API access.
- Day 5 builds on tools created on Day 4.
- Day 6 builds on the FAQ and order tools created in earlier days.
- Some cells are demonstrations or snippets rather than a single standalone application. This export preserves the notebook's learning sequence rather than silently changing its behavior.
