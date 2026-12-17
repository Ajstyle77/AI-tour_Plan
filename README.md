# Agentic AI-Based Travel Planning Assistant

An AI-powered travel planning assistant built with "CrewAI", ""Ollama"" (Llama 3.2), and ""DuckDuckGo Search"". The project uses specialized AI agents to research a destination and prepare a practical travel plan based on the traveler's dates and interests.

## Features

- ""Destination research: Collects information about attractions, neighborhoods, local customs, weather, events, and practical travel considerations.
- Local guide recommendations:** Suggests activities, cultural landmarks, dining experiences, and outdoor activities based on user interests.
- Transportation research:** Researches travel and local transportation options, estimated costs, schedules, and guidance.
- Accommodation research:** Looks for accommodation options, amenities, locations, and estimated prices.
- Travel-plan generation:** Combines research into a Markdown travel plan with a day-by-day itinerary.
- Language handling:** Tasks instruct the agents to respond in French when the destination is in a French-speaking country.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| CrewAI | Multi-agent orchestration and task management |
| Ollama | Runs the local Llama 3.2 language model |
| Llama 3.2 | Language model used by the agents |
| DuckDuckGo Search | Web search tool for travel research |
| LangChain Community | Provides the DuckDuckGo search integration |
| Jupyter Notebook | Development and execution environment |

## Project Workflow

The notebook defines specialist agents and tasks, then runs them in a sequential CrewAI workflow.

1. The traveler provides the origin, destination, travel dates, and interests.
2. The destination research agent gathers destination information.
3. The local guide agent recommends activities and experiences.
4. The transportation expert researches transport options and estimated costs.
5. The hotel expert researches accommodation options.
6. The planning expert combines the research into a travel plan.

```text
Traveler's inputs
       |
       v
CrewAI agents and tasks
       |
       +--> Destination research
       |
       +--> Local guide recommendations
       |
       +--> Transportation research
       |
       +--> Accommodation research
       |
       v
Travel planning expert
       |
       v
Markdown travel plan and reports
```

## Agents

| Agent | Responsibility |
|---|---|
| Destination Research Expert | Researches attractions, neighborhoods, customs, weather, events, and travel guidance |
| Local Tour Guide | Recommends activities, dining, cultural experiences, and attractions based on interests |
| Transportation Expert | Researches transport options, schedules, costs, and local transit |
| Hotel Booking Expert | Researches accommodation, amenities, locations, and estimated prices |
| Travel Planning Expert | Synthesizes the research into a structured travel plan |

The notebook contains several iterations of agent and task definitions. The final execution section assembles the destination, guide, and planning tasks into a sequential Crew. Transportation and hotel tasks are also defined in the notebook's broader workflow, but the final Crew assembly shown in the notebook runs the destination, guide, and planner tasks.

## Requirements

