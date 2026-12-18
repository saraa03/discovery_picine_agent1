# Exercise 03 — Three Profiles, One Format

## Overview

This exercise compares two AI output formats using three candidate profiles:

- Labeled Format
- Plain Prose Format

The program processes each candidate with both formats, making a total of six AI API calls.

## Requirements

- Python 3
- A Groq API key
- Required Python packages installed

## Configuration

The program uses a `.env` file to store the Groq API key.

Add the following line to your `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

Do not share your API key or upload it publicly.

## Files

- `profile.py`: Main Python script that processes the candidate profiles and generates the HTML output.
- `candidates.txt`: Contains the three candidate profiles.
- `style.css`: Contains the styling for the generated HTML page.
- `index.html`: Generated page displaying the AI summaries.
- `SKILLS.md`: Documents the concepts and observations from this exercise.

## How to Run

1. Open a terminal in the `ex03` directory.
2. Make sure your virtual environment is activated, if you are using one.
3. Install the required packages if they are not already installed.
4. Make sure the `.env` file contains a valid Groq API key.
5. Run:

```bash
python profile.py
```

6. Open `index.html` in your browser to view the generated results.

## Results

The generated HTML page displays two summaries for each candidate:

- **Labeled Format:** Uses PROFILE, STRENGTHS, and WATCH OUT fields.
- **Plain Prose Format:** Presents the candidate information in natural sentences.

The third candidate has incomplete information. The AI identifies that reliable candidate information is unavailable instead of inventing details.

## Conclusion

This exercise demonstrates how different system prompts can produce different output formats from the same candidate information. It also demonstrates processing multiple profiles and handling incomplete information.