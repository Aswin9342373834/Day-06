# 📄 Day 6 — ATS Resume Optimization with Claude AI

> **ABTalks 60-Day Claude AI Mastery Challenge**
> **Topic:** Resume Optimization & ATS Scoring using Prompt Engineering

---

## 🎯 Objective

Use Claude AI as an ATS (Applicant Tracking System) expert to analyze, score, and rewrite a resume for maximum recruiter readability and keyword alignment — all without fabricating a single detail.

---

## 🧠 Prompt Used

```
You are an ATS optimization expert and resume writer.
Rewrite my resume for maximum ATS parsing and recruiter readability,
keeping every claim truthful to the source.

Output EXACTLY two parts:
PART 1 — ATS SCORE (Previous Score, Optimized Score, 5–8 change bullets)
PART 2 — FINAL RESUME (PDF-ready, single column, A4, ATS-friendly)

Rules:
- Use ONLY information from the resume
- Never invent achievements, projects, skills, or metrics
- Use strong action verbs
- Must fit on ONE A4 page
```

**Prompt Type:** Role-based + Constrained Output + Format Specification

---

## 📊 ATS Score Results

| Metric | Score |
|---|---|
| Previous Score | 52 / 100 |
| Optimized Score | 88 / 100 |
| Improvement | +36 points |

### What Changed & Why It Mattered

| # | Change Made | ATS Impact |
|---|---|---|
| 1 | Added keyword-rich **Professional Summary** | Top-of-page signals role alignment immediately |
| 2 | Replaced vague headings with **ATS-standard labels** | Parser correctly maps sections to structured fields |
| 3 | **Categorized Skills** (Frontend, Backend, Databases) | Skills extracted accurately vs. flat comma-dump |
| 4 | **Strong action verbs** on every bullet | Parsed as achievement indicators |
| 5 | Removed icons, tables, multi-columns | Single-column = 100% content extraction |
| 6 | Added **"Currently Learning"** row | Shows growth in Node.js, JWT, DSA gap areas |
| 7 | Contact info as **plain text under name** | Guaranteed parser extraction (not in header/footer) |
| 8 | **Technical specifics** in project bullets | Keyword-dense phrases match JD language |

---

## 🗂️ Files in This Folder

| File | Description |
|---|---|
| `day6.md` | This README — learning documentation |
| `Aswin_ATS_Resume.pdf` | Final ATS-optimized one-page resume |

---

## 💡 Key Learnings

1. **ATS parsers fail on multi-column layouts** — single column is non-negotiable for resume submissions.
2. **Section heading names matter** — "Work History" may not parse; "Experience" always does.
3. **Role-based prompting works powerfully** — assigning Claude the role of "ATS expert" produced structured, expert-level output compared to a plain rewrite request.
4. **Constrained output formatting** (`PART 1 / PART 2`) gives predictable, copy-paste-ready results.
5. **Truth constraints in prompts** prevent AI hallucination of fake achievements — critical for professional documents.
6. **Skill gap transparency** ("Currently Learning") is better than silence — honest resumes build recruiter trust.

---

## 🔗 Prompt Engineering Concepts Practiced

- ✅ Role-based prompting (`You are an ATS expert...`)
- ✅ Output structure specification (`Output EXACTLY two parts`)
- ✅ Negative constraints (`Never invent achievements`)
- ✅ Format rules (`Single column, no tables, A4`)
- ✅ Conditional logic (`If no resume is uploaded, ask for details`)

---

## 🚀 Next Steps

- [ ] Apply this optimized resume to internship portals
- [ ] A/B test with a job description aligned version (Day 7 idea)
- [ ] Build a web-based ATS Resume Scorer using Claude API

---

*Part of the [ABTalks 60-Day Claude AI Mastery Challenge](https://github.com/abtalks) · Day 6 of 60*
