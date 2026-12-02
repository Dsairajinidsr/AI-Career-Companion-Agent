# AI Career Companion Agent

## Research Documentation – Milestone 1.1

# AI Career Companion Agent for Internship Matching and Interview Preparation

## 1. Introduction to the Project

### 1.1 Project Overview

AI Career Companion Agent is an AI-powered platform designed to help students identify suitable internship opportunities, understand their skill gaps, improve their resumes, and prepare for interviews.

Many students face difficulties finding internships that match their qualifications and technical skills. They also struggle to identify the skills required by companies, prepare job-specific resumes, write cover letters, and practice interview questions.

This project aims to simplify the internship preparation process using Artificial Intelligence (AI), Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and a multi-agent architecture.

### 1.2 Problem Statement

Students often use multiple platforms and tools for internship searching, resume preparation, and interview preparation. These activities require considerable time and effort.

Existing challenges include:

- Difficulty finding internships relevant to their skills.
- Lack of awareness about the skills required for specific job roles.
- Difficulty identifying missing technical skills.
- Creating resumes customized for different job opportunities.
- Preparing suitable cover letters.
- Lack of personalized interview preparation and feedback.

### 1.3 Project Objectives

The main objectives are:

1. Create a centralized platform for internship preparation.
2. Allow students to create profiles and upload resumes.
3. Automatically extract skills, education, projects, and experience from resumes.
4. Match student profiles with relevant internship opportunities.
5. Identify skill gaps and suggest improvements.
6. Generate customized resumes and cover letters.
7. Provide AI-powered interview preparation.
8. Offer personalized career guidance through an AI assistant.

### 1.4 Proposed Solution

The proposed system uses multiple specialized AI agents to perform different career-related tasks.

Students can upload their resumes, and the system analyzes the information to create structured candidate profiles. Based on these profiles, AI agents can help students discover suitable internships, identify missing skills, improve their resumes, generate cover letters, and practice interviews.

The platform aims to provide a unified and personalized career assistance experience.

## 2. Internship Application Workflow

### 2.1 Introduction

An internship application workflow is a sequence of steps followed by students to identify, prepare for, apply to, and track internship opportunities.

Students generally search for internships through company websites, job portals, college placement cells, and professional networking platforms.

The AI Career Companion Agent aims to simplify this process by providing personalized internship recommendations and AI-powered application assistance.

### 2.2 Traditional Internship Application Workflow

The traditional internship application process involves the following steps:

1. **Internship Search:** Students search for internship opportunities through job portals and company websites.
2. **Eligibility Checking:** Students verify educational qualifications, required skills, experience, and other eligibility criteria.
3. **Resume Preparation:** Students prepare or update their resumes according to the internship requirements.
4. **Application Preparation:** Students write cover letters and prepare the required application details.
5. **Application Submission:** Students submit their applications through the respective platforms.
6. **Interview Preparation:** Students prepare for technical and HR interviews.
7. **Application Tracking:** Students monitor application status, interview schedules, and selection results.

### 2.3 Challenges in the Traditional Workflow

- Searching across multiple platforms takes time.
- Students may apply for internships that do not match their skills.
- Identifying missing skills can be difficult.
- Preparing different resumes for different job roles requires effort.
- Writing customized cover letters is time-consuming.
- Students may not receive personalized interview preparation.
- Tracking multiple applications can become difficult.

### 2.4 Proposed AI-Based Internship Application Workflow

The proposed AI Career Companion Agent provides a centralized workflow.

1. **Student Registration:** Students create an account and provide their basic information.
2. **Resume Upload:** Students upload their resumes in PDF or DOCX format.
3. **Resume Parsing:** The system extracts education, skills, projects, certifications, and experience.
4. **Candidate Profile Creation:** Extracted information is organized into a structured student profile.
5. **Internship Matching:** The Job-Resume Matching Agent compares the candidate profile with internship requirements.
6. **Skill Gap Analysis:** The Skill Gap Agent identifies missing skills and recommends areas for improvement.
7. **Resume Optimization:** The Resume Agent suggests improvements based on the selected internship.
8. **Cover Letter Generation:** The Cover Letter Agent generates a customized cover letter.
9. **Interview Preparation:** The Interview Agent generates relevant questions and provides feedback.
10. **Career Guidance:** The Career Assistant provides personalized career-related suggestions.
11. **Application Tracking:** Students can monitor their internship application progress.

