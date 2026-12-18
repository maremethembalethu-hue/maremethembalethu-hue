<div align="center">

<h1>Thembalethu Mareme</h1>

<p>
 Problem Solver<br>
  Building practical applications and intelligent systems<br>
  <b>Software Engineering · AI &amp; Machine Learning · Cybersecurity · Algorithms</b>
</p>

</div>

---

<h2 align="center">Featured Projects</h2>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/maremethembalethu-hue/CareerPath">CareerPath SA: Career Guidance Web Application</a></h3>
      <i>A free, privacy-first, mobile-friendly web app for South African learners in Grades 9 to 12</i><br><br>
      A full-stack web application that helps learners make informed decisions about their subjects, education and future careers. Learners take an interest-based quiz, explore careers, and see the subjects and bursaries linked to each one, with no account needed and no personal data stored.
      <br><br>
      <a href="https://github.com/maremethembalethu-hue/CareerPath">
        <img src="https://github.com/maremethembalethu-hue/CareerPath/raw/main/docs/screenshots/home-desktop.png" alt="CareerPath SA home page" width="100%">
      </a>
    </td>
  </tr>
  <tr>
    <td width="30%"><b>Tech stack</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
      <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
      <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router">
      <img src="https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21">
      <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
      <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring Data JPA">
      <img src="https://img.shields.io/badge/ModelMapper-4A4A4A?style=for-the-badge" alt="ModelMapper">
      <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose">
      <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx">
    </td>
  </tr>
  <tr>
    <td><b>What it does</b></td>
    <td>
      • <b>Learn:</b> short lessons on choosing Grade 10 subjects, the APS, interest types and bursaries, each with a self-check<br>
      • <b>Discover:</b> a five-step quiz based on the RIASEC interest model that suggests careers and explains why<br>
      • <b>Career pages:</b> suggested subjects for Grades 10 to 12 and the bursaries listed for each career's field<br>
      • <b>Directories:</b> searchable careers, institutions, qualifications and bursaries
    </td>
  </tr>
  <tr>
    <td><b>How it works</b></td>
    <td>
      • React front end talks to a Spring Boot REST API through an Nginx reverse proxy<br>
      • API reads public data from PostgreSQL and stores nothing about learners<br>
      • CSV data is imported at start-up, and restarts are safe because populated tables are skipped<br>
      • Quiz is scored in the browser, so learner answers never leave the device
    </td>
  </tr>
  <tr>
    <td><b>Engineering</b></td>
    <td>
      • Layered back end: controllers, services, repositories and a CSV importer<br>
      • REST endpoints for careers, institutions, qualifications and bursaries, plus a career pathway endpoint<br>
      • Fully containerised with Docker Compose and started with one command<br>
      • Low-data design with no external fonts or images, built for small phone screens
    </td>
  </tr>
</table>

<br>


