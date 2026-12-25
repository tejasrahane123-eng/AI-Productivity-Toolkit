# AI Productivity Toolkit (Module 02 - Codomax Digital)

A collection of reusable prompt engineering workflows, structured output templates, and evaluation reports built for everyday productivity.

## 1. Zero-Shot & Few-Shot Prompting Template
**Use Case:** Customer/User Feedback Classification
* **Zero-Shot:** "Classify the following review as Positive, Neutral, or Negative: 'The app is fast, but it crashes on export.'"
* **Few-Shot:**
  - Review: "Love the UI!" -> Positive
  - Review: "It's okay, does the job." -> Neutral
  - Review: "Won't open on my phone." -> Negative
  - Review: "The app is fast, but it crashes on export." -> ?

## 2. Structured Output (JSON) Template
**Role:** You are a data extraction assistant.
**Task:** Extract key details from the email below and return ONLY valid JSON.
**Constraints:** No markdown explanations, strictly follow the schema: `{"sender": "", "urgency": "High/Medium/Low", "action_items": []}`

## 3. AI-Assisted Productivity Workflows
* **Summarization:** "Summarize this text in 3 bullet points focusing only on actionable decisions. Keep it under 60 words."
* **Professional Email:** "Write a polite follow-up email to [Recipient] about [Topic]. Tone: Professional & concise. Max 100 words."
* **Resume Tailoring:** "Compare my resume bullets with this Job Description. Suggest 3 keyword-rich improvements without fabricating experience."
* **Coding/Debugging:** "Find the bug in this Python snippet, explain why it occurs in 2 lines, and provide the fixed code."

## 4. Prompt Evaluation Report
| Prompt Technique | Accuracy | Format Consistency | Notes |
| :--- | :--- | :--- | :--- |
| Basic Zero-Shot | Medium | Low | Often adds extra conversational text. |
| Role + Constraints + JSON | High | High | Clean, ready for code/API parsing. |
