# ReAct Agent from Scratch

A simple ReAct (Reasoning and Acting) agent implementation built from scratch using GPT models. The agent implements the Thought → Action → Observation loop to answer user queries effectively by using tools and performing computations.

## 🎯 Overview

This project demonstrates how to build a ReAct agent that:
- Reasons about user queries (Thought)
- Takes actions using available tools (Action)
- Observes results and iterates (Observation)
- Provides final answers

The agent uses simple tools (like price lookups and calculations) to extend its capabilities beyond basic language processing.

## ✨ Features

- **ReAct Loop Implementation**: Full Thought → Action → Observation → Answer cycle
- **Tool Integration**: Modular action system for extending agent capabilities
- **Multi-turn Reasoning**: Handles complex queries requiring multiple actions
- **Error Handling**: Robust error detection and handling
- **Flexible Parsing**: Handles markdown formatting and whitespace variations
- **Comprehensive Documentation**: Multiple guides for understanding the implementation

## 📋 Prerequisites

- Python 3.7+
- Jupyter Notebook (for running the notebook)
- OpenRouter API key (or OpenAI API key if modifying the code)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/panditpooja/ReAct-AI-Agent-From-Scatch.git
```

### 2. Install Dependencies

Using pip:

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install openai python-dotenv
```

If using the notebook, you can also run the installation cell:

```python
!pip install openai python-dotenv
```

### 3. Set Up Environment Variables

1. Copy the example environment file:

```bash
# On Windows (PowerShell)
Copy-Item .env.example .env

# On Linux/Mac
cp .env.example .env
```

2. Edit the `.env` file and add your API key:

```env
OPENROUTER_API_KEY=sk-or-v1-your-actual-api-key-here
```

**Getting an API Key:**
- For OpenRouter: Visit [https://openrouter.ai/keys](https://openrouter.ai/keys)
- For OpenAI: Visit [https://platform.openai.com/account/api-keys](https://platform.openai.com/account/api-keys)

**Note:** The `.env` file is already in `.gitignore` to protect your API key.

## 📖 Usage

### Running the Notebook

1. Open `ReAct_Agent_From_Scratch.ipynb` in Jupyter Notebook
2. Run all cells in order
3. Test with example queries:

```python
# Simple query
query("What is the price of a banana?")

# Complex query requiring multiple actions
query("What is the price of 2 bananas and 3 oranges?")

# Multi-step calculation
query("If I bought 10 apples, 10 bananas, and 2 oranges, how much would it cost?")
```

### Example Output

```
--- Turn 1 ---
Thought: I need to retrieve the price of a banana.
Action: get_fruit_price: banana
PAUSE

-- running get_fruit_price banana
Observation: The price of a banana is $1.2

--- Turn 2 ---
Answer: The price of a banana is $1.2.

✓ Final answer found!
```

## 📁 Project Structure

```
ReAct-AI-Agent-From-Scatch/
│
├── ReAct_Agent_From_Scratch.ipynb     # Main notebook with implementation
├── README.md                           # This file - project documentation
├── requirements.txt                    # Python dependencies
├── .env.example                        # Example environment variables file
├── .gitignore                          # Git ignore file
```

## 🔧 Configuration

### Using OpenRouter (Current Setup)

The code is configured to use OpenRouter by default. To configure:

1. Get your API key from [OpenRouter](https://openrouter.ai/keys)
2. Add to `.env`: `OPENROUTER_API_KEY=sk-or-v1-your-key`
3. For free models, configure privacy settings at [OpenRouter Settings](https://openrouter.ai/settings/privacy)

### Using OpenAI Directly

To use OpenAI directly, modify the client initialization:

```python
from openai import OpenAI
client = OpenAI()  # Uses OPENAI_API_KEY from environment
```

And update the model name in the Agent class:

```python
completion = client.chat.completions.create(
    model="gpt-4o-mini",  # or your preferred model
    ...
)
```

## 🧠 How It Works

### ReAct Loop

1. **Thought**: Agent analyzes the question
2. **Action**: Agent decides which tool to use
3. **PAUSE**: System waits for action execution
4. **Observation**: Tool returns result
5. **Repeat** or **Answer**: Agent either continues or provides final answer

### Example Flow

```
User: "What is the price of 2 bananas and 3 oranges?"

Turn 1:
  Thought: Need prices for bananas and oranges
  Action: get_fruit_price: banana
  Observation: $1.2

Turn 2:
  Thought: Got banana price, need orange price
  Action: get_fruit_price: orange
  Observation: $1.3

Turn 3:
  Thought: Have both prices, calculate total
  Action: calculate_total_price: banana: 2, orange: 3
  Observation: $6.30

Turn 4:
  Answer: The price of 2 bananas and 3 oranges is $6.30.
```

## 🛠️ Available Actions

The agent currently has access to:

1. **`get_fruit_price(fruit)`**: Returns the price of a specific fruit
2. **`calculate_total_price(fruits)`**: Calculates total price for multiple fruits

You can easily extend this by:
1. Adding new functions
2. Registering them in `known_actions` dictionary

## 🔍 Key Concepts

### Special Methods

- **`__init__`**: Called when creating an Agent instance
- **`__call__`**: Makes the Agent callable like a function

### Architecture

The agent follows the ReAct (Reasoning + Acting) pattern:

1. **Agent Class**: Handles conversation with the LLM via OpenAI API
2. **Action Functions**: Modular tools that the agent can call (e.g., `get_fruit_price`, `calculate_total_price`)
3. **Query Function**: Orchestrates the Thought → Action → Observation loop
4. **Regex Parsing**: Extracts actions and answers from LLM responses with flexible pattern matching

## 🤝 Contributing

Feel free to:
- Add new actions/tools
- Improve error handling
- Enhance the prompt
- Add new examples
- Improve documentation

## 📝 License

This project is provided as-is for educational purposes.

## 🙏 Acknowledgments

- Built using OpenAI's GPT models via OpenRouter
- Implements the ReAct (Reasoning + Acting) framework
- Inspired by the paper: "ReAct: Synergizing Reasoning and Acting in Language Models"

## 🔗 Resources

- [OpenRouter Documentation](https://openrouter.ai/docs)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Python `re` module](https://docs.python.org/3/library/re.html)
- [python-dotenv Documentation](https://pypi.org/project/python-dotenv/)

## ✍️ Author

**Pooja Pandit**  
Master's in Information Science (Machine Learning)  
The University of Arizona

[![GitHub](https://img.shields.io/badge/GitHub-panditpooja-black?logo=github)](https://github.com/panditpooja)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-pooja--pandit-blue?logo=linkedin)](https://www.linkedin.com/in/pooja-pandit-177978135/)

