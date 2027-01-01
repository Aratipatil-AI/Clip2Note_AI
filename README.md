🎬 Clip2Note AI

An AI-powered YouTube learning assistant built with LangGraph, FastAPI, and Groq (llama-3.1-8b-instant). Given any YouTube video URL, the workflow extracts its transcript, generates a concise summary, creates comprehension questions, recommends next learning steps, and searches for related YouTube videos in parallel.

✨ Key Features

• Automated Video ID & Transcript Extraction: Parses YouTube URLs using structured LLM outputs and fetches full video transcripts via youtube-transcript-api.
• Parallel LangGraph Workflow: Runs summarization, keyword extraction, comprehension question generation, next-step recommendations, and related video search across branching graph nodes.
• FastAPI REST Endpoint: Exposes a /summarizer POST endpoint for easy integration with frontends or external tools.
• LangGraph Studio Ready: Includes langgraph.json configuration for visual graph inspection and local testing via LangGraph CLI.

🏗️ Workflow Architecture

The state graph (GraphState validated with Pydantic) executes the following pipeline:
1. extract_video_id: Extracts the YouTube video ID from the input video_url using structured output.
2. extract_transcript: Fetches and merges transcript text snippets for the extracted video_id.
3. Parallel Branches:
	• summarize_transcript → Generates a concise summary, which then triggers generate_questions (5 study questions) and next_steps (follow-up learning topics) in parallel.
	• find_keywords → Extracts the core topic keyword and passes it to video_suggestion (YouTubeSearchTool) to fetch related videos.

🛠️ Tech Stack

• Orchestration: LangGraph, LangChain
• LLM Inference: Groq API (llama-3.1-8b-instant)
• Backend API: FastAPI, Uvicorn, Pydantic
• YouTube Tools: youtube-transcript-api, youtube-search

📂 Project Structure

Show Code
Download diagram SVG

🚀 Getting Started


1. Clone the Repository

bash
git clone https://github.com<your-username>/<your-repo-name>.git
cd <your-repo-name>
Use code with caution.

2. Install Dependencies

bash
pip install -r requirements.txt
Use code with caution.

3. Configure Environment Variables

Create a .env file in the root directory and add your Groq API key:
env
GROQ_API_KEY=your_groq_api_key_here
Use code with caution.

4. Run the Application

Option A: Start the FastAPI Server
bash
uvicorn app:app --reload
Use code with caution.
Open the interactive API docs at http://127.0.0 and send a POST request to /summarizer?video_url=<YOUTUBE_URL>.
Option B: Run with LangGraph Dev Server
bash
langgraph dev
Use code with caution.

📡 API Usage Example

Request:
bash
curl -X POST "http://127.0.0"
Use code with caution.
Response JSON Fields:
• video_url: Original input URL
• video_id: Extracted YouTube ID
• transcript: Full extracted transcript text
• summary: Concise summary of the video
• questions: 5 generated review questions
• next_steps: Suggested follow-up topics to learn next
• keyword: Primary topic keyword
• video_suggestions: Related YouTube video recommendations
