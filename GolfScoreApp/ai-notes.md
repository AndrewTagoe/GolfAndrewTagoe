# AI Notes

## Tools Used
-ChatGPT (GPT-5) for code generation, documentation, and layout design.
- HTML/CSS/JS core technologies.
- LocalStorage API for browser persistence.

---

## Key Prompts
1. "I want to build a working mobile responsive web app that keeps score of a golf game."
2. "Use JavaScript, CSS, and HTML in one file."
3. "Make it visually appealing"
4. "Include undo, clear, reset, and local storage."
5. "The app should record scoring for a golf game. 9 or 18 holes selectable at the start. 1 to 4 players, two teams. "
6. "The app should allow input strokes per hole, auto-calculate player totals and team totals and should be visible."
---

## Suggestions Accepted / Edited
- Accepted responsive single-page layout (cleaner UX).
-  Edited color scheme for better contrast.
-  Kept one-file design for simplicity and portability.
-  Simplified team functionality for MVP (future work).

---

## Reflection on Accuracy 
- Verified functionality by running in browser and VS Code.
- Confirmed localStorage saves data across reloads.
- Tested on mobile and desktop .
- Verified undo and clear work as expected.
- No backend  required.

### Pitfalls
- Must handle accidental text input formatting (contenteditable cells).
- Undo limited to per-edit stack.

### Verification Steps
- Tested score entry and total updates.
- Reloaded page to confirm persistence.
- Cleared and reset game to verify localStorage removal.
