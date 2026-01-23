# (I'll include the full updated README content below)

1| 
2| ## ✨ Features
3| - **Real-time on-screen guidance** with animated cursor
4| - **Dynamic pointers** for precise navigation
5| - **Voice commands** - speak your requests naturally
6| - **AI-powered command interpretation** using Google Gemini
7| - **PowerPoint automation** - works with Microsoft PowerPoint
8| - **Transparent floating UI** - stays out of your way
9| - **No need to switch** between tutorial videos and applications
10| - **Interactive learning experience** with visual feedback
11| 
12| ## 🚀 Getting Started
13| 
14| ### Prerequisites
15| - Python 3.8 or higher
16| - Microsoft PowerPoint installed
17| - Microphone (for voice commands)
18| - Windows OS (required for UI automation)
19| 
20| ### Installation
21| 
22| 1. **Clone this repository**
23|    ```bash
24|    git clone https://github.com/rishikesh-2k6/Hackathon-project.git
25|    cd Hackathon-project
26|    ```
27| 
28| 2. **Install dependencies**
29|    ```bash
30|    pip install -r requirements.txt
31|    ```
32| 
33| 3. **Set up environment variables** (optional)
34|    ```bash
35|    cp .env.example .env
36|    # Edit .env with your Google AI API key if needed
37|    ```
38| 
39|    Open the Python code (pro-3-main2.py) and add your own Google API key if you prefer to hardcode it. You can also set it in the `.env` file. You can get a free Google API key from Google AI Studio: https://studio.google.ai/
40| 
41| 4. **Run the application**
42|    ```bash
43|    python pro-3-main2.py
44|    ```
45| 
46| ## 🎯 How to Use
47| 
48| 1. **Launch the app** - A small robot icon will appear on your screen
49| 2. **Click the robot** to expand the interface
50| 3. **Open PowerPoint** in the background
51| 4. **Give commands** either by:
52|    - Typing in the text box (e.g., "change font", "add new slide")
53|    - Using voice commands (click the microphone button)
54| 5. **Watch the magic** - The app will guide you with animated pointers
55| 
56| ## 🎤 Voice Commands Examples
57| - "Change font"
58| - "Make it bold"
59| - "Add new slide"
60| - "Insert picture"
61| - "Start slideshow"
62| - "Add text box"
63| 
64| ## 🛠️ Technical Details
65| 
66| ### Built With
67| - **CustomTkinter** - Modern GUI framework
68| - **Google Gemini AI** - Natural language processing
69| - **Windows UI Automation** - PowerPoint integration
70| - **Speech Recognition** - Voice command processing
71| - **PIL/Pillow** - Image processing for UI elements
72| 
73| ### Architecture
74| - **Transparent overlay system** for visual guidance
75| - **Multi-threaded design** for responsive UI
76| - **AI-powered command mapping** with offline fallbacks
77| - **Ghost cursor animation** for precise pointing
78| 
79| ## 🤝 Contributing
80| 
81| We welcome contributions! Here's how to get started:
82| 
83| 1. **Fork the repository**
84| 2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
85| 3. **Make your changes** and commit (`git commit -m 'Add amazing feature'`)
86| 4. **Push to your branch** (`git push origin feature/amazing-feature`)
87| 5. **Open a Pull Request**
88| 
89| ### Development Setup
90| ```bash
91| # Clone your fork
92| git clone https://github.com/YOUR-USERNAME/Hackathon-project.git
93| 
94| # Create virtual environment (recommended)
95| python -m venv venv
96| source venv/bin/activate  # On Windows: venv\Scripts\activate
97| 
98| # Install dependencies
99| pip install -r requirements.txt
100| ```
101| 
102| ## 📁 Project Structure
103| ```
104| Hackathon-project/
105| ├── pro-3-main2.py          # Main application file
106| ├── requirements.txt        # Python dependencies
107| ├── README.md              # This file
108| ├── .env.example           # Environment variables template
109| ├── commands.json          # Command mappings
110| ├── robo_*.png            # Robot avatar images
111| ├── mic.png               # Microphone icon
112| ├── start_icon.png        # App launcher icon
113| └── logo.ico              # Application icon
114| ```
115| 
116| ## 🐛 Troubleshooting
117| 
118| **PowerPoint not detected?**
119| - Make sure PowerPoint is running and visible
120| - Try clicking on PowerPoint window first
121| 
122| **Voice recognition not working?**
123| - Check microphone permissions
124| - Ensure you have a stable internet connection
125| - Try typing commands instead
126| 
127| **App not responding?**
128| - Close and restart the application
129| - Check if all dependencies are installed correctly
130| 
131| ## 📄 License
132| ## License
133| 
134| [![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
135| 
136| Copyright 2025 Chippa Rishikesh, Akhil Sreevathsava Gundlapelli, and Navadeep Pantulwar
137| 
138| This project is licensed under the Apache License, Version 2.0. See the [LICENSE](./LICENSE) and [NOTICE](./NOTICE) files for full details.
139| 
140| SPDX-License-Identifier: Apache-2.0
141| 
142| ## 👥 Team
143| - **Rishikesh** - Project Lead & Developer
144| 
145| ---
146| *Built with ❤️ for making software learning more interactive and intuitive!*