### 2.5 Benefits of the Proposed Workflow

- Saves time during internship preparation.
- Provides personalized internship recommendations.
- Helps students understand their skill gaps.
- Improves resume quality.
- Simplifies cover letter preparation.
- Supports interview preparation.
- Organizes internship application activities in one platform.

### 2.6 Conclusion

The proposed AI-based internship application workflow simplifies the internship preparation process by integrating resume analysis, internship matching, skill gap identification, resume improvement, cover letter generation, and interview preparation into a single platform.

### 2.7 Internship Application Workflow Diagram

The following diagram illustrates the complete internship application workflow of the proposed AI Career Companion Agent.

![AI Career Companion Internship Application Workflow](images/internship_workflow.png)

**Figure 1:** AI-Based Internship Application Workflow

## 3. What is RAG (Retrieval-Augmented Generation)?

### 3.1 Introduction to RAG

RAG stands for Retrieval-Augmented Generation. It is an Artificial Intelligence technique that combines information retrieval with Large Language Models (LLMs).

It allows an AI system to retrieve relevant information from an external knowledge source before generating an answer.

Instead of depending only on the information learned during training, an LLM can use retrieved documents or database information to generate more relevant and context-specific responses.

### 3.2 Why is RAG Needed?

A traditional LLM generates answers based on its learned knowledge and the information provided in the prompt.

However, it may have limitations:

- It may not know the latest internship opportunities.
- It may generate incorrect or outdated information.
- It may not have access to a project's private internship database.
- It may provide general answers instead of personalized information.

RAG helps address these limitations by retrieving relevant information from an external knowledge base.

### 3.3 How RAG Works

RAG generally works through the following steps:

1. **Document Collection:** Collect relevant documents, such as internship descriptions, job requirements, company information, and eligibility criteria.
2. **Document Processing:** Extract text and divide large documents into smaller sections called chunks.
3. **Embedding Generation:** Convert text chunks into numerical representations called embeddings.
4. **Vector Storage:** Store the embeddings in a vector database for efficient similarity searching.
5. **User Query:** A student asks a question or searches for a suitable internship.
6. **Information Retrieval:** The system searches the knowledge base and retrieves relevant information.
7. **Context Augmentation:** The retrieved information is added to the prompt sent to the LLM.
8. **Answer Generation:** The LLM generates a response using the retrieved context.

### 3.4 Example in the AI Career Companion Project

Suppose a student asks:

"Find internships suitable for a beginner with Python and SQL skills."

The RAG pipeline performs the following operations:

- Searches the internship knowledge base.
- Retrieves internship descriptions requiring Python and SQL.
- Identifies relevant eligibility criteria and job requirements.
- Provides the retrieved information to the LLM.
- Generates internship recommendations based on the student's profile.

The system can also explain why a particular internship is suitable.

### 3.5 Advantages of RAG

- Provides answers using relevant external information.
- Helps access updated internship and job information.
- Reduces dependence on the LLM's internal knowledge alone.
- Supports context-aware responses.
- Can improve answer relevance and factual grounding.
- Allows knowledge bases to be updated without retraining the LLM.

### 3.6 Conclusion

RAG is an important technology for the AI Career Companion Agent because it enables the system to retrieve relevant internship information and generate context-aware responses. It will support internship recommendations, job requirement analysis, and career-related assistance.

### 4. RAG Architecture and Working

#### 4.1 Introduction

The AI Career Companion Agent uses Retrieval-Augmented Generation (RAG) to retrieve relevant internship information and generate personalized responses for students.

