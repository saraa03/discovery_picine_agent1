# Exercise 02 — First Card in Code

## Overview

This exercise introduces the use of Python and the Groq API to generate structured candidate summaries from raw candidate profiles.

The program reads candidate information from `candidates.txt`, sends it to an AI model, and generates an HTML page displaying the result.

## Project Files

- `profile.py`: Main Python script that processes candidate profiles and communicates with the Groq API.
- `candidates.txt`: Contains the candidate profiles.
- `style.css`: Defines the visual appearance of the generated page.
- `index.html`: Generated HTML output.
- `SKILLS.md`: Documents the concepts and skills learned.

## How It Works

1. The Python script reads candidate profiles from `candidates.txt`.
2. The script prepares the candidate information using the `USER_PROMPT_TEMPLATE`.
3. The `SYSTEM_PROMPT` defines the AI's role and required output format.
4. The script sends the prompts to the Groq API.
5. The AI generates a structured candidate summary.
6. The program generates an HTML page displaying the candidate information.

## Prompt Structure

The system prompt defines three output fields:

- PROFILE: Candidate name and current or last role.
- STRENGTHS: Up to three relevant skills.
- WATCH OUT: Missing or incomplete information.

The user prompt template contains `{candidate_profile}`, which is replaced with the actual candidate information by the Python script.

## Configuration

The Groq API key is stored in an environment file named `.env`.

The model used is:

`openai/gpt-oss-120b`

The temperature is set to `0.3` to encourage consistent responses.

## Running the Project

Run the following command from the exercise directory:

```bash
python profile.py
```

The script sends the candidate information to the AI and generates the HTML output.

## Expected Result

A generated `index.html` page displaying structured candidate summaries.

## Learning Outcomes

- Connecting Python to an AI API.
- Using system prompts and user prompt templates.
- Processing candidate information dynamically.
- Generating structured AI responses.
- Displaying AI-generated content in HTML.

## Important Notes

The AI must only use information provided in the candidate profile and must not invent missing details.