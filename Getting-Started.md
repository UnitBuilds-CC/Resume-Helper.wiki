# Getting Started

## Installation

1. Download the [installer](https://github.com/UnitBuilds-CC/Resume-Helper/releases/download/v1.0.0/Resume.Helper_1.0.0_x64-setup.exe) (77MB)
2. Run the installer — it'll set up everything automatically
3. Launch Resume Helper from your Start Menu

The first launch takes ~20 seconds while the API server initializes. You'll see a loading spinner — this is normal.

## First Steps

### 1. Add Your Systems (Scratch Pad 1)

Go to **Systems** and add every system you've worked on. Don't filter — even seemingly unrelated experience can be your edge.

Example:
- **Name:** Sage Pastel
- **Industry:** Finance
- **Description:** Accounting software for small businesses
- **Notes:** Did tech support for 2 years

### 2. Add Your Blocks (Scratch Pad 2)

Go to **Blocks** and write detailed descriptions of what you did, why, and how. Tag each block with relevant skills.

Example:
- **Title:** Sage Pastel Integration
- **Content:** Built a custom integration layer between Sage Pastel accounting and our internal ERP system. Handled data sync, error recovery, and real-time reporting.
- **Skills:** C#, SQL Server, Sage Pastel, ERP

### 3. Set Up Your Template CV

Go to **Template CV** and fill in:
- Personal info (name, email, phone, location, LinkedIn)
- Education history
- Employment history

This is the skeleton that every compiled CV starts with.

### 4. Add a Job Posting

Go to **Job Postings** and add a job you want to apply to. You can:
- Paste the job description directly
- Upload a PDF, DOCX, TXT, or MD file

### 5. Connect Your AI Client

This is where the magic happens. See [[MCP-Setup]] for detailed instructions on connecting your AI client.

Once connected, tell your AI:

> "Compile a CV for job posting #1 using my scratch pads. Use prepare_compilation to get all the context, then write a tailored CV in Markdown. Save it with save_compiled_cv."

### 6. Review and Iterate

Check your **Compiled CVs** to see the result. Then run a red team evaluation:

> "Run a red team evaluation on compiled CV #1. Use prepare_red_team to get the context, then evaluate it through the 3-phase hiring funnel and score it. Save with save_red_team_result."

Check your **Questions** page for gap-analysis questions. Answer them, add new blocks, and re-compile until your score hits 90+.

## Data Storage

All your data is stored locally in your AppData directory:
- **Windows:** `%APPDATA%\com.unitbuilds.resume-helper\`

Your data never leaves your machine. The AI client reads it via MCP when you explicitly ask it to compile or evaluate.
