# 🐱 Lumi – AI Chatbot with NLP, Speech, and GUI

Lumi is an **AI-powered desktop chatbot** that interacts with users through **text and voice**, using **Natural Language Processing (NLP)** for intent matching. It provides both **text-to-speech (TTS)** and **speech recognition** capabilities within a **Tkinter-based graphical interface**. Lumi learns from a predefined intents dataset and responds intelligently to user queries.

---

## 🚀 Features

### 💬 Intelligent Text Chat

* Uses **NLTK** lemmatization and tokenization to understand user inputs.
* Implements **bag-of-words vectorization** via `CountVectorizer` to match user intent.
* Chooses the most relevant response using **cosine similarity**.

### 🎙️ Speech Recognition

* Converts **voice input to text** using the `speech_recognition` library and Google’s API.
* Integrates seamlessly with the chat interface — you can *speak* instead of typing!

### 🔊 Text-to-Speech

* Uses `pyttsx3` for **offline TTS**, reading Lumi’s responses aloud in real time.
* Runs speech in a **separate thread** to avoid freezing the GUI.

### 🖥️ Tkinter GUI

* Clean and responsive chat window.
* Includes **dark/light mode toggle**, **refresh button**, and **voice input button**.
* Scrollable conversation area with auto-updating message display.

### ⚙️ Intent Matching

* Uses a custom JSON file (`AI_ML_Enhanced_Advanced_Chatbot.json`) containing **patterns** and **responses** for each intent.
* Automatically selects a random response within the matched intent for natural variation.

---

## 🧠 Tools and Libraries Used

| Category           | Tools/Libraries                                             |
| ------------------ | ----------------------------------------------------------- |
| **NLP**            | NLTK, scikit-learn (`CountVectorizer`, `cosine_similarity`) |
| **Speech & Voice** | pyttsx3 (TTS), speech_recognition (STT)                     |
| **GUI**            | Tkinter, Pillow (for background images)                     |
| **Core**           | NumPy, threading, JSON, random                              |

---

## 🧩 Project Structure

```
Lumi_AI_Chatbot/
│
├── AI_ML_Enhanced_Advanced_Chatbot.json     # Intents and responses
├── chatbot.py                               # Main application script
└── README.md                                # Project documentation
```

---

## ⚙️ How It Works

1. **User Input**

   * The user types or speaks a message.
   * Voice input is converted to text via the microphone.

2. **Text Preprocessing**

   * The message is tokenized and lemmatized using NLTK.
   * Transformed into a vector using `CountVectorizer`.

3. **Intent Matching**

   * The input vector is compared with all known patterns using **cosine similarity**.
   * If similarity < 0.3, Lumi gives a fallback ("I'm not sure how to respond").
   * Otherwise, it returns a relevant response from the matched intent.

4. **Response Output**

   * Response is shown in the GUI and spoken aloud using **pyttsx3**.

5. **UI Updates**

   * The chat log auto-scrolls, and messages are displayed in a human-like dialogue format.

---

## 🛠️ Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/Lumi-AI-Chatbot.git
   cd Lumi-AI-Chatbot
   ```

2. **Install dependencies**

   ```bash
   pip install nltk scikit-learn pyttsx3 SpeechRecognition pillow
   ```

3. **Download NLTK data**

   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('wordnet')
   ```

4. **Run the chatbot**

   ```bash
   python chatbot.py
   ```

---

## 🧩 Example Conversation

```
You: hi
Lumi: Hello! How can I help you today?

You: what can you do?
Lumi: I can chat with you, understand your intents, and even listen or talk!
```

---

## 🌙 Dark Mode

Click the **"Dark Mode"** button to toggle between light and dark themes dynamically.

---

## 🎧 Voice Commands

Press the **🔊 button** to activate listening mode. Speak naturally — Lumi will transcribe your voice and respond aloud.

---

## 💡 Future Improvements

* Add **context-based responses** and **memory** between turns.
* Integrate **transformer-based NLP models** (like BERT or GPT).
* Support **multilingual interaction**.
* Enhance **UI with animations or chat bubbles**.
* Add **database or log file** to store conversation history.

---

## 👤 Author

**Developed by:** Dhanush P   
**Project Name:** Lumi – AI Chatbot (Intent Matching + Speech + GUI)

---

## 🏁 Summary

Lumi blends NLP, AI, and interactive UI design to create a friendly and efficient desktop chatbot.
It’s ideal for learning **intent-based AI**, **voice-enabled chat interfaces**, and **real-time GUI development** in Python.

---

> 🐱 *"Lumi listens, learns, and speaks — your personal AI companion for smart conversations."*
