<div align="center">

<img src="ChatGPT Image Mar 17, 2026, 11_56_37p.png" width="100%">

<br>

<h1>Hi 👋, I'm Lokesh Jayanth 🇮🇳</h1>
<h3>A passionate Data Science Student</h3>

</div>
<p align="center">
Passionate about building intelligent systems 🤖 and solving real-world problems using AI, Machine Learning, and Data Science. I love turning ideas into impactful applications 🚀  

</p>

<p align="center"> 
 <img src="https://komarev.com/ghpvc/?username=LokeshJayanth&label=Profile%20views&color=0e75b6&style=flat" /> 
</p>

---

<!-- 🔥 Tech Stack Icons -->
<div align="center">
  <img src="https://techstack-generator.vercel.app/python-icon.svg" width="50"/>
  <img src="https://techstack-generator.vercel.app/java-icon.svg" width="50"/>
  <img src="https://techstack-generator.vercel.app/js-icon.svg" width="50"/>
  <img src="https://techstack-generator.vercel.app/mysql-icon.svg" width="50"/>
  <img src="https://techstack-generator.vercel.app/react-icon.svg" width="50"/>
</div>

<br>

<div align="center">
  <img src="https://techstack-generator.vercel.app/docker-icon.svg" width="50"/>
  <img src="https://techstack-generator.vercel.app/github-icon.svg" width="50"/>
</div>

---
<img align="right" width="350" src="https://user-images.githubusercontent.com/74038190/229223263-cf2e4b07-2615-4f87-9c38-e37600f8381a.gif">

### 👨‍💻 About Me

- 🔭 I’m currently open to a new job  
- 🌱 I’m currently learning **Docker**  
- 👨‍💻 All of my projects are available at [My GitHub](https://github.com/LokeshJayanth)  
- 💬 Ask me about **Python, AI, Machine Learning**  
- 📫 How to reach me **lokeshjayanth1403@gmail.com**  
- ⚡ Fun fact: **I love building AI systems 😄**

---
<table> <tr> <td width="33%" align="center"><img src="https://images.weserv.nl/?url=media.giphy.com/media/l41lFw057lAJQMwg0/giphy.gif&w=320&h=180&fit=cover&n=-1" width="100%" alt="EyeGuardian AI"></td> <td width="33%" align="center"><img src="https://images.weserv.nl/?url=media.giphy.com/media/26tn33aiTi1jkl6H6/giphy.gif&w=320&h=180&fit=cover&n=-1" width="100%" alt="GlowGuard"></td> <td width="33%" align="center"><img src="https://images.weserv.nl/?url=media.giphy.com/media/3o7aCTfyhYawdOXcFW/giphy.gif&w=320&h=180&fit=cover&n=-1" width="100%" alt="Tri-Biometrix"></td> </tr> <tr> <td align="center"><h3>🔥 EyeGuardian AI</h3><b>Emergency Detection System</b></td> <td align="center"><h3>❤️ GlowGuard</h3><b>AI Skincare Analysis</b></td> <td align="center"><h3>🔐 Tri-Biometrix</h3><b>Biometric Security System</b></td> </tr> <tr> <td align="center" valign="top">AI system using YOLOv8, Flask, and Firebase to detect fire, smoke, and emergencies with real-time alerts.</td> <td align="center" valign="top">Computer vision system using ML + environmental data to analyze skin and give recommendations.</td> <td align="center" valign="top">AI-powered system combining Face, Voice, and Gesture authentication using CNN, MediaPipe, and real-time verification.</td> </tr> <tr> <td align="center"> <img src="https://img.shields.io/badge/YOLOv8-blue"> <img src="https://img.shields.io/badge/Flask-black"> <img src="https://img.shields.io/badge/Firebase-orange"> </td> <td align="center"> <img src="https://img.shields.io/badge/CNN-green"> <img src="https://img.shields.io/badge/TensorFlow-orange"> <img src="https://img.shields.io/badge/Streamlit-red"> </td> <td align="center"> <img src="https://img.shields.io/badge/CNN-blue"> <img src="https://img.shields.io/badge/MediaPipe-yellow"> <img src="https://img.shields.io/badge/OpenCV-green"> </td> </tr> <tr> <td align="center"><a href="https://github.com/LokeshJayanth"><img src="https://img.shields.io/badge/View%20Code-181717?style=for-the-badge&logo=github"></a></td> <td align="center"><a href="https://github.com/LokeshJayanth"><img src="https://img.shields.io/badge/View%20Code-181717?style=for-the-badge&logo=github"></a></td> <td align="center"><a href="https://github.com/LokeshJayanth"><img src="https://img.shields.io/badge/View%20Code-181717?style=for-the-badge&logo=github"></a></td> </tr> </table>

# 🧠 Languages and Tools

### 🔹 Backend
<p>
<img src="https://skillicons.dev/icons?i=python,java,nodejs,flask" />
</p>

### 🔹 Frontend
<p>
<img src="https://skillicons.dev/icons?i=html,css,js,react,tailwind" />
</p>

### 🔹 Database
<p>
<img src="https://skillicons.dev/icons?i=mysql,mongodb" />
</p>

### 🔹 Cloud Servers
<p>
<img src="https://skillicons.dev/icons?i=firebase,aws" />
</p>

### 🔹 Tools
<p>
<img src="https://skillicons.dev/icons?i=git,github,docker,vscode,linux" />
</p>

---

### 📊 GitHub Profile Summary

name: Profile graphics

on:
  schedule:
    - cron: "0 0 * * *"   # daily, 5:30 AM IST
  workflow_dispatch:       # lets you run it by hand

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: 3D contribution graph
        uses: yoshi389111/github-profile-3d-contrib@latest
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: ${{ github.repository_owner }}

      - name: Contribution snake
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: dist/snake.svg?palette=github-dark

      - name: Collect files
        run: cp profile-3d-contrib/profile-night-rainbow.svg dist/

      - name: Publish to the output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

### 🌐 Connect with me

<p align="center">

<a href="https://www.linkedin.com/in/lokeshjayanth03/" target="_blank">
<img src="https://skillicons.dev/icons?i=linkedin" width="50"/>
</a>

<a href="mailto:lokeshjayanth1403@gmail.com">
<img src="https://skillicons.dev/icons?i=gmail" width="50"/>
</a>

<a href="https://instagram.com/YOUR_INSTAGRAM" target="_blank">
<img src="https://skillicons.dev/icons?i=instagram" width="50"/>
</a>

<a href="https://facebook.com/YOUR_FACEBOOK" target="_blank">
<img src="https://skillicons.dev/icons?i=facebook" width="50"/>
</a>

</p>

---

### ⚡ Fun Fact
😄 I love building AI systems that actually help people!

🎯 Actively seeking internship opportunities to apply my skills in real-world Data Science and AI projects.

---

<p align="center">🔥 Designed & Built by Lokesh Jayanth</p>



