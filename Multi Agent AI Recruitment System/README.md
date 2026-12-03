# 🤖 Multi-Agent AI Recruitment System

An AI-powered recruitment automation system built using **n8n, OpenAI GPT-4.1, and AI Agents**. The system automatically extracts information from candidate resumes, evaluates candidates against job requirements, calculates matching scores, and sends automated recruitment emails.

## 🚀 Project Overview

This project automates the initial resume screening and candidate evaluation process using two AI agents.

Candidates submit their details and resumes through an online form. The system extracts resume information, analyzes candidate qualifications, matches their skills and projects with the job description, and categorizes candidates based on their evaluation scores.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Candidate Recruitment Form"] --> B["PDF Resume Upload"]
    B --> C["Extract from File"]
    C --> D["Resume Parser Agent"]
    D --> E["Structured Output Parser"]
    E --> F["Job Matching AI Agent"]
    F --> G["Structured Output Parser"]
    G --> H["Candidate Matching Score"]
    H --> I{"Switch: Score Evaluation"}

    I -->|Above 80| J["Qualified"]
    I -->|Above 60| K["Waiting"]
    I -->|Below 60| L["Disqualified"]

    J --> M["Shortlisted Email"]
    K --> N["Under Review Email"]
    L --> O["Rejection Email"]

    P["OpenAI GPT-4.1"] -.-> D
    P -.-> F
```

## ⚙️ Workflow Explanation

### 1. Candidate Registration
- Collect candidate name, email, phone number, and resume.
- Resume is uploaded in PDF format through the n8n form trigger.

### 2. Resume Extraction
- Extract text from the uploaded PDF.
- Pass extracted text to the Resume Parser Agent.

### 3. Resume Parser Agent
Extracts:
- Technical skills
- Programming languages
- Frameworks and tools
- Completed projects
- Work experience and internships
- Certifications
- Educational qualifications

The agent returns structured JSON using the Structured Output Parser.

### 4. Job Matching Agent
Compares extracted candidate information against the configured job description.

Evaluates:
- Required skills
- Matched skills
- Partially matched skills
- Missing skills
- Educational qualifications
- Relevant projects

### 5. Candidate Evaluation

The system calculates a matching score out of 100.

| Evaluation | Maximum Score |
|---|---:|
| Skills matching | 70 |
| Project evaluation | 30 |
| **Total** | **100** |

### 6. Candidate Classification

The Switch node routes candidates based on their matching score.

| Matching Score | Status |
|---|---|
| Above 80 | Qualified |
| Above 60 | Waiting |
| Below 60 | Disqualified |

### 7. Automated Email Notifications

- **Qualified:** Sends a shortlist confirmation email.
- **Waiting:** Sends an application under-review email.
- **Disqualified:** Sends an application rejection email.

## 🛠️ Technologies Used

- n8n – Workflow Automation
- Python – Programming Language (AI application ecosystem)
- OpenAI GPT-4.1 – Large Language Model
- AI Agents – Resume Parsing and Job Matching
- Structured Output Parser – JSON Data Extraction
- Gmail API – Automated Email Notifications
- PDF Extraction – Resume Text Processing
- Mermaid – Architecture Visualization

## 📋 Job Description Used

**Job Role:** Python Developer

**Required Skills:**
- Python
- SQL
- Django
- REST API
- Problem Solving
- Basic Data Structures and Algorithms

**Educational Qualification:**
- B.Tech / B.E in Computer Science or a related field.

## ✨ Key Features

- Automated resume screening.
- AI-powered resume information extraction.
- Intelligent job and skill matching.
- Project-based candidate evaluation.
- Structured JSON output.
- Automated candidate classification.
- Personalized recruitment email notifications.
- Reduced manual resume screening effort.

## 🔧 Setup Instructions

1. Import the workflow JSON into your n8n instance.
2. Configure your OpenAI API credentials.
3. Configure Gmail OAuth2 credentials.
4. Verify the candidate registration form fields.
5. Configure the job description and evaluation criteria.
6. Test the workflow using sample PDF resumes.
7. Activate the workflow after successful testing.

## 🔮 Future Enhancements

- Support multiple job descriptions.
- Add candidate ranking and leaderboards.
- Integrate Google Sheets or a recruitment database.
- Add advanced resume matching using embeddings and RAG.
- Build a recruitment dashboard.
- Introduce human review before final recruitment decisions.

## 👨‍💻 Project Purpose

The main objective of this project is to demonstrate how Agentic AI and workflow automation can simplify recruitment processes by automating resume parsing, candidate evaluation, job matching, and communication.

**Project Category:** Agentic AI | Generative AI | HR Automation | n8n Workflow Automation

---

**Note:** This system performs initial AI-based screening and should support, not replace, human recruitment decisions.
