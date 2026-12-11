<img align="right" src="https://github.com/user-attachments/assets/41de0edc-f0a3-474a-9156-d8b3d10d41ba" width="140" alt="Shah Rishabh badge logo"/>
<img align="left" src="https://github.com/user-attachments/assets/90c19f97-8b0b-4df1-96c4-a288d337503c" width="140" alt="Shah Rishabh badge logo"/>

<div align="center">

<h1>🤖 Smart Face Recognition<br/>Attendance System</h1>

<a href="https://github.com/shahrishabh1513-jsk/Smart-Face-Recognition-Attendance-System">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=22D3EE&center=true&vCenter=true&width=620&lines=AI-Based+Automated+Attendance+Management;Detect+%E2%86%92+Recognize+%E2%86%92+Record;Python+%7C+OpenCV+%7C+Face+Recognition" alt="Typing animation"/>
</a>

</div>

<br clear="all"/>

<p align="center">
  <img src="attendance_banner.png" width="100%" alt="Smart Face Recognition Attendance System banner"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-22D3EE?style=for-the-badge&logo=python&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-8B5CF6?style=for-the-badge&logo=opencv&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/Pandas-Data-EC4899?style=for-the-badge&logo=pandas&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/Google%20Colab-Notebook-F59E0B?style=for-the-badge&logo=googlecolab&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/Status-Completed-10B981?style=for-the-badge&labelColor=0F172A"/>
</p>

<p align="center">
  <a href="#-live-project-preview"><b>Live Preview</b></a> •
  <a href="#-key-features"><b>Features</b></a> •
  <a href="#-how-it-works"><b>How It Works</b></a> •
  <a href="#-how-to-run"><b>How to Run</b></a> •
  <a href="#-author"><b>Author</b></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:22D3EE,50:8B5CF6,100:EC4899&height=3&section=header" width="100%"/>

## 📌 Project Overview

**Smart Face Recognition Attendance System** is an AI-powered project that automates student attendance. It detects and recognizes registered students through a webcam and instantly records their **name, date, and time** into a CSV file, with no manual roll call needed.

The complete project runs inside a **Google Colab notebook**, so there is nothing to install on your own machine.

---

## 🎬 Live Project Preview

<p align="center">
  <a href="https://colab.research.google.com/github/shahrishabh1513-jsk/Smart-Face-Recognition-Attendance-System/blob/main/Smart_Face_Recognition_Attendance_System.ipynb">
    <img src="https://img.shields.io/badge/▶%20LAUNCH%20LIVE%20DEMO-Open%20in%20Google%20Colab-F59E0B?style=for-the-badge&logo=googlecolab&logoColor=white&labelColor=0F172A"/>
  </a>
  &nbsp;
  <a href="Smart_Face_Recognition_Attendance_System.ipynb">
    <img src="https://img.shields.io/badge/VIEW-Project%20Notebook-8B5CF6?style=for-the-badge&logo=jupyter&logoColor=white&labelColor=0F172A"/>
  </a>
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/shahrishabh1513-jsk/Smart-Face-Recognition-Attendance-System/blob/main/Smart_Face_Recognition_Attendance_System.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/>
  </a>
</p>

> 💡 Click **Launch Live Demo**, run the cells in order, upload your student images, allow webcam access, and watch attendance get marked in real time.

<!-- Add your screenshots to the screenshots/ folder, then uncomment below -->
<!--
<p align="center">
  <img src="screenshots/recognition.png" width="48%" alt="Live face recognition"/>
  <img src="screenshots/attendance_report.png" width="48%" alt="Attendance report"/>
</p>
-->

---

## ✨ Key Features

| | Feature | Description |
|---|---|---|
| 🧠 | **Face Detection & Recognition** | Identifies registered students from a live webcam feed |
| 📝 | **Automatic Attendance** | Marks attendance with no manual entry |
| ⏱️ | **Real-Time Logging** | Records the exact date and time of each entry |
| 🚫 | **Duplicate Prevention** | A student is marked only once per session |
| 📊 | **CSV Reports** | Clean, structured attendance records |
| 🌐 | **Browser Webcam** | Uses JavaScript to access the camera inside Colab |
| ⬇️ | **Downloadable Records** | Export the final report in one click |

---

## 🔄 How It Works