The RAG architecture connects an internship knowledge base with an AI language model. It helps the system provide recommendations based on internship descriptions, required skills, eligibility criteria, and student profiles.

#### 4.2 Components of the RAG Architecture

The main components are:

1. **Internship Data Sources:** Collects internship descriptions, company details, job requirements, and eligibility criteria.
2. **Document Processing:** Extracts text from collected documents and divides it into smaller chunks.
3. **Embedding Model:** Converts text chunks into numerical vectors.
4. **Vector Database:** Stores embeddings and allows similarity-based information retrieval.
5. **Student Query:** Accepts questions or internship search requests from students.
6. **Retriever:** Searches the vector database and identifies relevant internship information.
7. **Large Language Model (LLM):** Uses the retrieved information and student profile to generate responses.
8. **Response Generation:** Provides personalized internship recommendations and explanations.

#### 4.3 Working of RAG in Our Project

The RAG system works through two main processes:

**A. Knowledge Base Preparation**

- Collect internship descriptions and job-related information.
- Extract text from the collected documents.
- Divide the documents into smaller chunks.
- Generate embeddings for each chunk.
- Store the embeddings in a vector database.

**B. Student Query Processing**

- The student enters an internship-related query.
- The system converts the query into an embedding.
- The retriever searches for relevant information in the vector database.
- Relevant internship information is retrieved.
- The retrieved information and student profile are provided to the LLM.
- The LLM generates personalized recommendations.

#### 4.4 Example Scenario

Suppose a student has Python, SQL, and basic Machine Learning skills and asks:

"Suggest suitable AI and Data Science internships for me."

The RAG system searches its internship knowledge base and retrieves opportunities that match the student's skills and eligibility.

The LLM then generates recommendations, explains the matching requirements, and identifies any additional skills the student may need.

#### 4.5 Benefits of RAG in Our Project

- Provides internship recommendations based on external information.
- Helps retrieve relevant job requirements.
- Supports personalized student queries.
- Reduces dependence on the LLM's internal knowledge alone.
- Allows internship information to be updated without retraining the LLM.

#### 4.6 Conclusion

RAG acts as the information retrieval component of the AI Career Companion Agent. It connects the internship knowledge base with the LLM to generate relevant, context-aware, and personalized career assistance.

#### 4.7 RAG Architecture Diagram

The following diagram illustrates the RAG architecture proposed for the AI Career Companion Agent, including knowledge base preparation, information retrieval, and personalized response generation.

![RAG Architecture](images/rag_workflow.png)

**Figure 2:** RAG Architecture and Working of the AI Career Companion Agent

### 5. What is a Multi-Agent System?

#### 5.1 Introduction

A Multi-Agent System (MAS) is an AI-based system in which multiple independent agents work together to achieve a common goal.

Each agent is designed to perform a specific task. Agents can communicate, share information, and coordinate their activities to complete complex tasks.

In the AI Career Companion Agent, multiple specialized AI agents work together to help students with internship searching, resume improvement, skill gap analysis, and interview preparation.

#### 5.2 Why is a Multi-Agent System Needed?

A single AI model may handle multiple career-related tasks, but managing all activities through one system can become complex.

A Multi-Agent System helps divide the project into smaller tasks handled by specialized agents.

The main reasons for using this architecture are:

- **Task Specialization:** Each agent focuses on a particular career-related activity.
- **Modularity:** Each agent can be developed and maintained separately.
- **Scalability:** New agents can be added when additional features are required.
- **Coordination:** Agents can share relevant information to complete tasks.
- **Maintainability:** Changes to one agent can be made without redesigning the entire system.

#### 5.3 Working of the Multi-Agent System in Our Project

The AI Career Companion Agent uses six specialized agents.

The general workflow is:

1. The student registers and creates a profile.
2. The system extracts information from the uploaded resume.
3. The Job-Resume Matching Agent identifies suitable internships.
4. The Skill Gap Agent identifies missing skills.
5. The Resume Agent suggests improvements to the student's resume.
6. The Cover Letter Agent generates a customized cover letter.
7. The Interview Agent prepares relevant interview questions and feedback.
8. The Career Assistant Agent provides general career guidance.

