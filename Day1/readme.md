# Difficult Conversations in Teaching - LaTeX Project

## Project Structure

This project consists of 14 files organized as follows:

```
main.tex                    # Main aggregator file
preamble.tex               # Package loading and document setup
commands.tex               # Custom commands
environments.tex           # Custom environments
ai_tutoring_guide.tex     # Guide for using AI as a teaching tutor
cases/
  ├── case1.tex           # Marina - The Overcommitted Disappearing Act
  ├── case2.tex           # Rafael - The Perfectionist Shutdown
  ├── case3.tex           # Daniela - The Social Butterfly Who Never Lands
  ├── case4.tex           # Carlos - The Silent Negotiator
  ├── case5.tex           # Lucas - The Talented Procrastinator
  ├── case6.tex           # Patricia - The Chronic Complainer
  ├── case7.tex           # Thiago - The Group Project Ghost
  ├── case8.tex           # Renata - The Excuse Encyclopedia
  ├── case9.tex           # Fernanda - The Comparison Trap
  └── case10.tex          # André - The "I Already Know This" Skipper
```

## Compilation Instructions for Overleaf

### Option 1: Upload All Files

1. Create a new project in Overleaf
2. Create a folder called `cases`
3. Upload all files to their respective locations:
   - Root files: `main.tex`, `preamble.tex`, `commands.tex`, `environments.tex`, `ai_tutoring_guide.tex`
   - Case files: Upload all `case1.tex` through `case10.tex` into the `cases/` folder

### Option 2: Create Files Manually

1. Create a new blank project in Overleaf
2. Set the compiler to **XeLaTeX** (Menu → Compiler → XeLaTeX)
3. Create each file by clicking "New File" and copying the content
4. For case files, create the `cases` folder first, then create files inside it

## Compilation Settings

**Important:** This project requires **XeLaTeX** as the compiler engine.

To set this in Overleaf:
1. Click the "Menu" button (top left)
2. Scroll to "Settings"
3. Under "Compiler", select "XeLaTeX"
4. Click "Recompile"

## Font Requirements

This project uses `fontspec` which requires XeLaTeX. The default system fonts will be used. If you encounter font errors, you can modify the preamble to specify particular fonts available in Overleaf.

## Features

- **10 detailed student scenarios** covering common difficult conversation situations
- **Professional typography** with custom colors and formatting
- **Custom environments** for teacher questions and key observations
- **Comprehensive AI tutoring guide** teaching new teachers how to use AI for professional development
- **Table of contents** for easy navigation
- **Structured questions** to guide analysis without providing answers

## Customization

### Colors
You can modify colors in `preamble.tex`:
- `primarycolor` - Used for headings and links
- `warningcolor` - Used for important callouts
- `emphasiscolor` - Used for emphasis text
- `lightgray` - Used for background boxes

### Spacing
Adjust line spacing in `preamble.tex` by modifying:
```latex
\setstretch{1.15}  % Change this value
```

## Troubleshooting

### "File not found" errors
- Ensure all files are in the correct locations
- Check that the `cases/` folder exists
- Verify that `\input` commands in `main.tex` match your file names

### Font errors
- Confirm XeLaTeX is selected as compiler
- If specific fonts are unavailable, remove or modify `\usepackage{fontspec}`

### Compilation is slow
- This is normal for the first compilation with XeLaTeX
- Subsequent compilations will be faster

## Usage Notes

This material is designed for teacher training programs. The scenarios are intentionally detailed to provide rich context for analysis. Teachers should:

1. Read each scenario carefully
2. Identify patterns (not just single incidents)
3. Develop conversation plans independently
4. Use the AI tutoring guide to refine their approach
5. Practice with peers before real conversations

## Output

The compiled PDF will be approximately 25-30 pages and includes:
- Title page
- Table of contents
- Introduction with usage guidelines
- 10 complete case studies
- Comprehensive AI tutoring guide

## License and Usage

This material is designed for educational use in teacher training contexts.

## Support

For questions about LaTeX compilation, refer to Overleaf's documentation at https://www.overleaf.com/learn

---

**Created:** 2025
**For:** Teacher Training - Difficult Conversations Module
**Compiler:** XeLaTeX