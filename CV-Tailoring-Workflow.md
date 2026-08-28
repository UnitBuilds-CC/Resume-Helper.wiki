# CV Tailoring Workflow

This is the complete workflow for tailoring a CV to a specific job posting using Resume Helper and an AI client.

## The Hiring Funnel Model

Resume Helper is built around a 3-phase hiring funnel:

1. **Phase 1 — Matching Filter:** Automated check for degree, years of experience, required skills. You either pass or get filtered out.
2. **Phase 2 — Soft Match:** AI scores your CV against the job posting. If you're not in the top 80%, you're filtered out.
3. **Phase 3 — Human Review:** A human reviewer sees the AI's one-paragraph summary of you. This is where niche experience matters.

The goal: get through all three phases with a high score.

## Step-by-Step Workflow

### Step 1: Prepare Your Data

Before compiling, make sure you have:
- Systems added to scratch pad 1
- Blocks with detailed descriptions and skill tags in scratch pad 2
- Template CV filled in
- At least one job posting added

### Step 2: Compile a Tailored CV

Tell your AI:

> "Compile a CV for job posting #1 using my scratch pads. Use `prepare_compilation` to get all the context, then write a tailored CV in Markdown that highlights the most relevant experience for this role. Save it with `save_compiled_cv`."

The AI will:
1. Call `prepare_compilation(job_posting_id=1)` to get all your data + the job posting
2. Analyze the job requirements against your experience
3. Write a tailored CV in Markdown, cherry-picking relevant blocks and skills
4. Call `save_compiled_cv(job_posting_id=1, content="...")` to save it

You'll see the compiled CV appear in the **Compiled CVs** page.

**Tips for better results:**
- Be specific in your prompt: "Emphasize my ERP integration experience and SecOps background"
- The AI uses YOUR words from your blocks — the more detailed your blocks, the better the output
- You can edit the compiled CV in the web UI if needed

### Step 3: Red Team Evaluation

Tell your AI:

> "Run a red team evaluation on compiled CV #1. Use `prepare_red_team` to get the context, then evaluate it through the 3-phase hiring funnel. Score it, identify gaps, and generate questions for anything I might be missing. Save with `save_red_team_result`."

The AI will:
1. Call `prepare_red_team(compiled_cv_id=1)` to get the compiled CV + all context
2. Evaluate Phase 1: Are you qualified? (degree, years, required skills)
3. Evaluate Phase 2: How well do you match? (0-100 score)
4. Evaluate Phase 3: What makes you exceptional? (one-paragraph summary)
5. Identify gaps between the job requirements and your scratch pads
6. Generate questions for each gap
7. Call `save_red_team_result(...)` with scores, analysis, and questions

You'll see results in the **Red Team** page and questions in the **Questions** page.

### Step 4: Iterate

Check your **Questions** page. For each question:

- **If you have the experience:** Answer it and add a new Block to your scratch pad with those details
- **If you don't:** Dismiss it

Then re-compile and re-run the red team:

> "I've added new blocks to my scratch pads. Re-compile the CV for job #1 and run the red team again."

Each compilation creates a new version. You can compare versions in the web UI.

**Target:** Keep iterating until your overall score hits 90+.

### Step 5: Export

Once you're happy with the result:

- **Copy:** Click "Copy" on the compiled CV to copy the Markdown to your clipboard (paste into email/application forms)
- **PDF:** Click "Download PDF" to get a polished PDF document

## Example Prompts

### Basic Compilation
> "Compile a CV for job posting #1. Use prepare_compilation, write a tailored CV, and save with save_compiled_cv."

### Focused Compilation
> "Compile a CV for job #1, emphasizing my Kubernetes and CI/CD experience. The job is heavily focused on container orchestration."

### Red Team
> "Red team compiled CV #1. Evaluate through all 3 phases, score it, and generate questions for gaps."

### Full Iteration
> "I answered the questions and added 3 new blocks. Re-compile for job #1 and run the red team again."

## Understanding Your Scores

| Score | Meaning |
|-------|---------|
| 90-100 | Exceptional fit — you're the Cinderella's slipper |
| 70-89 | Strong match — minor gaps to address |
| 50-69 | Decent fit — needs more tailored experience |
| Below 50 | Poor fit — consider if this role is right for you |

## The Power of Niche

The key insight behind Resume Helper: it's often the smallest, most seemingly insignificant experience that makes you perfect for a job.

Example: You did tech support on Sage Pastel years ago. The company you're applying to is building an ERP system that interfaces with Sage Evolution. That "insignificant" experience is now your biggest asset — no degree can make up for it.

That's why the scratch pads matter. Write everything down. You never know what will be your edge.
