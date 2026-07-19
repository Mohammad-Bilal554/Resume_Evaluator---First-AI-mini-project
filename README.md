# Resume Evaluator

This project evaluates resumes against a job description using AI-powered parsing and matching.

## What it does
- Reads resume files in PDF or DOCX format
- Extracts structured information from the resume
- Compares the resume against a job description
- Prints a ranked list of candidates based on match score

## Setup
1. Install the required Python packages:
   ```bash
   pip install python-dotenv groq pydantic pypdf python-docx
   ```
2. Create a `.env` file and add your Groq API key:
   ```env
   GROQ_API_KEY=your_api_key_here
   ```
3. Place your resume files in the `main/resumes` folder.
4. Run the script:
   ```bash
   python main/resume_parser.py
   ```

## Note
This project is a work in progress, and I will make it more enhanced soon.
