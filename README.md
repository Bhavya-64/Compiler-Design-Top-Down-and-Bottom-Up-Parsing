🌍 Multilingual Neural Machine Translator

A powerful Neural Machine Translation (NMT) web application built using Streamlit, powered by Facebook’s NLLB-200 model, with integrated Emotion Analysis and Abbreviation Expansion.

🚀 Application Features

Translate text across 20+ global languages

Upload .txt and .docx documents

Automatic Abbreviation Expansion
(WHO → World Health Organization)

Emotion Detection (Anger, Joy, Sadness, etc.)

Emotion Probability Graph

Fast and interactive UI using Streamlit

🧠 Models Used
🌐 Translation Model

facebook/nllb-200-distilled-600M

Supports 200 languages

Transformer based sequence-to-sequence model

High quality multilingual translation

🎭 Emotion Detection Model

j-hartmann/emotion-english-distilroberta-base

Multi-class emotion classification

Detects emotions from translated text

🔠 Abbreviation Expansion

Before translation, abbreviations are automatically expanded.

Example

Input

WHO and UN are working together

Expanded Internally

World Health Organization and United Nations are working together

Then translated accurately.

📸 Output

(Add your screenshots here)

Example:

images/output1.png
images/output2.png
🌎 Supported Languages

English

Hindi

Tamil

Telugu

Marathi

Bengali

Gujarati

Kannada

Malayalam

Punjabi

Oriya

Assamese

French

German

Spanish

Arabic

Portuguese

Russian

Japanese

Chinese

🛠 Tech Stack

Python

Streamlit

HuggingFace Transformers

PyTorch

Matplotlib

NLLB-200

DistilRoBERTa

⚙ Installation

Clone the repository

git clone https://github.com/BharkaviPM/multilingual-translator.git
cd multilingual-translator

Install dependencies

pip install -r requirements.txt
▶ Run the Application
streamlit run app.py

Open in browser

http://localhost:8501
🔮 Future Improvements

Real-time translation streaming

Speech-to-text support

Text-to-speech output

Custom abbreviation learning

Deployment on Streamlit Cloud

