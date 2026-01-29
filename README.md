# Next.js Portfolio Accessibility Best Practices

**Maintained by:** Azam Shaikh (GitHub: [azamcodes](https://github.com/azamcodes))

Accessibility-focused AI agent skill for Next.js portfolio websites. Works with Antigravity, Cursor, Gemini CLI, Claude, OpenCode, Codex, or any agent supporting Agent Skills.

---

## What this skill does

- Ensures semantic HTML is used across all pages  
- Maintains logical heading order for screen readers  
- Applies ARIA attributes where necessary  
- Makes all interactive elements keyboard navigable  
- Checks color contrast to meet accessibility standards (WCAG 2.1 AA recommended)  

---

## What this skill does NOT do

- Does not generate content or copy  
- Does not handle performance optimization  
- Does not implement SEO-specific rules  

---

## Installation

```bash
npx skills add azamcodes-nextjs-portfolio-accessibility
```

Description
This skill gives precise, Next.js-portfolio-specific accessibility guidance.
It helps ensure your personal/portfolio site is inclusive, screen-reader friendly, keyboard navigable, and WCAG 2.1 AA compliant.

---

Scope

- Semantic HTML (`<header>`, `<main>`, `<nav>`, `<footer>`, `<section>`, `<article>`, etc.)
Proper heading hierarchy with no levels skipped
Responsible use of ARIA roles, labels, and properties
Keyboard operability (Tab, Enter, Space, arrow keys, visible focus styles)
Sufficient color contrast ratios

Compatible with: Antigravity, Cursor, Claude, Gemini CLI, OpenCode, Codex, etc.

---

Rules / Recommendations

Always prefer semantic HTML over generic <div> / <span>
Headings must be used in strict descending order (no h3 before h2, etc.)
Use ARIA only when semantic HTML alone is not enough
All buttons, links, menus, modals, and form controls must be keyboard reachable & operable
Minimum contrast: 4.5:1 for normal text, 3:1 for large text (WCAG AA)

---

Non-Goals

Visual styling, themes, or design systems
Writing bio, project descriptions, or marketing text
Lighthouse performance, SEO, or Core Web Vitals improvements

---

Example Prompt & Expected Output
You can say:
Using the Next.js Portfolio Accessibility Best Practices skill, audit my site for accessibility issues and suggest fixes.
What you’ll typically get back:

Confirmation/correction of heading structure
List of interactive elements missing keyboard support
ARIA usage review (helpful vs unnecessary)
Color contrast failures with specific recommendations
File-by-file code suggestions or quick fixes

---

Contribution
Love to have your help!

⭐ Star the repo if you find it useful
🐛 Report bugs or missing checks
💡 Suggest new rules or improvements
🔧 Submit pull requests

→ Issues
→ Pull requests
Repository: https://github.com/azamcodes/nextjs-portfolio-accessibility
