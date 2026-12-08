# Email Action Extractor

A command-line tool that takes the text of an email and returns a validated JSON summary (key points, what's being asked, deadline, and whether I need to act), for me.

## What it looks like

![Sample output: a Q3 budget email turned into a summary and one action item](images/demo.png.png)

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

## How I tested it

Expected answers were written before each run. On my first five emails the score went from 60% to 80% to 100% as I fixed the schema. Because I had tuned the schema on those emails, I then ran five fresh ones: 10 of 10 runs matched on action items. Average cost was about $0.0003 per email at paid rates.

## What broke

**1. The output was valid but wrong.** A summary said "Kemi confirmed the meeting works" when no meeting was mentioned. Pydantic accepted it, because it checks the shape of the data, not whether it is true. Another run mixed up "you" and "the sender". Fix for the second: a system instruction saying who "you" and "the sender" are. The first still appears in some runs, so it is a known limit.

**2. An empty field came back as the text "None".** For an email that asked for nothing, `sender_ask` was typed as a string, so the model wrote the word "None". Typing it `str | None` let it return a real null.

**3. My own example got copied.** I tightened one field's description and included an example. The model repeated it word for word and dropped two of the three eligibility requirements. Fix: say "list ALL requirements" and remove the example.

**4. A dropped connection crashed the script.** My error handling only caught errors Google sent back, and a lost connection never got that far. Fix: also catch connection failures, retry temporary errors (5xx, timeouts) with growing waits, and never retry 4xx errors, which are my own mistakes.