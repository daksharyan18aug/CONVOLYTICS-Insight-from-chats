CONVOLYTICS – Insights from Chats

CONVOLYTICS is an interactive chat analytics and data visualization platform built using Python and Streamlit. It transforms exported WhatsApp chat data into meaningful insights by analyzing communication patterns, user activity, and textual trends through an intuitive web-based dashboard.

The application allows users to upload WhatsApp chat files (.txt) and instantly explore statistics such as total messages, words, emojis, media usage, shared links, busiest users, and time-based activity trends. CONVOLYTICS converts raw, unstructured chat text into structured data and visually rich insights, making it easy to understand communication behavior at a glance.

 Key Features

Upload and analyze exported WhatsApp chat files

Message, word, media, and link statistics

User-wise and overall chat analysis

Daily and monthly activity timelines

Weekly activity heatmap (day vs hour)

Word cloud for most frequently used terms

Emoji usage and frequency analysis

Interactive Streamlit-based dashboard

 AI / Data Analytics Concepts Used

Text preprocessing and pattern recognition using Regular Expressions

Feature extraction from unstructured chat data

Frequency analysis using statistical methods

Basic NLP techniques (tokenization, stopword removal)

Behavioral pattern analysis through time-based visualizations

Note: The project focuses on data analytics and visualization and can be extended with AI models such as sentiment analysis, topic modeling, and clustering.

 Tech Stack

Python 3.13

Streamlit – Web application framework

Pandas – Data manipulation and analysis

Matplotlib & Seaborn – Data visualization

WordCloud – Text visualization

Regex – Chat parsing and preprocessing

URLExtract – Link detection

Emoji – Emoji frequency analysis

⚙️ How It Works

Export a WhatsApp chat as a .txt file (without media).

Upload the file to the CONVOLYTICS dashboard.

The system preprocesses and structures the chat data.

Analytical metrics and visual insights are generated dynamically.

Results are displayed through interactive charts and dashboards.

 Project Structure
CONVOLYTICS/
│
├── app.py              # Streamlit application
├── preprocessor.py     # Chat parsing and preprocessing
├── helper.py           # Analytics and visualization functions
├── stop_hinglish.txt   # Stopwords file
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation

 Use Cases

Analyzing group chat participation and engagement

Understanding communication habits over time

Academic projects on data analytics and NLP

Behavioral analysis of messaging platforms

 Limitations

Supports only WhatsApp exported text files

No built-in sentiment or emotion analysis

Performance may vary for very large chat files

Future Enhancements

Sentiment and emotion analysis

Topic modeling using NLP techniques

Comparative analysis between multiple chats

Export insights as PDF or Excel reports

Support for other platforms (Telegram, Discord)

Author

Daksh Aryan
B.Tech – Computer & Communication Engineering
Manipal University Jaipur
