# Exercise 03 — Three Profiles, One Format

## 1. Objective

The goal of this exercise was to compare two different output formats using the same candidate information and AI model.

The program processes three candidate profiles using two system prompts:
- Labeled Format
- Plain Prose Format

A total of six AI API calls are made (3 candidates × 2 formats).

## 2. Labeled Format

The Labeled Format uses three fixed fields:

- PROFILE: Candidate name and current or last role.
- STRENGTHS: Up to three relevant skills.
- WATCH OUT: Missing information or an important detail from the candidate profile.

This format creates consistent and structured candidate summaries.

## 3. Plain Prose Format

The Plain Prose Format presents candidate information using natural sentences.

It includes:
- Candidate name and current or last role.
- Relevant experience and skills.
- Education and other relevant information when available.
- Important missing information or recruiter considerations.

It does not use labels or bullet points.

## 4. Handling Incomplete Profiles

The third candidate profile contained unknown values and incomplete information.

The prompts instructed the AI to:
- Treat "unknown" as missing information.
- Never invent candidate names or job titles.
- Never invent skills, experience, or education.
- Clearly state when reliable candidate information is unavailable.

The AI successfully identified that no reliable candidate information was available.

## 5. Results and Observations

### Labeled Format

- Sophie Bernard: The AI identified her role and three relevant skills.
- Dr. Amina Osei: The AI identified her role, relevant skills, and relocation information.
- Candidate 3: The AI correctly identified the missing information.

### Plain Prose Format

- Sophie Bernard: The AI generated a natural-language summary containing her experience, skills, education, and availability.
- Dr. Amina Osei: The AI generated a natural-language summary containing her management experience, skills, education, and relocation plans.
- Candidate 3: The AI correctly stated that no reliable candidate information was available.

## 6. Comparison

| Labeled Format | Plain Prose Format |
|---|---|
| Uses fixed field names | Uses natural sentences |
| Consistent structure | More descriptive |
| Easier to compare candidates | Easier for people to read as a narrative |
| Suitable for structured processing | Suitable for human-readable summaries |

## 7. Key Concepts Learned

- Comparing different system prompts.
- Controlling AI output formats.
- Processing multiple candidate profiles.
- Handling missing and incomplete information.
- Preventing invented candidate information.
- Understanding the difference between structured and natural-language output.

## 8. Conclusion

This exercise demonstrated that the same candidate information can produce different results depending on the system prompt.

Labeled Format provides consistent and structured summaries, while Plain Prose Format provides more natural and descriptive summaries.

Both formats can be useful depending on the purpose of the candidate review.