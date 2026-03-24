# oaqjp-final-project-emb-ai

## Emotion Detector — IBM AI Application Development Capstone

This project is the final capstone for the **IBM Full Stack Software Developer Professional Certificate** course on Coursera. It implements an AI-powered emotion detection web application using the Watson NLP library.

## Project Description

The Emotion Detector application analyses text input and returns the emotional content detected by IBM Watson's Natural Language Processing (NLP) API. The application identifies five core emotions — anger, disgust, fear, joy, and sadness — and highlights the dominant emotion.

## Technologies Used

- Python 3.11
- Flask (web framework)
- IBM Watson NLP API
- Pytest (unit testing)
- Pylint (static code analysis)

## Project Structure

```
oaqjp-final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── templates/
│   └── index.html
├── server.py
├── test_emotion_detection.py
└── README.md
```

## Tasks Completed

- Task 1: Clone the project repository
- Task 2: Create an emotion detection application using the Watson NLP library
- Task 3: Format the output of the application
- Task 4: Package the application
- Task 5: Run Unit tests on your application
- Task 6: Web deployment of the application using Flask
- Task 7: Incorporate error handling
- Task 8: Run static code analysis (10/10 pylint score)

## Running the Application

```bash
python3 server.py
```

Then open your browser at `http://localhost:5000`

## Running Tests

```bash
python3 -m pytest test_emotion_detection.py -v
```

## Static Code Analysis

```bash
pylint server.py
```

Score: **10.00/10**