<table>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/maremethembalethu-hue/reaf-5g-prototype">REAF-5G: Real-time Edge Forensic Intrusion Detection for 5G IoT</a></h3>
      <i>BSc (Hons) research project, University of Pretoria</i><br><br>
      A forensic-readiness intrusion detection system for 5G edge networks. Labelled attack and benign IoT traffic is replayed through a containerised 5G core, captured at the edge node, and classified in real time by machine learning. When an attack is detected, evidence is collected and stored in a tamper-evident log.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>Tech stack</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
      <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose">
      <img src="https://img.shields.io/badge/Open5GS-1F6FEB?style=for-the-badge" alt="Open5GS">
      <img src="https://img.shields.io/badge/UERANSIM-5C2D91?style=for-the-badge" alt="UERANSIM">
      <img src="https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge" alt="XGBoost">
      <img src="https://img.shields.io/badge/Decision_Trees-2E7D32?style=for-the-badge" alt="Decision Trees">
      <img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX">
      <img src="https://img.shields.io/badge/Shell_Scripting-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Shell scripting">
    </td>
  </tr>
  <tr>
    <td><b>Dataset</b></td>
    <td>CICIoT2023 (39-feature schema)</td>
  </tr>
  <tr>
    <td><b>How it works</b></td>
    <td>
      • Simulated 5G core, gNB and UE tunnel traffic through a UPF<br>
      • 3-stage classifier: benign vs attack, then 6 attack families, then DDoS vs DoS<br>
      • Two model tiers (Heavy and Lite) chosen automatically from available CPU and RAM<br>
      • Dual-window live classification (10- and 100-packet windows)
    </td>
  </tr>
  <tr>
    <td><b>Forensics</b></td>
    <td>
      • Automatic packet capture, memory snapshot and process list on every detection<br>
      • SHA-256 hash-chained chain-of-custody log with an independent integrity checker<br>
      • Incident reports structured to ISO/IEC 27043
    </td>
  </tr>
  <tr>
    <td><b>Extras</b></td>
    <td>Live web dashboard showing detections, accuracy, and CPU/RAM · one-command start and stop scripts · automatic post-run evaluation</td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/maremethembalethu-hue/AI-Detector">Insider Threat Detection System</a></h3>
      <i>Behavioural anomaly detection using Random Forest and Isolation Forest</i><br><br>
      A Flask web app that analyses an employee's behavioural record and returns a verdict (normal or anomaly), a risk level, and a plain-English summary that a non-technical security manager can act on.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>Tech stack</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
      <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
      <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
      <img src="https://img.shields.io/badge/imbalanced--learn-2E7D32?style=for-the-badge" alt="imbalanced-learn">
      <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
      <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
    </td>
  </tr>
  <tr>
    <td><b>Models</b></td>
    <td>
      • <b>Random Forest</b> (100 trees, supervised) classifies records from labelled data<br>
      • <b>Isolation Forest</b> (200 trees, unsupervised) detects novel anomalies, trained on normal behaviour only<br>
      • Both core algorithms implemented from scratch in Python and NumPy
    </td>
  </tr>
  <tr>
    <td><b>Dataset</b></td>
    <td>Kaggle Insider Threat Dataset for Corporate Environments (highly imbalanced, about 5% malicious), expanded to 112 features after encoding</td>
  </tr>
  <tr>
    <td><b>Output</b></td>
    <td>
      • HIGH / MEDIUM / LOW risk level and a weighted risk score<br>
      • Confidence from each model<br>
      • Breakdown across 8 behavioural categories (printing, USB usage, access times, privilege, and more)<br>
      • Recommended action written in plain English
    </td>
  </tr>
  <tr>
    <td><b>Quality</b></td>
    <td>Automated test script with a balanced sample, confusion matrix and performance report</td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/maremethembalethu-hue/IDC-Detection-using-CNN">IDC Detection using CNN</a></h3>
      <i>Deep learning for breast cancer image analysis</i><br><br>
      A Convolutional Neural Network that automatically detects Invasive Ductal Carcinoma (IDC) in breast histopathology image patches.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>Tech stack</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Jupyter_Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook">
      <img src="https://img.shields.io/badge/Deep_Learning-CNN-8E24AA?style=for-the-badge" alt="Deep Learning CNN">
    </td>
  </tr>
  <tr>
    <td><b>Focus</b></td>
    <td>Medical image classification, deep learning for healthcare</td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/maremethembalethu-hue/Genetic-Programming">Genetic Programming for Electricity Load Prediction</a></h3>
      <i>Evolving mathematical models in Java</i><br><br>
      Implements Genetic Programming (GP) and Structural-Based Genetic Programming (SBGP) that evolve mathematical expression trees to predict future electricity load from past readings.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>Tech stack</b></td>
    <td>
      <img src="https://img.shields.io/badge/Java_11+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11+">
      <img src="https://img.shields.io/badge/Makefile-A42E2B?style=for-the-badge&logo=gnu&logoColor=white" alt="Makefile">
      <img src="https://img.shields.io/badge/Batch_Scripting-4D4D4D?style=for-the-badge" alt="Batch scripting">
    </td>
  </tr>
  <tr>
    <td><b>Dataset</b></td>
    <td>UK residential electricity consumption, 2014 to 2020, at 15-minute intervals</td>
  </tr>
  <tr>
    <td><b>How it works</b></td>
    <td>
      • Symbolic regression, with fitness measured by Mean Absolute Error (MAE)<br>
      • Configurable population size, tree depth, generations, crossover, mutation and tournament selection<br>
      • Dataset-size control for fast testing or full runs
    </td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/maremethembalethu-hue/AI-Based-Contextual-Chatbot">AI-Based Contextual Chatbot</a></h3>
      <i>A chatbot that understands meaning, not just keywords</i><br><br>
      A deep learning chatbot that classifies the intent of a sentence instead of waiting for an exact keyword, and remembers context so it can handle follow-up replies.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>Tech stack</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
      <img src="https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON">
    </td>
  </tr>
  <tr>
    <td><b>How it works</b></td>
    <td>
      • Tokenisation, vocabulary, then bag-of-words vectors<br>
      • Neural network (hidden ReLU layer and softmax output) with forward pass and gradient training written by hand<br>
      • Confidence threshold for intent selection<br>
      • Per-user context memory for follow-up questions
    </td>
  </tr>
</table>

<br>

<div align="center">
  <sub>Every project above is open source on this profile. Click a title to see the code and setup guide.</sub>
</div>
