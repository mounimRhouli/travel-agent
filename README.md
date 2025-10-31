# AI Travel Agent with LangGraph

A sophisticated travel planning assistant that leverages LangGraph, LangChain, and OpenAI to provide intelligent travel recommendations. This agent helps users find flights and hotels using natural language queries, powered by real-time data from SerpAPI.

## Technical Implementation

### Core Components

1. **Query Processing (`agent.py`)**
   - Uses OpenAI's ChatGPT for natural language understanding
   - Implements a function-calling pattern for structured queries
   - Handles error states and fallback responses

2. **Workflow Management (`graph.py`)**
   - Built on LangGraph for state management
   - Implements a directed graph for query processing flow
   - Handles state transitions and conditional routing

### Travel Tools (`tools.py`)
```python
@tool('flight-search')
@tool('hotel-search')
```
- Custom tools for flight and hotel searches
- Real-time data fetching via SerpAPI
- Structured response formatting for both searches
- Error handling and data validation

### User Interface (`main.py`)
- Streamlit-based web interface
- Simple query input and response display
- JSON response formatting
- Clean, user-friendly display

## Getting Started

### Prerequisites
- Python 3.11 or higher
- OpenAI API key
- SerpAPI key

### Installation Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/2020uce0047/travel-agent.git
   cd travel-agent
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure API keys:
   Create a `.env` file with:
   ```env
   OPENAI_API_KEY=your_openai_key
   SERP_API_KEY=your_serpapi_key
   ```

### Launch Application

Start the application with:
```bash
streamlit run main.py
```
The web interface will be available at `http://localhost:8501`

## Available Search Options

### Flight Search Parameters
- Departure and arrival IATA codes
- Travel dates (outbound and return)
- Currency (default: INR)
- Returns:
  - Airlines list
  - Layover information
  - Total duration
  - Pricing in specified currency

### Hotel Search Parameters
- Location (city/area)
- Check-in/out dates
- Number of guests (adults/children)
- Optional filters:
  - Property types
  - Price range
  - Country location (2-letter codes)
- Returns:
  - Property names
  - Nightly rates
  - Overall ratings

## Query Examples

```text
Input: "Find flights from Delhi to London for next week and hotels in central London"

Response includes:
{
    "flight_details": [
        {
            "airlines": [...],
            "layover": "NA" or [...],
            "Duration": "total_duration",
            "price": "price_in_INR"
        }
    ],
    "hotel_details": [
        {
            "property_name": "...",
            "rate_per_night": "...",
            "rating": "..."
        }
    ]
}
```

## Dependencies

Key packages and versions (from requirements.txt):
- langchain==0.2.3
- langgraph==0.1.5
- langchain-openai==0.1.13
- python-dotenv==1.0.1
- streamlit

## Error Handling

The agent implements robust error handling for:
- Invalid API responses
- Missing search parameters
- Network failures
- Invalid location codes

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
