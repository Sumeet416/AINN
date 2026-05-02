# AI-Powered YouTube Video Summarizer

This project is an automated AI workflow designed to extract YouTube video transcripts and generate comprehensive summaries. It is built using **CrewAI**, **Google's Gemini model**, and the **YouTube Transcript API**.

## How It Works

The inner workings rely on a multi-agent system constructed with CrewAI:

1. **Input & Preparation**
   - The user provides a YouTube URL.
   - The pipeline uses a utility function to extract the 11-character Video ID from various URL formats.
   - It fetches the `GEMINI_API_KEY` from the `.env` file to initialize the language model (Gemini 2.5 Flash).

2. **Transcript Extractor Agent**
   - **Role:** YouTube Transcript Extraction Specialist.
   - **Action:** Uses a custom CrewAI tool (`fetch_youtube_transcript`) invoking `youtube-transcript-api` to pull the video content as text.
   - **Error Handling:** Gracefully handles missing captions, unavailable videos, and language selection (prioritizing English).

3. **Content Summarizer Agent**
   - **Role:** Content Analysis and Summarization Expert.
   - **Action:** Takes the raw transcript text extracted by the first agent and analyzes it using Gemini.
   - **Output formatting:** It structures the text strictly into a 250-350 word summary containing:
     - Overview (2-3 sentences)
     - Key Points (4-6 bullet points)
     - Detailed Insights (2-3 paragraphs)
     - Key Takeaways (3-4 bullet points)

## Getting Started

1. Set up your `.env` file in the root directory:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
2. Install the necessary dependencies (already included in the first cell of the notebook):
   ```bash
   pip install crewai crewai[tools] crewai[google-genai] youtube-transcript-api python-dotenv
   ```
3. Open `main.ipynb`, configure the `youtube_url` at the end of the script, and run all cells sequentially to view the generated summary!
