GitHub Copilot — Simple Local Web Page Demo
Goal: a quick, repeatable demo you can run locally to show GitHub Copilot’s capabilities using just a simple HTML + JS webpage. No cloud deployment needed.
 

Setup
· Create an empty folder for the demo (e.g. copilot-demo).
· Open the folder in VS Code (or github.dev online editor).
· Make sure GitHub Copilot and Copilot Chat extensions are enabled.
 


Step-by-step demo script
Demo #1 — Introduction & Foundations
1. Create instruction file
.github/copilot-instructions.md
Create this file inside .github/ folder:
- Always use 2-space indentation and double quotes.
- Prefer semantic HTML5 structure: header, nav, main, section, footer.
- Use clean, readable CSS in a <style> tag or separate file when asked.
- Make the layout responsive with flexbox or grid.
- When asked for upgrades, generate professional-looking UI elements: navbars, tabs, tables, hero sections.
- Keep JavaScript vanilla ES6 (no frameworks).
- When asked to add information about GitHub Copilot, summarize clearly in short paragraphs and add tables or lists where useful.
- Write accessible markup (labels for buttons, alt text for images if any).
-“Let's think step by step” strategy
 
Then add “- Always start with "Hi Koral!"
 
 
2. Scaffold a simple HTML page
Open a new file index.html and press Ctrl+I (Copilot inline chat), then type:
Create a minimal HTML5 page titled "Copilot Demo" with a centered heading "Hello from Copilot" and a button that shows an alert when clicked.
Accept Copilot’s suggestion.


3. Add CSS Styling
Select the <style> block or the <head> tag and press Ctrl+I:
Add CSS to center the text vertically and horizontally, use a light blue background, and style the button with padding and rounded corners.
Accept the edit and show the result.
 


4. Add a JavaScript Interaction
Select the <script> section or create a new <script> tag. Then press Ctrl+I:
Make the button show a random Github Copilot Tips from an array when clicked.
Accept the edit, save, and open index.html in the browser to demonstrate.
 
Run:
start "c:\Users\ktarshish\OneDrive - Microsoft\VBDs IP Kit\AI Workshops\GitHub CoPilot Fundementals\new-demo\index.html"

 
5. Change the JavaScript Interaction
Select the <script> section tag. Then press Ctrl+I:

Make the button show a random Github Copilot Tips from
https://docs.github.com/en/copilot/reference/cheat-sheet
Accept the edit, save, and open index.html in the browser to demonstrate.
 
 
6. Show Inline Copilot Skills
    · Use /explain on a JS function.
    · Use /fix to correct a deliberate syntax error.
    · Use /tests to auto-generate a quick Jest test (demonstrate the context-awareness).
(mark all the code)
 
7. @workspace Participant
    · Ask: @workspace What can I add to make this page more interactive?
    Show Copilot’s creative responses.
 
 
Demo #2 — Feature Expansion and Context Awareness
· 6. Phase 2 — Prompt Copilot to "Upgrade the Website"
Upgrade this simple page into a professional landing page for a GitHub Copilot demo with:
- A navigation bar with tabs: Overview, Pricing, Chat, Best Practices
- Each tab should show relevant content about GitHub Copilot (use placeholder text and tables where helpful)
- Add a modern, attractive style (use CSS grid or flexbox, nice fonts, hover effects)
- Make the layout responsive for mobile
- spread it to multiple files and structure
 
 
7. Use Slash Commands and Chat Variables
· Select the function Copilot generated and type /explain #selection to have Copilot explain it.
· Try /tests (it will generate a basic test suggestion using Jest — just to show the feature).
· Ask /optimize (Show how Copilot keeps context across files)
 





8. Use @ Participants
Type in chat:
@workspace Do you have any more suggestions for my site?
Once in Edit mode – just suggest, not doing anything
Agent mode - 
Show how Copilot gives you creative ideas.
 
 
· 

9. Integrate GitHub workflow
Type in chat:
 “Add, commit, and push my latest changes to the repo https://github.com/KoralTarshish/Copilot_demo.git”
 
10. Ask Questions About Git Changes
“Which files changed the most this week?”
 
11. Write Unit Tests
· Create /tests folder and prompt:
“Generate Jest unit tests for script.js functions.”
12. Integration Tests
· “Add an integration test to check DOM behavior in index.html.”
 
 
Demo #3 — Prompt Engineering
Steps:
1. Role Prompting
    o In chat:
“You are a senior front-end engineer. Refactor my JS to be more modular.”
    o Then show results using /explain to understand what changed.
2. One-shot Example
    o “Convert this JS snippet into TypeScript (one-shot example).”
3. Few-shot Example
    o “Here are two example functions with comments. Write a new one following the same structure.”
4. Code Translation
    o “Translate this JS to Python (few-shot pattern).”
5. Code Refactoring
    o “Refactor the project to use modules and ES6 imports.”
6. Prompt Refinement Techniques
    o Show “bad vs. good” prompt examples.
    o Show structured prompting (“I want: [Goal], [Style], [Constraints]”).
 
 
10. redirect to real demo video
Type in chat:
redirect to https://www.youtube.com/watch?v=KqWUsKp5tmo while clicking the "Watch Demo" button
 
 
Demo #4 — Advanced Techniques & GitHub MCP
 
10. Use @ Participants
Type in chat:
@Azure (after login) and ask something about your resources.
 
11. Show Github models
https://github.com/marketplace?type=models
 
12. MCP for Github (Remote GitHub MCP Server)  -Model Context Protocol
https://github.com/github/github-mcp-server
Create .vscode folder (in the root) , under it – create mcp.json file
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}


start, login and sign in.
then ask: “List all my repos”
Show all tools and options that you can do



 
אם רוצים להראות MCP מקומי אז חייבים שיהיה לנו מותקן דוקר והוא צריך לרוץ ועושים שימוש ב PAT (personal access token) ולא ב SSO
{
  "mcp": {
    "inputs": [
      {
        "type": "promptString",
        "id": "github_token",
        "description": "GitHub Personal Access Token",
        "password": true
      }
    ],
    "servers": {
      "github": {
        "command": "docker",
        "args": [
          "run",
          "-i",
          "--rm",
          "-e",
          "GITHUB_PERSONAL_ACCESS_TOKEN",
          "ghcr.io/github/github-mcp-server"
        ],
        "env": {
          "GITHUB_PERSONAL_ACCESS_TOKEN": "${input:github_token}"
        }
      }
    }
  }
}
 
 
 
Demo Checklist
☐ Scaffold HTML page with Copilot
☐ Use inline chat (Ctrl+I) to add styles
☐ Add JS interaction with Copilot
☐ Use /explain on selected code
☐ Show a quick edit request
☐ Show @workspace idea generation
This keeps the demo short (5–10 minutes) and runs entirely on your machine.

From <https://microsofteur-my.sharepoint.com/personal/mluxemburg_microsoft_com/Documents/Microsoft%20Teams%20Chat%20Files/Git%20Hub%20Copilot%20—%20Bottom-up%20Demo%202.docx> 
