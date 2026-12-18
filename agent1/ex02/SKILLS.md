# Exercise 02 — First Card in Code

## 1. Objective

The goal of this exercise was to use Python and the Groq API to analyze a candidate profile and generate a structured, ATS-friendly candidate summary.

## 2. System Prompt

The system prompt defines the AI's role, output structure, and rules.

```python
SYSTEM_PROMPT = """
You are an experienced HR recruiter at a technology company.

Your task is to analyze candidate profiles and produce
consistent, accurate, ATS-friendly summaries.

Always use exactly these three fields:

PROFILE: One sentence describing the candidate's name
and current or last role.

STRENGTHS:
- List up to 3 relevant skills.

WATCH OUT: One sentence identifying missing or incomplete
information. If no important information is missing,
write: No major missing information.

Rules:
- Use only information provided in the candidate profile.
- Never invent names, roles, skills, experience, or education.
- Treat "unknown" as missing information.
- If information is missing, clearly say it was not provided.
- Keep the exact field names.
- Do not add greetings or extra commentary.
"""
```

## 3. User Prompt Template

The user prompt provides the candidate data to the AI.

```python
USER_PROMPT_TEMPLATE = """
Analyze the following candidate profile:

{candidate_profile}

Return the candidate summary using the exact format
defined in the system instructions.

Include:
- The candidate's name and current or last role.
- Up to 3 relevant skills.
- A one-sentence note about missing information.

Do not invent missing information.
"""
```

## 4. Key Concepts Learned

- **System Prompt:** Defines the AI's role and behavior.
- **User Prompt:** Provides the candidate information.
- **Prompt Template:** Uses `{candidate_profile}` as a placeholder for dynamic data.
- **Groq API:** Connects the Python script to the AI model.
- **Temperature:** A low temperature (0.3) encourages more consistent responses.
- **ATS-friendly formatting:** Structured fields make candidate summaries easier to read and process.

## 5. Observations

- The AI successfully generated a structured candidate summary.
- The output followed the three required fields: PROFILE, STRENGTHS, and WATCH OUT.
- The AI selected up to three relevant skills.
- The output used information available in the candidate profile.
- The script generated an HTML page displaying the candidate summary.

## 6. Challenge and Solution

The initial API request returned HTTP 404 because the configured model was unavailable.

The issue was resolved by changing the model name to:

```python
GROQ_MODEL = "openai/gpt-oss-120b"
```

After updating the model, the script successfully connected to the Groq API.

## 7. Conclusion

This exercise demonstrated how Python can combine system prompts, user prompt templates, and an AI API to transform raw candidate information into structured candidate summaries.