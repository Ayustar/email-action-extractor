# Email Action Extractor

A command-line tool that takes the text of an email and returns a validated JSON summary (key points, what's being asked, deadline, and whether I need to act), for me.

## Why I built this

I wanted to know what an email asks of me without reading the whole thing.
Partway through I found that Gmail already offers summaries, so I didn't build
this to compete with it. I built it to learn how to make a model's output
reliable enough for code to use: a fixed JSON shape, validation, retries,
a test set with expected answers, and a cost log.

## How to run it

You need Python 3.9 or newer and a free Google AI Studio API key.

1. **Get the code**

   ```
   git clone https://github.com/Ayustar/email-action-extractor.git
   cd email-action-extractor
   ```

2. **Create a virtual environment and install the libraries** (Windows PowerShell)

   ```
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

   On Mac or Linux, activate with `source .venv/bin/activate` instead.

3. **Set your API key** for this terminal session. Get a key at
   [Google AI Studio](https://aistudio.google.com). Never put it in a file.

   ```
   $env:GEMINI_API_KEY = "your-key-here"
   ```

   On Mac or Linux: `export GEMINI_API_KEY="your-key-here"`

4. **Add an email and run it.** Copy a sample email into `email.txt`:

   ```
   copy emails\01_tunde.txt email.txt
   python week2_tool.py
   ```

   On Mac or Linux, use `cp` instead of `copy`. To try your own email, paste its text into `email.txt`. Remove private details first, because the text is sent to Google's servers.