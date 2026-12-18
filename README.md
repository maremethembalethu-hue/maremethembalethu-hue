<div align="center">

<h1>Thembalethu Mareme</h1>

<p>
  Software Developer · Problem Solver<br>
  Building practical applications and intelligent systems<br>
  <b>Software Engineering · AI & Machine Learning · Cybersecurity · Algorithms</b>
</p>

</div>

<br>

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
</div>

<br>

---

<h2 align="center">📂 Featured Projects</h2>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3>🛰️ <a href="https://github.com/maremethembalethu-hue/reaf-5g-prototype">REAF-5G: Real-time Edge Forensic Intrusion Detection for 5G IoT</a></h3>
      <i>My BSc (Hons) research project at the University of Pretoria</i><br><br>
      A forensic-readiness intrusion detection system for 5G edge networks. Labelled attack and benign IoT traffic is replayed through a containerised 5G core, captured at the edge node, and classified in real time by machine learning. When an attack is detected, evidence is collected and stored in a tamper-evident log.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>🧰 Tech stack</b></td>
    <td>Python · Docker &amp; Docker Compose · Open5GS · UERANSIM · XGBoost · Decision Trees · ONNX · Shell scripting</td>
  </tr>
  <tr>
    <td><b>🎯 Dataset</b></td>
    <td>CICIoT2023 (39-feature schema)</td>
  </tr>
  <tr>
    <td><b>⚙️ How it works</b></td>
    <td>
      • Simulated 5G core, gNB and UE tunnel traffic through a UPF<br>
      • 3-stage classifier: benign vs attack → 6 attack families → DDoS vs DoS<br>
      • Two model tiers (Heavy and Lite) chosen automatically from available CPU and RAM<br>
      • Dual-window live classification (10- and 100-packet windows)
    </td>
  </tr>
  <tr>
    <td><b>🔐 Forensics</b></td>
    <td>
      • Automatic packet capture, memory snapshot and process list on every detection<br>
      • SHA-256 hash-chained chain-of-custody log with an independent integrity checker<br>
      • Incident reports structured to ISO/IEC 27043
    </td>
  </tr>
  <tr>
    <td><b>📊 Extras</b></td>
    <td>Live web dashboard showing detections, accuracy, and CPU/RAM · one-command start and stop scripts · automatic post-run evaluation</td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3>🕵️ <a href="https://github.com/maremethembalethu-hue/AI-Detector">Insider Threat Detection System</a></h3>
      <i>Behavioural anomaly detection using Random Forest and Isolation Forest</i><br><br>
      A Flask web app that analyses an employee's behavioural record and returns a verdict (normal or anomaly), a risk level, and a plain-English summary that a non-technical security manager can act on.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>🧰 Tech stack</b></td>
    <td>Python · Flask · NumPy · pandas · scikit-learn · imbalanced-learn · HTML/CSS</td>
  </tr>
  <tr>
    <td><b>🤖 Models</b></td>
    <td>
      • <b>Random Forest</b> (100 trees, supervised) classifies records from labelled data<br>
      • <b>Isolation Forest</b> (200 trees, unsupervised) detects novel anomalies, trained on normal behaviour only<br>
      • Both core algorithms implemented from scratch in Python and NumPy
    </td>
  </tr>
  <tr>
    <td><b>🎯 Dataset</b></td>
    <td>Kaggle Insider Threat Dataset for Corporate Environments (highly imbalanced, about 5% malicious), expanded to 112 features after encoding</td>
  </tr>
  <tr>
    <td><b>📋 Output</b></td>
    <td>
      • HIGH / MEDIUM / LOW risk level and a weighted risk score<br>
      • Confidence from each model<br>
      • Breakdown across 8 behavioural categories (printing, USB usage, access times, privilege, and more)<br>
      • Recommended action written in plain English
    </td>
  </tr>
  <tr>
    <td><b>✅ Quality</b></td>
    <td>Automated test script with a balanced sample, confusion matrix and performance report</td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3>🩺 <a href="https://github.com/maremethembalethu-hue/IDC-Detection-using-CNN">IDC Detection using CNN</a></h3>
      <i>Deep learning for breast cancer image analysis</i><br><br>
      A Convolutional Neural Network that automatically detects Invasive Ductal Carcinoma (IDC) in breast histopathology image patches.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>🧰 Tech stack</b></td>
    <td>Python · Jupyter Notebook · Deep Learning (CNN)</td>
  </tr>
  <tr>
    <td><b>🎯 Focus</b></td>
    <td>Medical image classification, deep learning for healthcare</td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td colspan="2">
      <h3>⚡ <a href="https://github.com/maremethembalethu-hue/Genetic-Programming">Genetic Programming for Electricity Load Prediction</a></h3>
      <i>Evolving mathematical models in Java</i><br><br>
      Implements Genetic Programming (GP) and Structural-Based Genetic Programming (SBGP) that evolve mathematical expression trees to predict future electricity load from past readings.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>🧰 Tech stack</b></td>
    <td>Java (JDK 11+) · Makefile · Batch scripting</td>
  </tr>
  <tr>
    <td><b>🎯 Dataset</b></td>
    <td>UK residential electricity consumption, 2014 to 2020, at 15-minute intervals</td>
  </tr>
  <tr>
    <td><b>⚙️ How it works</b></td>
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
      <h3>💬 <a href="https://github.com/maremethembalethu-hue/AI-Based-Contextual-Chatbot">AI-Based Contextual Chatbot</a></h3>
      <i>A chatbot that understands meaning, not just keywords</i><br><br>
      A deep learning chatbot that classifies the intent of a sentence instead of waiting for an exact keyword, and remembers context so it can handle follow-up replies.
    </td>
  </tr>
  <tr>
    <td width="30%"><b>🧰 Tech stack</b></td>
    <td>Python · NumPy · JSON</td>
  </tr>
  <tr>
    <td><b>⚙️ How it works</b></td>
    <td>
      • Tokenisation → vocabulary → bag-of-words vectors<br>
      • Neural network (hidden ReLU layer + softmax output) with forward pass and gradient training written by hand<br>
      • Confidence threshold for intent selection<br>
      • Per-user context memory for follow-up questions
    </td>
  </tr>
</table>

<br>
<div align="center">
  <sub>Every project above is open source on this profile. Click a title to see the code and setup guide.</sub>
</div>
