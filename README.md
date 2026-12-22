# 📧 GenAI Cold Email Generator

An AI-powered cold email generation application built using **Python, LangChain, Groq LLMs, Streamlit, and ChromaDB**.

This application helps software services companies generate personalized cold emails for potential clients based on job opportunities listed on company career pages.

Instead of manually writing outreach emails, users can provide a company's careers page URL, extract relevant job descriptions, retrieve matching portfolio projects, and generate personalized emails using a Large Language Model (LLM).

## 🚀 Project Overview

In today's competitive IT industry, software service companies often need to reach out to organizations that are hiring technical professionals.

This project automates part of that business development process using Generative AI.

**Example Scenario:**

- Nike is hiring a Principal Software Engineer.
- AtliQ Technologies provides software development services.
- A business development executive wants to approach Nike with a personalized email.
- The application analyzes the job requirements and generates a relevant cold email showcasing matching portfolio projects.

## ✨ Key Features

- **Career Page URL Processing:** Extracts job opportunities from a company's careers page.
- **Job Description Extraction:** Identifies relevant job requirements and descriptions.
- **LLM-Powered Email Generation:** Uses Groq-hosted language models to generate personalized cold emails.
- **Semantic Search:** Retrieves relevant portfolio projects using ChromaDB vector search.
- **Context-Aware Personalization:** Matches portfolio links with job descriptions.
- **Interactive Web Interface:** Provides an easy-to-use interface through Streamlit.

## 🏗️ Architecture

![Project Architecture](imgs/architecture.png)

### Application Workflow

1. User enters a company's career page URL.
2. The application extracts job listings from the webpage.
3. LangChain processes the extracted job descriptions.
4. Relevant portfolio projects are retrieved from ChromaDB using semantic search.
5. The retrieved context and job requirements are passed to the Groq LLM.
6. The LLM generates a personalized cold email.
7. The generated email is displayed through the Streamlit interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| LangChain | LLM application orchestration |
| Groq | LLM inference |
| ChromaDB | Vector database |
| Embeddings | Semantic representation and similarity search |
| Pandas | Portfolio data processing |
| dotenv | Environment variable management |

## 📂 Project Structure

```text
genai-cold-email-generator/
│
├── app/
│   ├── main.py
│   ├── chains.py
│   ├── portfolio.py
│   ├── utils.py
│   ├── resource/
│   └── .env.example
│
├── imgs/
│   ├── img.png
│   └── architecture.png
│
├── vectorstore/
│
├── email_generator.ipynb
├── tutorial_chromadb.ipynb
├── tutorial_groq.ipynb
├── my_portfolio.csv
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/genai-cold-email-generator.git
```

### 2. Navigate to the project directory

```bash
cd genai-cold-email-generator
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Groq API key

Create a `.env` file inside the `app` directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from:

https://console.groq.com/keys

**Important:** Never upload your actual API key or `.env` file to GitHub.

### 6. Run the application

```bash
streamlit run app/main.py
```

### 7. Open the application

Visit:

http://localhost:8501

## 🖥️ Application Screenshots

Add screenshots of your running application here.

![Application Screenshot](imgs/img.png)

## 🧠 Key Concepts Demonstrated

This project demonstrates practical implementation of:

- Generative AI and Large Language Models (LLMs)
- Prompt Engineering
- LangChain-based LLM workflows
- Vector databases and semantic search
- Text embeddings and similarity retrieval
- Context-aware content generation
- API integration
- Python application development
- Streamlit-based application deployment

## 🔮 Future Improvements

- Add support for multiple LLM providers.
- Improve career-page extraction for different website structures.
- Add email editing and export functionality.
- Introduce user authentication and session management.
- Add evaluation of generated email quality.
- Deploy the application using Streamlit Community Cloud.
- Improve error handling and logging.

## 👨‍💻 Author

**Prathamesh Suryawanshi**

Aspiring Generative AI / Machine Learning Engineer.

GitHub: https://github.com/Patu90

LinkedIn: linkedin.com/in/prathamesh-suryawanshi-5ab539215

---

**Note:** This project was developed for learning and demonstration purposes. Generated emails should be reviewed before being used for actual business communication.
