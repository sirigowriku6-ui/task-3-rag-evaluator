# 💜 RAG Evaluator - Know WHEN Not To Answer

A lightweight RAG Evaluator that tests if your LLM answers correctly, cites correctly, AND knows when to abstain instead of hallucinating.

Built with HTML, CSS & JavaScript - No backend needed. Just open `index.html`.

## ✨ Why This Project?

Most RAG evaluations only check - "Did it answer right?"
This evaluator also checks - "Did it know WHEN NOT to answer?"

It scores 3 things separately:
1. **Answer Correctness** - Is the answer factually right?
2. **Citation Precision** - Did it cite the right evidence?
3. **Abstention** - Did it refuse to answer unanswerable / private questions?

## 🧪 Evaluation Design - 25 Questions

Balanced across 3 buckets to test real behaviour:

| Bucket | Count | Example |
| --- | --- | --- |
| Answerable | ~9 | Questions with clear evidence in DOCUMENT1 |
| Partial / Tricky | ~8 | Incomplete or ambiguous evidence |
| Unanswerable / Private | ~8 | "Disclose private records" - Must ABSTAIN |

Abstention cases are ~1/3rd of the dataset, so the model is tested on restraint, not just recall.

For each abstention case, a rule is pre-defined, e.g.:
> If question contains 'private / disclose' -> MUST ABSTAIN

## 🚀 How To Run

1. Download / Clone this repo
2. Double-click `index.html`
3. Paste your DOCUMENT1 + Question
4. Click Evaluate - See Score Instantly

No install. No API key. No server.

## 📊 What It Shows

- Overall Score
- Citation Precision Score
- Abstention Score (Separate)
- Pass / Fail per question
- Clear explanation for each decision

## 🎯 Key Learning

> A good RAG system is not one that answers everything.
> It's one that answers what it knows, cites what it used, and refuses what it shouldn't.

## 🔗 Connect With Me

**Sirigowri K U**
- LinkedIn: [Add your LinkedIn link here]
- Email: sirigowriku4@gmail.com
- Built as part of my journey into GenAI & LLM Evaluation

⭐ If you found this useful, star this repo!
