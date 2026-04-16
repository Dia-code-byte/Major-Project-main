# 🧠 AI Text Summarizer with Voice and PDF Export

A powerful and interactive desktop application built using Python and Tkinter that performs **text summarization using a transformer model (`t5-small`)**, supports **text-to-speech**, **voice input**, **PDF export**, and a **light/dark theme toggle**.

## 🚀 Features

- ✍️ **Manual Text Input**: Type or paste any content you want to summarize.
- 🎤 **Voice Input**: Speak to input text using your microphone.
- 🧠 **AI Summarization**: Uses HuggingFace's `t5-small` model to generate a concise summary.
- 🔊 **Text-to-Speech**: Converts the summary into speech.
- 📄 **Export to PDF**: Save the summary as a PDF file.
- 🌓 **Light/Dark Theme**: Toggle between light and dark modes.
- 🧹 **Clear**: Quickly clear input and output fields.

## 🧑‍💻 Technologies Used

- `Python 3.x`
- `Tkinter` – GUI Framework
- `transformers` – NLP library for text summarization
- `pyttsx3` – Offline text-to-speech conversion
- `speech_recognition` – Speech-to-text input
- `fpdf` – PDF file generation
- `threading` – Smooth GUI operation with background processes

## 📦 Installation

1. **Clone the repository**:
    ```bash
    git clone https://github.com/your-username/ai-text-summarizer.git
    cd ai-text-summarizer
    ```

2. **Install required libraries**:
    ```bash
    pip install transformers torch fpdf pyttsx3 SpeechRecognition
    ```

3. **Optional (for better TTS voice support on Linux)**:
    ```bash
    sudo apt-get install espeak
    ```

## ▶️ How to Run

```bash
python text_summarizer.py
