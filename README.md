# P24 – Campus Event Discovery Chatbot (Phase I)

## Implemented Capabilities

### L1–L3 Conversation Workflow
- Developed a Streamlit-based chatbot interface for user interaction.
- Supports user input handling, response generation, session-based conversation display, and error management.
- Provides a conversational experience for discovering relevant campus events.

### L5 Memory Management
- Implemented persistent user memory using SQLite.
- Stores user-specific event category preferences and recent conversation history.
- Preferences are retained across application restarts, enabling personalized recommendations.

### L6 Semantic Retrieval
- Utilizes the `sentence-transformers/all-MiniLM-L6-v2` model to generate normalized sentence embeddings for event descriptions.
- Employs FAISS `IndexFlatIP` for efficient similarity search.
- Ranks events using cosine similarity (implemented through inner-product search on normalized embeddings).
- Returns the most relevant events based on user queries and stored preferences.

---

## Project Structure

```text
CampusEventChatbot/
│
├── app.py                  # Streamlit user interface and chatbot orchestration
├── retrieval.py            # MiniLM embedding generation and FAISS retrieval
├── memory.py               # SQLite-based preference and conversation storage
├── data/
│   └── events.csv          # Synthetic sample event dataset
├── tests/
│   └── test_memory.py      # Unit tests for persistence and user isolation
├── requirements.txt        # Project dependencies
└── memory.db               # Generated SQLite database (local only)
```

---

## Running the Application

**Recommended Python Version:** 3.10 or 3.11

### Create a Virtual Environment

```bash
python -m venv .venv
```

### Activate the Environment

**Windows PowerShell**

```bash
.venv\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch the Application

```bash
streamlit run app.py
```

**Note:** During the first execution, the MiniLM embedding model will be downloaded automatically. Internet access may be required for this initial download.

---

## Demonstration of Required Capabilities

### Memory Persistence Demonstration

1. In the sidebar, set the Demo User ID to:

```text
student-demo-01
```

2. Enter:

```text
I am interested in technology events.
```

3. Then ask:

```text
Recommend something for me.
```

4. Restart the Streamlit application.

5. Ask:

```text
What events match my interests?
```

6. Verify that:
   - The previously remembered interest is retained.
   - Relevant technology events are recommended.
   - Retrieved event IDs and similarity scores are displayed.

### User Isolation Demonstration

1. Change the Demo User ID to:

```text
student-demo-02
```

2. Ask for recommendations.

3. Verify that preferences from `student-demo-01` are not accessible, demonstrating user-level data isolation.

---

## Suggested Positive Test Scenarios

1. Technology and AI event search.
2. Career development and resume workshop search.
3. Sports and fitness event search.
4. Cultural, music, and entertainment event search.
5. Multi-turn recommendation using remembered user preferences.

---

## Suggested Negative / Edge Test Scenarios

### Out-of-Catalogue Query

```text
Find a deep-sea submarine event.
```

Expected Result:
- No matching event found.
- System responds gracefully.

### Ambiguous Request

```text
Tell me about something.
```

Expected Result:
- User receives clarification or general recommendations.

### Empty Input

Expected Result:
- Message is not submitted.
- Chat interface prevents empty requests.

---

## Running Automated Tests

Execute the included unit tests:

```bash
python -m unittest discover -s tests -v
```

The tests validate:
- SQLite persistence.
- User preference storage.
- User data isolation.
- Conversation history handling.

---

## Evidence and Submission Requirements

The provided dataset is synthetic demonstration data intended for academic evaluation.

For final submission, include:

1. System Architecture Diagram.
2. Component Architecture Diagram.
3. Five-row Use Case Table.
4. Technology Selection and Justification.
5. System Limitations.
6. Team Contribution Matrix (4 members).
7. Git Commit Evidence.
8. GitHub Repository URL.
9. Microsoft Stream Demonstration Video URL.
10. AI Usage Disclosure Statement.
11. Seven Executed Test Scenarios with:
    - Inputs
    - Outputs
    - Pass/Fail Results
    - Screenshots or Logs

Do not fabricate team contributions, test results, commit history, or video evidence.

---

## Current Limitations

- Event retrieval operates on a static CSV dataset and does not verify real-time event availability.
- User preference extraction uses a transparent keyword-based approach rather than machine-learned intent detection.
- Event recommendations rely on semantic similarity between user queries and event descriptions.
- Dataset entries, dates, venues, and event details are synthetic demonstration records.
- No external Large Language Model (LLM) is used; chatbot responses are generated from retrieved event records and stored user preferences.

---

## Technology Stack

| Component | Technology |
|------------|------------|
| User Interface | Streamlit |
| Embedding Model | all-MiniLM-L6-v2 |
| Retrieval Engine | FAISS |
| Database | SQLite |
| Programming Language | Python |
| Testing Framework | unittest |
| Dataset Format | CSV |

---

## Conclusion

The Campus Event Discovery Chatbot successfully implements the Phase I assignment requirements by combining conversational interaction, persistent user memory, and semantic event retrieval. The system demonstrates personalized event recommendations, user isolation, and efficient search capabilities using modern NLP and vector-search techniques while remaining lightweight and fully deployable on a local machine.