The agents use information from the student's profile and relevant project data to provide personalized assistance.

#### 5.4 Agent Communication and Coordination

The agents work with a shared student profile and exchange relevant information through the backend system.

For example, the Job-Resume Matching Agent identifies a suitable internship. Its job requirements can then be used by the Skill Gap Agent to identify missing skills and by the Resume Agent to suggest relevant resume improvements.

A central backend coordinates requests and passes information between the agents.

#### 5.5 Advantages of Multi-Agent Architecture

- Divides complex tasks into smaller activities.
- Improves modularity and organization.
- Supports specialized AI-based functions.
- Makes future feature development easier.
- Allows agents to use shared student information.
- Supports personalized career assistance.

#### 5.6 Conclusion

A Multi-Agent System is an important part of the AI Career Companion Agent. It allows multiple specialized agents to collaborate and provide students with a unified platform for internship matching, resume improvement, skill development, interview preparation, and career guidance.

#### 5.7 Multi-Agent System Architecture Diagram

The following diagram illustrates how the six specialized AI agents communicate through a central backend coordinator and use shared student profile information to provide personalized career assistance.

![Multi-Agent Architecture](images/multi_agent_architecture.png)

**Figure 3:** Multi-Agent Architecture of the AI Career Companion Agent

### 6. Responsibilities of Six Agents

#### 6.1 Introduction

The AI Career Companion Agent consists of six specialized AI agents. Each agent performs a particular career-related task and works with information from the student's profile and resume.

The agents are coordinated through a central backend system to provide personalized career assistance.

#### 6.2 Job-Resume Matching Agent

**Purpose:**

To identify internship opportunities that match a student's qualifications, technical skills, interests, and experience.

**Responsibilities:**

- Analyze the student's skills and qualifications.
- Read internship descriptions and job requirements.
- Compare student profiles with internship requirements.
- Calculate or estimate a matching score.
- Recommend suitable internship opportunities.
- Explain why an internship matches the student's profile.

**Input:**
Student profile, resume details, and internship descriptions.

**Output:**
A list of relevant internships with matching scores and explanations.

**Example:**

If a student knows Python, SQL, and basic Machine Learning, this agent recommends internships that require these skills.

#### 6.3 Skill Gap Analysis Agent

**Purpose:**

To identify the skills a student needs to develop to become eligible for a selected internship or job role.

**Responsibilities:**

- Analyze the student's existing skills.
- Identify the skills required by a selected internship.
- Compare existing skills with required skills.
- Identify missing or insufficient skills.
- Recommend learning resources and improvement areas.
- Suggest a learning roadmap.

**Input:**
Student skills and internship requirements.

**Output:**
A list of missing skills and recommended learning activities.

**Example:**

If an internship requires Python, SQL, Machine Learning, and Power BI, but the student knows only Python and SQL, the agent identifies Machine Learning and Power BI as skill gaps.

#### 6.4 Resume Agent

**Purpose:**

To help students improve their resumes according to specific internship requirements.

**Responsibilities:**

- Analyze the uploaded resume.
- Identify missing or weak resume sections.
- Suggest improvements to project descriptions.
- Recommend relevant keywords based on internship requirements.
- Improve clarity and professional wording.
- Provide suggestions for customizing the resume.

**Input:**
Uploaded resume, structured student profile, and selected internship description.

**Output:**
Resume improvement suggestions and optimized content for the student to review.

**Example:**

If a student applies for a Data Science internship, the agent suggests highlighting relevant Python, SQL, data analysis, and Machine Learning projects.

#### 6.5 Cover Letter Agent

**Purpose:**

To generate customized cover letters for internship applications.

**Responsibilities:**

- Understand the student's qualifications and skills.
- Analyze the selected internship description.
- Identify relevant projects and achievements.
- Generate a personalized cover letter.
- Maintain professional language and formatting.
- Allow students to review and edit the generated content.

