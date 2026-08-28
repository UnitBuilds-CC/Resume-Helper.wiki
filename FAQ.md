# FAQ

## General

### Is my data safe?
Yes. All data is stored locally on your machine. The AI client only reads your data when you explicitly ask it to compile or evaluate a CV. Nothing is sent to any server.

### Where is my data stored?
- **Desktop app:** `%APPDATA%\com.unitbuilds.resume-helper\`
- **Development:** `data/` directory in the project folder

### Can I use Resume Helper on Mac or Linux?
Currently Windows only. The Tauri framework supports Mac and Linux builds — contributions welcome.

### Do I need Node.js installed?
Not for the desktop app — it bundles Node.js. For development or MCP setup, yes (Node.js 18+).

## MCP / AI Integration

### Which AI clients are supported?
Any MCP-compatible client: Claude Desktop, Qoder, Cursor, and others.

### Does the AI write my CV for me?
No. The AI compiles your CV from YOUR scratch pads using YOUR words. It cherry-picks the most relevant blocks and skills for each job, but it doesn't invent experience.

### Can I use ChatGPT instead of Claude?
The MCP protocol works with any AI client that supports it. Check if your preferred client has MCP support.

### Why does the MCP server use a different database than the desktop app?
By design. The MCP server uses the project's `data/` directory (for development), while the desktop app uses AppData (for the installed app). This keeps development and production data separate.

## Troubleshooting

### The app shows a blank screen
The API server takes ~20 seconds to start on first launch. You'll see a loading spinner — this is normal. If it persists beyond 30 seconds, restart the app.

### "Failed to start API server"
Make sure the installation wasn't corrupted. Try reinstalling. If the issue persists, check if port 3000 is already in use by another application.

### PDF generation doesn't work
PDF generation requires Puppeteer (which bundles Chromium). In the desktop app, PDF generation may not work if Puppeteer isn't available. Use the "Copy" button to copy the CV content instead.

### My AI client can't connect to the MCP server
1. Make sure the `cwd` in your MCP config points to the correct directory
2. Make sure Node.js and npx are available
3. Restart your AI client after changing the config
4. Check the AI client's logs for specific error messages

### The red team score seems wrong
The AI evaluates based on the information in your scratch pads. If the score seems low, check:
- Are your blocks detailed enough?
- Do your skill tags match the job requirements?
- Have you added all relevant systems and experience?

Add more detail and re-evaluate.

## Tips

### How detailed should my blocks be?
Very. Include what you did, why you did it, how you did it, and what the outcome was. The more context you provide, the better the AI can match you to jobs.

### Should I add systems that seem unrelated?
Yes. You never know what will be your edge. That obscure system you worked on 5 years ago might be exactly what a future employer needs.

### How do I know when my CV is ready?
When your red team score hits 90+. At that point, you've addressed the major gaps and your CV is well-tailored to the role.

### Can I reuse compiled CVs?
Each compiled CV is tied to a specific job posting. But you can use them as inspiration for similar roles. The blocks and systems you've documented will be reusable across many applications.
