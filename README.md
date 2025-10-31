# LangGraph Travel Agent

This repository contains a comprehensive implementation of an AI-powered travel agent using LangGraph. The travel agent processes natural language queries, searches for real-time flight and hotel information at desired destinations, and provides personalized travel recommendations based on user preferences.

## Project Overview

The travel agent utilizes several key components:
- **LangGraph**: For orchestrating the conversational flow and decision-making process
- **OpenAI**: For natural language processing and understanding
- **SerpAPI**: For real-time travel data retrieval

### Key Features
- Natural language query processing
- Real-time flight search and recommendations
- Hotel availability and booking assistance
- Personalized travel itineraries
- Interactive conversation flow

## Project Structure

```
travel-agent/
├── agent.py        # Core travel agent implementation
├── graph.py        # LangGraph workflow definitions
├── main.py         # Streamlit application entry point
├── tools.py        # Utility functions and API integrations
└── requirements.txt # Project dependencies
```

## Getting Started

Follow these instructions to set up and run the travel agent on your local machine.

### Prerequisites

Ensure you have the following python version:

- Python 3.11+

### Installation

1. **Clone the repository**:

    ```bash
    git clone https://github.com/2020uce0047/travel-agent.git
    ```

2. **Navigate to the project directory**:

    ```bash
    cd langgraph-travel-agent
    ```

3. **Create a `.env` file in the parent directory** and add your API keys:

    ```env
    OPENAI_API_KEY = your-openai-key
    SERP_API_KEY = your-serpapi-key
    ```

4. **Install the required packages**:

    ```bash
    pip install -r requirements.txt
    ```

### Running the Application

1. **Open a terminal in the parent directory**.
2. **Run the Streamlit application**:

    ```bash
    streamlit run main.py
    ```

The application should now be running on `http://localhost:8501`. Open this URL in your browser to interact with the travel agent.

## Usage Examples

Here are some example queries you can try with the travel agent:

1. "Find me flights from New York to Paris for next month"
2. "I need a hotel in Tokyo near the city center for 3 nights"
3. "Plan a week-long trip to Barcelona with budget-friendly options"

The agent will process your query and provide:
- Available flight options with prices and timings
- Hotel recommendations based on your preferences
- Additional travel suggestions and tips

## Configuration Options

You can customize the travel agent's behavior by modifying the following settings:

1. **Environment Variables**:
   - `OPENAI_API_KEY`: Your OpenAI API key for language processing
   - `SERP_API_KEY`: Your SerpAPI key for travel data
   
2. **Optional Settings** (in `config.py`):
   - `DEFAULT_CURRENCY`: Set your preferred currency for prices
   - `TEMPERATURE`: Adjust the creativity of AI responses
   - `MAX_RETRIES`: Number of API retry attempts

## Troubleshooting

Common issues and solutions:

1. **API Key Errors**:
   - Ensure your API keys are correctly set in the `.env` file
   - Verify API key permissions and quotas

2. **Connection Issues**:
   - Check your internet connection
   - Verify if the SerpAPI service is accessible
   - Ensure you're using compatible Python version (3.11+)

3. **Performance Issues**:
   - Try reducing the conversation history size
   - Check system memory usage
   - Update to the latest package versions

## Contributing

Feel free to fork this repository and submit pull requests. Your contributions are welcome!

## Support

If you encounter any issues or need assistance:
1. Check the troubleshooting guide above
2. Open an issue on GitHub
3. Review existing issues for similar problems
4. Join our community discussions

## License

This project is licensed under the MIT License - see the LICENSE file for details.
