<p align="center">
 <img src="https://github.com/AbdulkarimMziya/AbdulkarimMziya/blob/main/images/banner.png" alt="My Banner" width="100%"/> 
</p>
 
**iOS & Full-Stack Developer | Software Engineer | C.S Graduate @ Thompson Rivers University**
---
 
### 📖 About Me
I'm a recent graduate of Thompson Rivers University specializing in **iOS development with SwiftUI & UIKit**, with strong experience in **mobile architecture, UI development, and networking**.
 
I also build the **backends my apps run on**: REST APIs in **Django REST Framework**, backed by **PostgreSQL**, containerized with **Docker**, and deployed to the cloud. My latest project, **Lexio**, is a SwiftUI app on top of its own API, built and tested end to end. I also enjoy building intelligent systems with **AI agents and automation workflows**.
 
Currently, I'm sharpening my **advanced iOS skills** while deepening my **backend skills**, and preparing for **junior iOS and full-stack developer roles** in Canada 🇨🇦.
 
---
 
### 🛠️ Tech Stack & Tools
![Static Badge](https://img.shields.io/badge/Swift-orange?logo=swift&logoColor=white)                            <!-- ios -->
![Static Badge](https://img.shields.io/badge/SwiftUI-orange?logo=swift&logoColor=white)
![Static Badge](https://img.shields.io/badge/UIKit-blue?logo=uikit&logoColor=white)
![Static Badge](https://img.shields.io/badge/Xcode-blue?logo=Xcode&logoColor=white)
![Static Badge](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)                           <!-- Android -->
![Static Badge](https://img.shields.io/badge/Kotlin-purple?logo=kotlin&logoColor=white)
![Static Badge](https://img.shields.io/badge/Android-green?logo=android&logoColor=white)
![Static Badge](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Static Badge](https://img.shields.io/badge/Android%20Studio-3DDC84?logo=androidstudio&logoColor=white)
 
![Static Badge](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)                                 <!-- Tools -->
![Static Badge](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![Static Badge](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![Static Badge](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Static Badge](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![Static Badge](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
 
![Static Badge](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)                           <!-- Backend -->
![Static Badge](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Static Badge](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Static Badge](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
 
---
### 🚀 Projects
 
<p align="center">
   <img src="https://github.com/AbdulkarimMziya/daily_word/blob/main/media/lexio-solve.gif?raw=true" alt="Lexio: solving today's word" width="150"/>
   <img src="https://github.com/AbdulkarimMziya/daily_word/blob/main/media/lexio-archive.gif?raw=true" alt="Lexio: the archive of past days" width="150" hspace="10"/>
   <img src="https://github.com/AbdulkarimMziya/daily_word/blob/main/media/lexio-stats.gif?raw=true" alt="Lexio: stats and streaks" width="150" hspace="20"/>
</p>
 
#### 🟩 Lexio - Daily Word Game
An ad-free daily word game for iPhone: one five-letter word a day, six tries, and every past day still playable. A native SwiftUI app on top of a Django REST API I deployed and secured.
 
**Key Features:**
- **Daily Puzzle** - A new word at local midnight, scored with Wordle's rules, including duplicate letters
- **Archive** - Every past day back to puzzle No. 0, grouped by month, with All / Unplayed / Solved filters
- **Stats & Streaks** - Win %, current and best streak, this week at a glance, and the guess distribution. Archive games never build or break a streak
 
**Additional Features:**
- **Offline-First** - Puzzles, the word list and every game are saved with SwiftData, and tomorrow's puzzle downloads ahead of time
- **Secured API** - API-key permission, rate limiting, and puzzles fetched once per day and stored in Postgres
- **Tested** - 100+ tests across Swift Testing and pytest, with a faked network and in-memory storage
 
**Tech:** SwiftUI · SwiftData · Swift 6 concurrency · Django REST Framework · PostgreSQL (Neon) · Docker · Render
 
🔗 [GitHub Repo](https://github.com/AbdulkarimMziya/daily_word)
 
---
 
<p align="center">
   <img src="https://github.com/AbdulkarimMziya/Recruit_Reach/blob/main/docs/demo.gif?raw=true" alt="RecruitReach CLI demo" width="600"/>
</p>
 
#### 🤝 RecruitReach - AI Recruiter Message Generator
A Django REST API and command-line tool that turns your resume and a job post into a short, personal LinkedIn message to the recruiter.
 
**Key Features:**
- **AI-Tailored Messages** - Gemini reads the resume and job post, picks the most relevant projects, and writes a connection note, InMail or follow-up
- **Length Checking** - Every reply is measured against LinkedIn's limits and retried once if it's too long
- **Paste-and-Go CLI** - Paste a job post straight from LinkedIn into the terminal and get the message back
 
**Additional Features:**
- **Agent-Ready** - `AGENTS.md` and a Claude Code skill let AI coding agents gather the details and call the CLI
- **Tested & CI** - 60 pytest tests with the AI faked, run on every push with GitHub Actions
- **Interactive API Docs** - Swagger UI with a file picker for trying the endpoint in the browser
 
**Tech:** Python · Django REST Framework · Google Gemini · pytest · GitHub Actions
 
🔗 [GitHub Repo](https://github.com/AbdulkarimMziya/Recruit_Reach)
 
---
 
#### 💪 DidWeights
iOS workout tracking app built with SwiftUI and SwiftData.
 
 
**Key Features:**
- **Active Workout Tracking** - Build a session on the fly by adding exercises and sets, logging weight/reps, and marking sets complete
- **Draft Persistence** - In-progress workouts autosave and restore automatically, so dismissing the sheet or force-quitting the app never loses progress
- **Workout Plans** - Create reusable templates (exercise names + set counts) and load them straight into an active session
 
**Additional Features:**
- **SwiftData-backed Storage** - Workouts and plans persist locally via SwiftData with external storage for encoded session data
  
🔗 [GitHub Repo](https://github.com/AbdulkarimMziya/DidWeights)
 
---
 
<p align="center">
   <img src="https://github.com/AbdulkarimMziya/AbdulkarimMziya/blob/main/images/tictactoe-demo1.gif" alt="TicTacToe Demo" width="150"/>
   <img src="https://github.com/AbdulkarimMziya/AbdulkarimMziya/blob/main/images/tictactoe-demo2.gif" alt="TicTacToe Demo" width="150" hspace="10"/> 
   <img src="https://github.com/AbdulkarimMziya/AbdulkarimMziya/blob/main/images/tictactoe-widget-demo.gif" alt="TicTacToe Demo" width="150" hspace="20"/> 
</p>
 
 
#### 🎮 Ultimate TicTacToe
 
iOS Tic Tac Toe game built with SwiftUI and UIKit.
 
**Key Features:**
- **Three AI Difficulty Levels** - Easy (random moves), Medium (basic heuristics), and Hard (strategic/positional play)
- **Dynamic Scoreboard** - Persists and tracks player vs opponent wins with a neon-themed UI
- **Home Screen Widget** – A real-time WidgetKit(small & medium) dashboard using App Groups to sync win/loss stats.
 
**Additional Features:**
- **Online Multiplayer** - Server-backed player vs player gameplay
- **Game Mode Selection** - Choose between Local, AI, or Online modes
 
🔗 [GitHub Repo](https://github.com/AbdulkarimMziya/TicTacToe)
 
---
 
 
<p align="center">
   <img src="https://github.com/AbdulkarimMziya/AbdulkarimMziya/blob/main/images/android_app.gif" alt="App demo" width="150" /> 
   <img src="https://github.com/AbdulkarimMziya/AbdulkarimMziya/blob/main/images/android_app2.gif" alt="App demo" width="150" hspace="10"/>
   <img src="https://github.com/AbdulkarimMziya/AbdulkarimMziya/blob/main/images/android_app3.gif" alt="App demo" width="150" hspace="20"/> 
</p>
 
 
#### 📱 Hire Horizon - Job Application Tracker
 
An app that helps you track and manage your job applications efficiently.
 
**Key Features:** 
- Add, edit, and delete job applications
- Track application status and deadlines
- Search and filter applications
- Data persistence with offline support
 
🔗 [GitHub Repo](https://github.com/AbdulkarimMziya/job_application_tracker)
 
---
#### 🤖 MCP-Powered VS Code AI Agent - Lecture Notes Automation
An AI agent that automatically converts PDFs into interactive lecture notes.
This project demonstrates **advanced prompt engineering, agent workflows, tool orchestration, and AI automation pipelines**.
 
**Key Features:** 
- Extract text, links, and images from PDFs
- AI-driven formatting into Jupyter Book content
- Automated publishing of notes
 
🔗 [Demo](https://tru-cs.github.io/COMP_4910/)
 
---
 
### 📫 Contact Me
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abdulkarim_Mziya-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abdulkarim-mziya)
[![Gmail](https://img.shields.io/badge/Gmail-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdulkarim.mziya@gmail.com)
 
