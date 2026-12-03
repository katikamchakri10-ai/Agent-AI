Multi-Agent AI Recruitment System

Intelligent Resume Parsing and Job Matching

📌 Project Overview

The Multi-Agent AI Recruitment System is an AI-powered recruitment automation solution built using n8n, AI Agents, and OpenAI.

The system automates the initial resume screening process by extracting candidate information, evaluating technical skills and completed projects against an Agent AI Developer job description, calculating a matching score, and sending automated email notifications.

It uses two specialized AI agents to make the recruitment screening process faster and more organized.

🏗️ System Architecture

The following diagram illustrates the complete workflow of the recruitment system.

flowchart TD
    A["Candidate Submits Form"] --> B["Upload Resume PDF"]
    B --> C["Extract from File"]
    C --> D["Resume Parser Agent"]
    D --> E["Structured Candidate Data JSON"]
    E --> F["Job Matching Agent"]
    G["Agent AI Developer Job Description"] --> F
    F --> H["Evaluate Skills, Projects and Education"]
    H --> I["Calculate Matching Score / 100"]
    I --> J{"Screening Result"}
    J -->|Above 80| K["Qualified"]
    J -->|60 to 80| L["Under Evaluation"]
    J -->|Below 60| M["Not Qualified"]
    K --> N["Shortlisting Email"]
    L --> O["Evaluation Update Email"]
    M --> P["Application Status Email"]

🔄 Workflow Explanation

1. Form Trigger: Candidates submit their name, email, phone number, and resume in PDF format.
2. Extract from File: Extracts text content from the uploaded PDF resume.
3. Resume Parser Agent: Extracts and organizes candidate information into structured JSON.
4. Job Matching Agent: Compares the candidate's skills, projects, and education with the Agent AI Developer job description.
5. Score Calculation: Calculates the final matching score based on skills and project evaluation.
6. Screening Result: Determines whether the candidate is qualified, under evaluation, or not qualified.
7. Email Automation: Sends an appropriate email notification to the candidate.

🤖 AI Agents

1. Resume Parser Agent

The Resume Parser Agent extracts relevant information from the candidate's resume.

Information extracted:

- Candidate details
- Programming languages
- Technical skills
- Frameworks and tools
- Projects and descriptions
- Education
- Certifications
- Work experience and internships

The extracted information is converted into structured JSON and passed to the Job Matching Agent.

2. Job Matching Agent

The Job Matching Agent evaluates the parsed resume against the Agent AI Developer job description.

Evaluation criteria:

- Required skills
- Matched skills
- Partially matched skills
- Missing skills
- Education requirements
- Completed project relevance
- Technical skills demonstrated through projects

📊 Candidate Evaluation

The candidate's final matching score is calculated out of 100.

Evaluation Category| Maximum Score
Skills Matching| 70
Project Evaluation| 30
Total| 100

Screening Results

Matching Score| Status| Action
Above 80| Qualified| Shortlisting email
60–80| Under Evaluation| Review status email
Below 60| Not Qualified| Application status email

📧 Automated Email Notifications

The system automatically sends professional email notifications based on the candidate's evaluation result.

- Qualified: Informs the candidate that they have been shortlisted for the next recruitment stage.
- Under Evaluation: Informs the candidate that their application is under further review.
- Not Qualified: Politely informs the candidate that their profile has not been shortlisted.

🛠️ Technologies Used

- n8n – Workflow Automation
- AI Agents – Resume Parsing and Job Matching
- OpenAI – Language Model
- Structured Output Parser – Structured JSON responses
- PDF Extraction – Resume text extraction
- Email Automation – Candidate notifications

🌟 Key Features

- Automated PDF resume processing
- Multi-agent AI architecture
- Intelligent skill matching
- Project-based candidate evaluation
- Education requirement verification
- Score-based resume screening
- Automated candidate email notifications

🚀 Future Enhancements

- Support multiple job descriptions and job roles.
- Integrate Google Sheets or a database for candidate records.
- Generate detailed candidate evaluation reports.
- Build a recruiter dashboard.
- Add interview scheduling automation.
- Support additional resume formats.

👨‍💻 Author

Chakradhar Reddy

B.Tech – Computer Science and Engineering (2026)

GitHub: [Add your GitHub profile link here]