```mermaid
flowchart LR
    A([📸 Upload Student Images]) --> B[🧬 Generate Face Encodings]
    B --> C[📄 Initialize Attendance CSV]
    C --> D[🎥 Live Webcam Capture]
    D --> E{👤 Face Matched?}
    E -- Yes --> F[✅ Mark Attendance<br/>Name + Date + Time]
    E -- No --> D
    F --> G([⬇️ Download CSV Report])

    style A fill:#22D3EE,stroke:#0F172A,color:#0F172A
    style B fill:#8B5CF6,stroke:#0F172A,color:#fff
    style C fill:#8B5CF6,stroke:#0F172A,color:#fff
    style D fill:#EC4899,stroke:#0F172A,color:#fff
    style E fill:#F59E0B,stroke:#0F172A,color:#0F172A
    style F fill:#10B981,stroke:#0F172A,color:#fff
    style G fill:#22D3EE,stroke:#0F172A,color:#0F172A
```

### 📓 Notebook Walkthrough

| Step | Notebook Section |
|:---:|---|
| `01` | Install Required Libraries |
| `02` | Upload Student Face Images |
| `03` | Import Libraries and Load Images |
| `04` | Generate Face Encodings |
| `05` | Initialize Attendance CSV |
| `06` | Live Webcam Face Recognition |
| `07` | Display and Download Attendance Report |

### 📋 Sample Attendance Output

| Name | Date | Time |
|---|---|---|
| Student One | 2026-12-11 | 09:02:14 |
| Student Two | 2026-12-11 | 09:03:41 |
| Student Three | 2026-12-11 | 09:05:07 |

---

## 🛠️ Technologies Used

<p align="center">
  <img src="https://img.shields.io/badge/Python-22D3EE?style=flat-square&logo=python&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/OpenCV-8B5CF6?style=flat-square&logo=opencv&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/NumPy-EC4899?style=flat-square&logo=numpy&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/Pandas-F59E0B?style=flat-square&logo=pandas&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/JavaScript-10B981?style=flat-square&logo=javascript&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/Google%20Colab-22D3EE?style=flat-square&logo=googlecolab&logoColor=white&labelColor=0F172A"/>
  <img src="https://img.shields.io/badge/CSV-8B5CF6?style=flat-square&logo=files&logoColor=white&labelColor=0F172A"/>
</p>

| Technology | Purpose |
|---|---|
| **Python** | Core programming language |
| **OpenCV** | Image processing |
| **Face Recognition** | Face matching and encoding |
| **NumPy** | Numerical processing |
| **Pandas** | Attendance management |
| **JavaScript** | Browser webcam access |
| **Google Colab** | Development environment |
| **CSV** | Data storage |

---

## 📂 Project Structure

```text
Smart-Face-Recognition-Attendance-System/
│
├── 📓 Smart_Face_Recognition_Attendance_System.ipynb
├── 🖼️ attendance_banner.png
├── 📄 Attendance_Template.csv
├── 📸 screenshots/
├── 🚫 .gitignore
└── 📘 README.md
```

---

## ⚙️ How to Run

1. 🚀 Click the **Open in Colab** badge above.
2. ▶️ Run the notebook cells **in sequence**.
3. 📦 Upload your private **student images ZIP** file.
4. 🎥 Allow **browser webcam access** when prompted.
5. 🧑‍🎓 Start face recognition and let students face the camera.
6. ⬇️ View and **download the attendance CSV** report.

---

## 🔐 Privacy Note

> ⚠️ Student face photographs and real attendance records are **biometric and personal data**. Do **not** upload them to a public repository. Use only authorized images and keep all data private.

---

## 🔮 Future Enhancements

- [ ] 🖥️ Admin Dashboard
- [ ] 📝 Student Registration Module
- [ ] 🗄️ Database Integration
- [ ] 📈 Monthly Attendance Analytics
- [ ] 📑 Excel and PDF Reports
- [ ] 🎯 Improved Recognition Accuracy
- [ ] 🛡️ Liveness Detection (anti-spoofing)

---

## 👨‍💻 Author

<p align="center">
  <b>Rishabh Shah</b><br/>
  <i>Information Technology Student | Python Developer</i>
</p>

<p align="center">
  <a href="https://github.com/shahrishabh1513-jsk">
    <img src="https://img.shields.io/badge/GitHub-shahrishabh1513--jsk-8B5CF6?style=for-the-badge&logo=github&logoColor=white&labelColor=0F172A"/>
  </a>
  <a href="https://rishabh-shah-portfolio.netlify.app/">
    <img src="https://img.shields.io/badge/Portfolio-Visit%20Website-22D3EE?style=for-the-badge&logo=netlify&logoColor=white&labelColor=0F172A"/>
  </a>
</p>

<p align="center">
  ⭐ If you found this project useful, please give it a <b>star</b>! ⭐
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22D3EE,50:8B5CF6,100:EC4899&height=110&section=footer&text=Made%20with%20%E2%9D%A4%EF%B8%8F%20using%20Python%20%26%20OpenCV&fontColor=ffffff&fontSize=18&fontAlignY=70" width="100%"/>
