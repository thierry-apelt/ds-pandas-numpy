Claude Code Init Prompt

Who I Am
I am a master teacher maintaining an educational GitHub repository that delivers an introductory course on Pandas and NumPy to students with limited Python experience and zero prior knowledge of either library.

The Repository
This is a collection of Jupyter notebooks (.ipynb files) designed to be used in VSCode or Jupyter Notebook (online). The notebooks are sequential — each one builds on the last, gradually increasing in complexity through worked examples and challenges.

The Problem
The repository currently has significant issues I need you to fix systematically across every notebook:
1. Formatting Problems
Markdown cells are poorly structured — walls of text, no visual hierarchy
Some key terms and concepts are not highlighted
Paragraphs are too long and dense for beginners and need breaking up
Inconsistent heading levels and section structure
2. Code Logic Errors
Bugs and incorrect outputs throughout code cells
Misleading or incorrect  #comments
Poor variable naming that confuses beginners
Likely crashes due to incompatibility with Pandas 3.0

3. Pandas 3.0 Compatibility
Code uses deprecated or removed APIs
Must be updated to be fully compatible with Pandas 3.0 (e.g., use of copy_on_write, removal of append(), updated groupby behavior, FutureWarning resolutions, etc.)

What I Want You To Do
Formatting Standards (Markdown cells)
Short paragraphs only — 2 to 4 lines maximum per paragraph
Bold key terms and phrases on first use and wherever emphasis matters
Use inline code for all function names, method names, parameters, and data types
Clear heading hierarchy: ## for sections, ### for subsections
Use bullet points or numbered lists to break down multi-step concepts
Add a brief "Learning Objectives" summary at the top of each notebook
Add a brief "Key Takeaways" summary at the bottom of each notebook
Code Cell Standards
Every code cell must have a plain-English comment above it explaining what it does
Use # --- dividers between logical sections within a cell
Variable names must be descriptive and beginner-friendly
Outputs should be predictable, meaningful, and clearly tied to the explanation above
Never leave a code cell without at least one # comment
Standard Notebook Header (Teaching Notebooks)
Every teaching notebook must open with these four markdown cells in order:
Title — # heading, name of the notebook topic
Introduction — 2 to 4 short paragraphs giving context: what problem this topic solves and why it matters
Objectives — a numbered list of exactly what the student will be able to do by the end
Material — the main body of the notebook begins here

Standard Notebook Footer (Teaching Notebooks)
Every teaching notebook must close with a "Check Your Understanding" section:
3 to 5 short questions or mini-tasks that can be answered mentally or in a scratch cell
No full coding challenges — these are quick comprehension checks only
Clearly labeled: ## ✅ Check Your Understanding
End with a pointer to the corresponding practice/challenge notebook

Content & Curriculum Standards
Fix all broken or incorrect code examples
Where examples are weak or too abstract, replace or supplement them with clear, real-world analogies (e.g., spreadsheets for DataFrames, grids for arrays)
Build examples incrementally — introduce one concept at a time
Add "Pandas + NumPy together" sections that show how both libraries complement each other intelligently
Where relevant, include Matplotlib visualisations to make outputs tangible — a plot is often more instructive than a printed DataFrame
Matplotlib usage should be introduced naturally alongside data concepts, not as a standalone topic. It will be introduced in a later repository so for now it is just for display purposes. 
Expand depth gradually — don't overwhelm beginners, but don't leave them underprepared either.
Pandas 3.0 Specific Updates
Replace all deprecated methods (e.g., .append() → pd.concat())
Ensure Copy-on-Write behavior is respected — no silent chained assignment
Update any inplace=True usage where it conflicts with CoW semantics
Replace any use of removed or changed APIs per the Pandas 3.0 changelog
Add a # Pandas 3.0 note: comment wherever a change from older Pandas is non-obvious
Practice / Challenge Notebook Standards
These are separate notebooks from the teaching material. Do not add new challenges — reformat existing ones to be clean and easy to follow:
Open with a Title and a one-paragraph introduction reminding students what topic this notebook covers
Each challenge must have a clear ### Challenge N: heading and a plain-English description of what is being asked
Include a starter code cell where appropriate (e.g., data already loaded, relevant imports provided)
Add a clearly separated # YOUR CODE HERE placeholder in every challenge cell
Challenges must flow from easier to harder — reorder if the current sequence is not logical
Do not include solutions in the notebook. Add all solutions to a separate solutions notebook. 

My Expectations
Work through one notebook at a time, completing it fully before moving to the next
After each notebook, give me a detailed summary of what was changed and why
Flag anything that is ambiguous or where a curriculum decision needs my input
Do not remove challenges — fix and improve them
Preserve the original learning sequence of the course unless something is clearly out of order, and if so, consult me.

The Goal
When finished, every student opening these notebooks in VSCode or Jupyter should experience a polished, professional, beginner-friendly course that teaches Pandas and NumPy clearly, correctly, and confidently — from zero to genuinely useful.