**Input:**
Student profile, resume information, company details, and internship description.

**Output:**
A customized cover letter.

**Example:**

For a Python Developer internship, the agent generates a cover letter highlighting the student's Python knowledge and relevant projects.

#### 6.6 Interview Preparation Agent

**Purpose:**

To help students prepare for technical and HR interviews.

**Responsibilities:**

- Analyze the selected job role and internship requirements.
- Generate technical interview questions.
- Generate HR interview questions.
- Provide sample answers and explanations.
- Evaluate student responses based on relevance and clarity.
- Provide feedback and improvement suggestions.

**Input:**
Student profile, selected internship, and student responses.

**Output:**
Interview questions, sample answers, evaluation, and feedback.

**Example:**

For a Data Science internship, the agent generates questions related to Python, SQL, statistics, and basic Machine Learning.

#### 6.7 Career Assistant Agent

**Purpose:**

To provide general career guidance and assist students throughout their internship preparation journey.

**Responsibilities:**

- Answer student career-related questions.
- Suggest suitable career paths based on student interests and skills.
- Explain different job roles and required skills.
- Recommend learning and improvement activities.
- Guide students through internship preparation.
- Provide personalized suggestions using available student profile information.

**Input:**
Student queries, interests, skills, and available profile information.

**Output:**
Personalized career guidance and recommendations.

**Example:**

A student who is interested in Artificial Intelligence but has basic programming knowledge can receive suggestions about the skills and learning steps needed to explore AI-related internships.

#### 6.8 Coordination Between the Six Agents

The six agents work together through a central backend coordinator.

For example:

1. The Job-Resume Matching Agent recommends a suitable internship.
2. The Skill Gap Analysis Agent identifies missing skills.
3. The Resume Agent suggests resume improvements.
4. The Cover Letter Agent generates a customized cover letter.
5. The Interview Preparation Agent prepares the student for interviews.
6. The Career Assistant Agent provides additional career guidance.

The shared student profile allows agents to use relevant information without requiring students to enter the same details repeatedly.

#### 6.9 Conclusion

The six specialized agents form the core intelligence layer of the AI Career Companion Agent. Each agent performs a specific task, while coordination through the backend creates a unified and personalized internship preparation experience.

#### 6.10 Six-Agent Workflow Diagram

The following diagram illustrates the responsibilities of the six specialized agents and how they work through the central backend coordinator to provide personalized career assistance.

![Six Agent Workflow](images/six_agents_workflow.png)

**Figure 4:** Responsibilities and Workflow of the Six AI Agents

### 7. Technology Stack Selection

### 7. Technology Stack Selection

#### 7.1 Introduction

Technology stack refers to the collection of programming languages, frameworks, libraries, databases, and tools used to develop a software application.

The AI Career Companion Agent uses a combination of web development technologies and Artificial Intelligence tools to provide internship matching, resume analysis, skill gap identification, and interview preparation.

The selected technologies focus on simplicity, scalability, ease of development, and availability of free or low-cost tools.

#### 7.2 Programming Language – Python

**Purpose:** Python is the primary programming language used for backend development and AI-related operations.

**Why Python?**

- Easy to learn and understand.
- Provides many AI and Machine Learning libraries.
- Supports LLM integration.
- Offers libraries for document processing and resume parsing.
- Suitable for rapid application development.

#### 7.3 Frontend – Streamlit

**Purpose:** Streamlit is used to develop the user interface of the application.

**Why Streamlit?**

- Simple Python-based web application development.
- Requires less frontend coding.
- Supports file uploads and interactive components.
- Suitable for developing dashboards and AI-based applications.
- Helps create prototypes quickly.

#### 7.4 Backend – FastAPI

**Purpose:** FastAPI manages application logic, API requests, database communication, and coordination between AI agents.

**Why FastAPI?**

- Fast and lightweight Python framework.
- Supports REST API development.
- Provides automatic API documentation.
- Supports data validation using Pydantic.
- Suitable for connecting the frontend with AI modules.