- Python 3.10 or a compatible version supported by your installed CrewAI release
- [Ollama](https://ollama.com/) installed and running
- Llama 3.2 downloaded in Ollama
- Jupyter Notebook or JupyterLab
- Internet access for DuckDuckGo search

## Installation and Setup

### 1. Clone or download the project

If the project is in a Git repository:

```bash
git clone <your-repository-url>
cd <project-folder>
```

Otherwise, open the downloaded project folder in your terminal or VS Code.

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

The notebook imports the following packages:

```bash
pip install crewai langchain langchain-community langchain-ollama duckduckgo-search jupyter
```

If a package is missing when you run the notebook, install it in the same Python environment used by Jupyter.

### 4. Install and start Ollama

Install Ollama from [ollama.com](https://ollama.com/), then download the model:

```bash
ollama pull llama3.2
```

Start the Ollama service. The notebook configures CrewAI to connect to:

```text
http://localhost:11434
```

Check that the model is available:

```bash
ollama list
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `ai_based_trip_advisor.ipynb` and run the cells in order.

## Configure Your Trip

The notebook uses these trip variables:

```python
from_city = "India"
destination_city = "Paris"
date_from = "1st March 2025"
date_to = "7th March 2025"
interests = "sightseeing and good food"
```

Change the values to match your trip before running the tasks. The destination should not be left blank. Use travel dates in a clear format.

The notebook also uses default values in some cells when variables are not already defined. Review the trip variables and ensure they are set consistently before executing the agent tasks.

## Running the Project

1. Start Ollama and confirm that the `llama3.2` model is available.
2. Activate the Python environment where the dependencies are installed.
3. Start Jupyter Notebook.
4. Open `ai_based_trip_advisor.ipynb`.
5. Set the origin, destination, dates, and interests.
6. Run the notebook cells in order.
7. Allow the CrewAI agents to perform their research and generate the Markdown output files.

The final crew in the notebook uses `Process.sequential` and calls `crew.kickoff_async()`.

## Generated Reports

The notebook configures agents to write Markdown reports, including:

| File | Intended content |
|---|---|
| `city_report.md` | Accommodation, daily expenses, transportation, visa information, travel advisories, weather, events, and practical tips |
| `guide_report.md` | Activities, attractions, dining, and experiences tailored to the traveler's interests |
| `transport_report.md` | Transportation options, schedules, estimated costs, and guidance |
| `hotel_report.md` | Accommodation options, amenities, estimated prices, and booking guidance |
| `travel_plan.md` | Combined destination information and day-by-day itinerary |

The files are created when the corresponding tasks execute successfully. The uploaded `city_report.md` is an example report for Paris for **1–7 March 2025**. Its prices, transport details, visa statements, weather information, and safety guidance are historical/sample output and should be independently checked before being used for a real trip.

## Important Notes

- **Verify travel information:** AI-generated search results can be incomplete or outdated. Confirm visa and entry requirements with official government sources, and verify transport fares, schedules, hotel prices, availability, weather, and events before booking.
- **Local model required:** Ollama must be running locally at `http://localhost:11434`, and the `llama3.2` model must be installed.
- **Internet required for research:** The DuckDuckGo search tool needs an internet connection.
- **Notebook consistency:** The notebook contains repeated and revised definitions of agents and tasks. Set trip variables once and check that later cells do not overwrite them unexpectedly.
- **No booking integration is shown:** The notebook researches and recommends travel options; it does not demonstrate completing hotel, flight, or ticket reservations.

## Troubleshooting

### Ollama connection error

- Make sure Ollama is installed and running.
- Confirm the service is available at `http://localhost:11434`.
- Run `ollama list` and verify that `llama3.2` is installed.

### Model not found

```bash
ollama pull llama3.2
```

### Python package import error

Activate the correct virtual environment and install the missing package:

```bash
pip install <package-name>
```

If Jupyter is using a different Python environment, install and select the matching kernel.

### Search tool error

Check your internet connection and confirm the DuckDuckGo search dependency is installed.

### Missing report files

Check that the relevant CrewAI task ran successfully and that the notebook's current working directory is the folder where you expect the Markdown files to be written.

## Future Improvements

- Add a Streamlit user interface for entering trip details.
- Add budget preferences and traveler count.
- Add flight and hotel booking links from verified providers.
- Add stronger validation and error handling for search results.
- Add report download and export options.
- Add unit tests and a `requirements.txt` file for reproducible setup.

## Project Files

```text
project-folder/
├── ai_based_trip_advisor.ipynb
├── city_report.md
├── guide_report.md          # generated when the guide task runs
├── transport_report.md      # generated when the transport task runs
├── hotel_report.md          # generated when the hotel task runs
└── travel_plan.md           # generated when the planner task runs
```

## Disclaimer

This project is an AI-assisted research and itinerary-planning demonstration. It does not guarantee the accuracy or availability of travel information and does not make reservations. Always verify important details with official sources and service providers before making travel decisions.

