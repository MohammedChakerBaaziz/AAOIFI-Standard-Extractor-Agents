# AAOIFI-Standard-Extractor-Agents

This project provides an AI-powered system for analyzing Islamic finance transactions using a multi-agent approach to determine the appropriate AAOIFI Financial Accounting Standards (FAS) that apply to a given transaction.

## Overview

The system uses Google's Gemini AI to create multiple specialized agents that analyze transaction text from different perspectives:

- Standards Identifier Agent
- Deep Financial Analyzer
- Arabic Terminology Expert
- Standards Conflict Resolver
- Ambiguity Detector
- Practical Implementation Expert
- Shariah Intent Analyst

Each agent provides its own assessment, which is then combined to determine the most appropriate standard with confidence scores and detailed justifications.

## Prerequisites

- Python 3.7+
- Flask
- Google Generative AI API access (Gemini model)

## Setup

1. **Clone the repository**

```bash
git clone https://github.com/MohammedChakerBaaziz/AAOIFI-Standard-Extractor-Agents.git
cd AAOIFI-Standard-Extractor-Agents
```

2. **Create a virtual environment**

```bash
python -m venv venv

# Activate the virtual environment (Windows)
venv\Scripts\activate

# Activate the virtual environment (macOS/Linux)
source venv/bin/activate
```

3. **Install required packages**

```bash
pip install flask python-dotenv google-generativeai pandas numpy matplotlib
```

4. **Create an environment file**

Create a `.env` file in the root directory:

```bash
touch .env
```

5. **Add your Gemini API key to the .env file**

```
GEMINI_API_KEY=your_api_key_here
```

## Project Structure

- `app.py`: Flask API server that provides endpoints for analyzing transactions
- `analyzer.py`: Core logic for the multi-agent analyzer
- `standards.py`: Contains information about Islamic finance standards (imported by analyzer.py)

## Running the Application

1. **Start the Flask server**

```bash
python app.py
```

This will start the server on `http://127.0.0.1:5000` by default.

2. **API Endpoints**

- `POST /api/analyze`: Analyzes a transaction text
- `GET /api/health`: Health check endpoint

## Testing with Sample Transaction

You can test the API using tools like curl or Postman. Here's an example using curl:

```bash
curl -X POST http://127.0.0.1:5000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "transaction_name": "Construction Contract Financing",
    "text": "The bank entered into a construction contract with ABC Construction Company to build a commercial building according to agreed specifications. The bank will make progressive payments based on completion stages. Upon completion, the bank plans to lease the building to XYZ Corp for a period of 10 years with ownership transfer at the end through a nominal payment. The initial construction advance of $5M has been recorded, with subsequent payments to be made at 25%, 50%, 75%, and 100% completion stages. Profit will be recognized proportionally at each stage."
  }'
```

### Expected Response

The API will return a JSON response with the analysis results, including:

- Primary AAOIFI standard applicable
- Confidence score
- Consensus level among agents
- Detailed justification
- Applicable standards with weights
- Agent votes and confidence scores
- Any anomalies or ambiguities detected

Example response structure:

```json
{
  "transaction_name": "Construction Contract Financing",
  "primary_standard": "FAS 10",
  "confidence": 85.2,
  "consensus_level": 78.4,
  "applicable_standards": [
    {
      "standard": "FAS 10",
      "weight": 85,
      "reason": "Transaction involves construction contract with specifications and progressive payments"
    },
    {
      "standard": "FAS 32",
      "weight": 65,
      "reason": "Future lease arrangement planned after construction"
    }
  ],
  "agent_votes": {
    "FAS 10": 7.5,
    "FAS 32": 3.2
  },
  "standard_confidence": {
    "FAS 10": 87.5,
    "FAS 32": 72.0
  },
  "anomalies": [],
  "detailed_justification": "The transaction primarily falls under FAS 10 (Istisna'a) as it involves a construction contract with specifications and progressive payments based on completion stages..."
}
```

## Running Direct Analysis

If you want to run the analyzer directly without using the API, you can create a simple script:

```python
from analyzer import IslamicFinanceMultiAgentAnalyzer
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Get API key
GEMINI_API_KEY = os.getenv('GEMINI_API_KEY')
if not GEMINI_API_KEY:
    raise ValueError("GEMINI_API_KEY not found in .env file")

# Initialize analyzer
analyzer = IslamicFinanceMultiAgentAnalyzer(api_key=GEMINI_API_KEY)

# Define your test case
transaction_name = "Test Transaction"
transaction_text = """
The bank entered into a construction contract with ABC Construction Company 
to build a commercial building according to agreed specifications. The bank will 
make progressive payments based on completion stages. Upon completion, the bank 
plans to lease the building to XYZ Corp for a period of 10 years with ownership 
transfer at the end through a nominal payment. The initial construction advance 
of $5M has been recorded, with subsequent payments to be made at 25%, 50%, 75%, 
and 100% completion stages. Profit will be recognized proportionally at each stage.
"""

# Run analysis
result = analyzer.analyze_transaction(transaction_name, transaction_text)

# Print main results
print(f"Primary Standard: {result['primary_standard']}")
print(f"Confidence: {result['confidence']:.1f}%")
```

Save this as `test_analyzer.py` and run:

```bash
python test_analyzer.py
```

## Additional Files

- A `standards.py` file should be created in the same directory containing the `standards_info` and `standard_keywords` dictionaries used by the analyzer. This file is imported in the analyzer.py file.

Here's a minimal example of what standards.py might contain:

```python
# standards.py - Example schema (you'll need to provide complete information)

standards_info = {
    "FAS 4": {
        "name": "Musharaka Financing",
        "description": "Accounting for Musharaka financing transactions"
    },
    "FAS 7": {
        "name": "Salam and Parallel Salam",
        "description": "Accounting for Salam and Parallel Salam transactions"
    },
    "FAS 10": {
        "name": "Istisna'a and Parallel Istisna'a",
        "description": "Accounting for Istisna'a and Parallel Istisna'a transactions"
    },
    "FAS 28": {
        "name": "Murabaha and Other Deferred Payment Sales",
        "description": "Accounting for Murabaha and other deferred payment sales"
    },
    "FAS 32": {
        "name": "Ijarah and Ijarah Muntahia Bittamleek",
        "description": "Accounting for Ijarah and Ijarah Muntahia Bittamleek transactions"
    }
}

standard_keywords = {
    "FAS 4": ["musharaka", "partnership", "joint venture", "profit sharing", "loss sharing", "equity participation"],
    "FAS 7": ["salam", "advance payment", "future delivery", "parallel salam", "commodities"],
    "FAS 10": ["istisna", "construction", "manufacturing", "specifications", "progressive payments", "project financing"],
    "FAS 28": ["murabaha", "cost-plus", "deferred payment", "installment", "marked-up price", "commodity murabaha"],
    "FAS 32": ["ijarah", "lease", "rental", "hire", "usufruct", "transfer of ownership", "ijarah muntahia bittamleek"]
}
```

## Troubleshooting

1. **API Key Issues**
   - Ensure your Gemini API key is correctly set in the .env file
   - Verify you have access to the Gemini 2.0 Flash model

2. **Dependencies**
   - If you encounter import errors, verify all required packages are installed
   - Some dependencies might require specific versions, check the error message

3. **Error in API Response**
   - Check server logs for detailed error information
   - Ensure the transaction text provides sufficient details for analysis

4. **Visualization Issues**
   - For visualization functions to work correctly, make sure matplotlib is properly configured for your environment

## License

[Specify your license information here]

## Contact

[Your contact information or project repository details]