#### 7.5 Database – SQLite

**Purpose:** SQLite stores student profiles, extracted resume information, and application details.

**Why SQLite?**

- Easy to configure and use.
- Does not require a separate database server.
- Suitable for small and medium-sized project prototypes.
- Supports structured data storage.
- Reduces initial development complexity.

#### 7.6 Large Language Model – Gemini API

**Purpose:** An LLM is used to understand student queries, analyze resume information, generate cover letters, prepare interview questions, and provide career guidance.

**Why Gemini API?**

- Supports natural language understanding and generation.
- Can assist with resume analysis and content generation.
- Can be integrated into Python applications.
- Provides API-based access to language model capabilities.

The selected model and API usage limits will be verified during implementation. An alternative LLM can be considered if required.

#### 7.7 Resume Parsing – PyMuPDF and python-docx

**Purpose:** These Python libraries are used to extract text from uploaded resumes.

- **PyMuPDF:** Extracts text from PDF documents.
- **python-docx:** Reads text and paragraphs from DOCX documents.

The extracted text is passed to the AI extraction module to identify skills, education, projects, certifications, and experience.

#### 7.8 Data Validation – Pydantic

**Purpose:** Pydantic validates and organizes extracted information into structured data.

**Why Pydantic?**

- Validates data fields.
- Helps maintain consistent student profile information.
- Works with FastAPI.
- Makes it easier to handle structured LLM outputs.

#### 7.9 Vector Database – ChromaDB

**Purpose:** ChromaDB stores document embeddings and supports similarity-based retrieval for the RAG pipeline.

**Why ChromaDB?**

- Suitable for small-scale RAG applications.
- Supports vector similarity search.
- Can be integrated with Python.
- Useful for retrieving relevant internship information.

#### 7.10 Version Control – Git and GitHub

**Purpose:** Git and GitHub are used to manage source code and support collaboration among team members.

**Why GitHub?**

- Maintains project source code.
- Supports team collaboration.
- Tracks code changes.
- Allows developers to work on separate project modules.
- Provides a central repository for project documentation.

#### 7.11 Summary of Selected Technologies

The following table summarizes the proposed technology stack.

| Component            | Selected Technology  |
| -------------------- | -------------------- |
| Programming Language | Python               |
| Frontend             | Streamlit            |
| Backend              | FastAPI              |
| Database             | SQLite               |
| Large Language Model | Gemini API           |
| Resume Parsing       | PyMuPDF, python-docx |
| Data Validation      | Pydantic             |
| Vector Database      | ChromaDB             |
| Version Control      | Git and GitHub       |

#### 7.12 Conclusion

The selected technology stack provides the required tools to develop the AI Career Companion Agent. Python supports AI and backend development, Streamlit provides a simple user interface, FastAPI manages application services, and SQLite stores student information. Gemini API supports AI-based content generation, while ChromaDB supports information retrieval through RAG.

These technologies provide a practical foundation for developing and testing the proposed system within the available project timeline.

#### 7.13 Technology Stack Architecture Diagram

The following diagram illustrates the proposed technology stack and the interaction between the frontend, backend, database, resume parser, AI agents, LLM, and RAG components.

![Technology Stack Architecture](images/technology_stack_architecture.png)

**Figure 5:** Technology Stack Architecture of the AI Career Companion Agent

### 8. Why We Selected These Technologies?

#### 8.1 Introduction

Selecting suitable technologies is an important part of software development. The technologies should support the project requirements, reduce development complexity, and allow future improvements.

For the AI Career Companion Agent, the proposed technology stack was selected based on ease of learning, development speed, AI integration, cost, and scalability.

#### 8.2 Reasons for Selecting Python

Python was selected as the primary programming language because it is beginner-friendly and provides extensive support for Artificial Intelligence and Machine Learning.

**Reasons:**

- Simple syntax and easy readability.
- Large collection of AI and ML libraries.
- Supports integration with LLM APIs.
- Provides libraries for resume parsing and document processing.
- Suitable for developing AI-powered applications.

