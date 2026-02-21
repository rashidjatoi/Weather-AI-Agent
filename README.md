# Weather-AI-Agent

A Python-based AI agent that uses the Groq LLM to answer weather-related queries. The agent is designed to demonstrate tool usage and LLM integration, with a mock weather function for demonstration purposes.

## Features
- Integrates with Groq LLM for conversational AI
- Supports tool calls for weather queries
- Mock implementation for temperature retrieval (can be extended to real APIs)
- Modular agent design for easy extension

## Requirements
- Python 3.8+
- Groq Python SDK
- python-dotenv

## Setup
1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd Weather-AI-Agent
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   Or, if using pyproject.toml:
   ```bash
   pip install .
   ```
3. Create a `.env` file in the project root and add your Groq API key:
   ```env
   GROQ_API_KEY=your_api_key_here
   ```

## Usage
Run the main script:
```bash
python main.py
```

The agent will respond to the sample query about the temperature in Tokyo. You can modify the query in `main.py` to ask about other cities.

## Project Structure
- `main.py`: Main script containing the agent logic and tool definitions
- `pyproject.toml`: Project metadata and dependencies
- `.env`: Environment variables (not included in repo)
- `.gitignore`: Git ignore rules
- `README.md`: Project documentation

## Extending
To connect to a real weather API:
- Replace the `get_temperature` function in `main.py` with API calls (e.g., OpenWeatherMap, WeatherAPI)
- Update the tool schema if needed

## License
MIT License

## Author
Your Name

---
For questions or contributions, please open an issue or pull request.