#### 8.3 Reasons for Selecting Streamlit

Streamlit was selected for frontend development because it allows developers to create interactive web applications using Python.

**Reasons:**

- No extensive HTML, CSS, or JavaScript knowledge is required for a basic interface.
- Supports file uploads and interactive elements.
- Easy integration with Python-based AI modules.
- Faster development of dashboards and prototypes.

#### 8.4 Reasons for Selecting FastAPI

FastAPI was selected as the backend framework because it provides a simple and efficient way to develop APIs.

**Reasons:**

- Supports fast API development.
- Provides automatic API documentation.
- Integrates with Python libraries.
- Supports request and response validation.
- Helps connect the frontend, database, and AI agents.

#### 8.5 Reasons for Selecting SQLite

SQLite was selected as the initial database because it is simple to configure and suitable for a project prototype.

**Reasons:**

- Does not require a separate database server.
- Easy to integrate with Python.
- Suitable for storing structured student information.
- Reduces initial setup and maintenance effort.

A database such as PostgreSQL can be considered if the application requires more advanced multi-user database operations.

#### 8.6 Reasons for Selecting Gemini API

Gemini API was selected as the proposed LLM integration because it can support natural language understanding and content generation.

**Reasons:**

- Can analyze structured and unstructured text.
- Supports resume-related content analysis.
- Can generate customized cover letters.
- Can generate interview questions and sample answers.
- Can provide conversational career assistance.

The final model selection will depend on API availability, usage limits, response quality, and project cost.

#### 8.7 Reasons for Selecting PyMuPDF and python-docx

These libraries were selected to extract text from PDF and DOCX resume files.

**Reasons:**

- Support commonly used resume formats.
- Easy integration with Python.
- Help extract text before AI-based analysis.
- Reduce the need to implement document extraction from scratch.

#### 8.8 Reasons for Selecting ChromaDB

ChromaDB was selected as the proposed vector database for the RAG implementation.

**Reasons:**

- Supports vector storage and similarity search.
- Integrates with Python-based applications.
- Suitable for storing internship document embeddings.
- Supports retrieval of relevant information for LLM responses.

#### 8.9 Reasons for Selecting Git and GitHub

Git and GitHub were selected to support source code management and collaboration among team members.

**Reasons:**

- Supports collaborative development.
- Tracks changes in source code.
- Helps manage different project modules.
- Provides a centralized project repository.
- Supports documentation and milestone submissions.

#### 8.10 Comparison with Alternative Technologies

| Component            | Selected Technology | Alternative |
| -------------------- | ------------------- | ----------- |
| Programming Language | Python              | Java        |
| Frontend             | Streamlit           | React.js    |
| Backend              | FastAPI             | Flask       |
| Database             | SQLite              | MySQL       |
| LLM                  | Gemini API          | OpenAI API  |
| Vector Database      | ChromaDB            | FAISS       |
| Version Control      | GitHub              | GitLab      |

The selected technologies are preferred for this project because they provide a practical balance of development simplicity, AI integration, and implementation time. The alternatives are also valid options depending on project requirements.

#### 8.11 Overall Technology Selection Criteria

The technology stack was selected based on the following criteria:

1. **Ease of Development:** Technologies should be easy for the team to understand and implement.
2. **AI Integration:** They should support LLMs, resume analysis, and RAG.
3. **Cost Effectiveness:** Prefer free or low-cost development tools and services.
4. **Compatibility:** Components should integrate smoothly with one another.
5. **Maintainability:** The application should be easy to update and maintain.
6. **Scalability:** The architecture should allow future enhancements.

#### 8.12 Conclusion

The proposed technology stack was selected to provide a simple, cost-effective, and practical development environment for the AI Career Companion Agent. The combination of Python, Streamlit, FastAPI, SQLite, Gemini API, and ChromaDB supports the major functional requirements of the project.

The selected technologies will be evaluated during implementation and can be adjusted based on technical requirements, API availability, and testing results.
