<p align="center">
  <img src="./assets/profile-header.png" alt="Parth Mishra — Software Engineering, AI Research and Computer Systems; ASCII portrait" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/parthmishra1/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mishraparth787@gmail.com"><img src="https://img.shields.io/badge/Email-192C40?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/pm2m1"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<p align="center"><b>Ex-SDE Intern @ Amazon · ECE @ NIT Warangal ('27)</b><br />
Building reliable software, evaluating intelligent systems, and exploring the hardware beneath them.</p>

---

## About Me

```json
{
  "name": "Parth Mishra",
  "username": "pm2m1",
  "education": {
    "degree": "B.Tech in Electronics and Communication Engineering",
    "institution": "National Institute of Technology Warangal",
    "years": "2023–2027"
  },
  "experience": [
    {
      "role": "Software Development Engineer Intern",
      "organization": "Amazon",
      "work": "Migrated 14 legacy APIs to federated GraphQL across 8+ Java packages"
    },
    {
      "role": "AI/ML Intern",
      "organization": "ARsoft Consulting",
      "work": "Local LLMs, retrieval-augmented generation and FastAPI services"
    },
    {
      "role": "Research Intern",
      "organization": "IIT Indore",
      "work": "Intelligent reflecting surfaces and digitally coded metasurfaces"
    }
  ],
  "currently_building": [
    "DeploySpecter — correctness testing for rolling database deployments",
    "Axiom — verified, mastery-aware mathematical tutoring"
  ],
  "research_interests": [
    "Distributed systems and database correctness",
    "Machine learning systems and LLM evaluation",
    "Computer architecture and hardware–software co-design",
    "FPGA-based acceleration and efficient edge AI"
  ],
  "open_to": ["2027 new-grad SDE roles", "Research collaborations"],
  "beyond_code": ["IEEE student body", "Amateur boxing"]
}
```

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/deployspecter">DeploySpecter</a></h3>
      <p>A PostgreSQL execution harness for finding data corruption during <b>mixed-version rolling deployments</b>. Explores bounded transaction interleavings, evaluates independent correctness oracles, and minimizes reproducible counterexamples. Supports AI-assisted and non-LLM test generation.</p>
      <p><b>Evidence:</b> Four reproduced upstream defects in subsequent non-blind research.</p>
      <p><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/who-wins-the-conflict">Who Wins the Conflict?</a></h3>
      <p>A preregistered investigation of how <b>source attribution and parametric preferences</b> affect LLM evidence adoption, holding evidence content constant.</p>
      <p><b>Evidence:</b> 4 open LLMs, 4,197 unique generations. On 96 fresh Qwen items, changing the source alone raised corrective-evidence adoption from 58.3% to 83.3%.</p>
      <p><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/LLM_Evaluation-6652A3?style=flat-square" alt="LLM evaluation" /></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/telemed-postgres-backend">Telemedicine Backend</a></h3>
      <p>A database-first backend with <b>concurrency-safe appointment scheduling</b>, GiST exclusion constraints, PL/pgSQL workflows, row-level security, Flyway migrations and a Spring Boot API.</p>
      <p><b>Evidence:</b> Two-session concurrency race testing verifies the database booking invariant.</p>
      <p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" /> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/axiom-math-tutor">Axiom — Math Tutor</a></h3>
      <p>A research-oriented mathematics tutor separating <b>reasoning, deterministic verification and tutoring policy</b>. Implements benchmarked retrieval, LangGraph orchestration, SymPy verification and misconception-aware hints.</p>
      <p><b>Evidence:</b> BM25, dense and hybrid retrieval baselines; deterministic checks for supported mathematical tasks.</p>
      <p><img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Qdrant-BB275E?style=flat-square" alt="Qdrant" /> <img src="https://img.shields.io/badge/SymPy-3B5526?style=flat-square&logo=sympy&logoColor=white" alt="SymPy" /> <img src="https://img.shields.io/badge/LangGraph-315D63?style=flat-square" alt="LangGraph" /></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/fpga-block-adaptive-canny">FPGA Block-Adaptive Canny</a></h3>
      <p>A streaming edge detector for <b>Xilinx Artix-7</b>, with fixed-point CORDIC, non-maximum suppression and block-local histogram-based thresholding.</p>
      <p><b>Evidence:</b> 100 MHz routed static timing passed; 614,400 pixels with zero mismatches in the final core regression. Physical board validation not performed.</p>
      <p><img src="https://img.shields.io/badge/Verilog-7357A8?style=flat-square" alt="Verilog" /> <img src="https://img.shields.io/badge/Artix--7-E1262C?style=flat-square" alt="Artix-7" /> <img src="https://img.shields.io/badge/Vivado-8A2435?style=flat-square" alt="Vivado" /></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/faultscope-ascon">FaultScope-Ascon</a></h3>
      <p>A pre-silicon evaluation workbench for <b>Ascon-AEAD128</b>, connecting synthesizable SystemVerilog, a Python reference, deterministic fault campaigns and temporal recomputation.</p>
      <p><b>Evidence:</b> 93/93 applied faults detected in the clean-replay campaign; adversarial replay exposes countermeasure limitations.</p>
      <p><img src="https://img.shields.io/badge/SystemVerilog-7357A8?style=flat-square" alt="SystemVerilog" /> <img src="https://img.shields.io/badge/Verilator-364152?style=flat-square" alt="Verilator" /> <img src="https://img.shields.io/badge/Yosys-405B75?style=flat-square" alt="Yosys" /></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/authorization-guard-interpretability">Authorization Guard Interpretability</a></h3>
      <p>Exploratory LLM safety research with a formal authorization oracle, internal activation probes, scenario-disjoint validation and answer-interface diagnostics.</p>
      <p><b>Evidence:</b> 864 synthetic items on Qwen3.5-9B. Conflict is decodable, but probes did not establish incremental error-prediction value over construction-aware baselines.</p>
      <p><img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /> <img src="https://img.shields.io/badge/Interpretability-6652A3?style=flat-square" alt="Interpretability" /></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pm2m1/dmvmat-ecg">Multi-View ECG Learning</a></h3>
      <p>A five-view CNN for 12-lead ECG annotation classification and low-label population/hospital adaptation, evaluated on PTB-XL and CPSC.</p>
      <p><b>Evidence:</b> 0.921 macro AUROC and 0.814 macro AP on PTB-XL with 212K parameters. Proposed selective adaptation did not beat full fine-tuning.</p>
      <p><img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/Signal_Processing-315D63?style=flat-square" alt="Signal processing" /> <img src="https://img.shields.io/badge/Deep_Learning-6652A3?style=flat-square" alt="Deep learning" /></p>
    </td>
  </tr>
</table>

<p align="center"><a href="https://github.com/pm2m1?tab=repositories">Explore all repositories →</a></p>

---

## Tech Stack

**Languages & HDL**

<p><img src="https://skillicons.dev/icons?i=python,java,cpp,c,js,ts" alt="Python, Java, C++, C, JavaScript, TypeScript" /></p>
<p><img src="https://img.shields.io/badge/SQL-4169E1?style=for-the-badge" alt="SQL" /> <img src="https://img.shields.io/badge/Verilog-7357A8?style=for-the-badge" alt="Verilog" /> <img src="https://img.shields.io/badge/SystemVerilog-7357A8?style=for-the-badge" alt="SystemVerilog" /></p>

**Backend, APIs & Data Infrastructure**

<p><img src="https://skillicons.dev/icons?i=spring,fastapi,graphql,postgres,redis,sqlite" alt="Spring, FastAPI, GraphQL, PostgreSQL, Redis, SQLite" /></p>
<p><img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" alt="Flyway" /> <img src="https://img.shields.io/badge/Qdrant-BB275E?style=for-the-badge" alt="Qdrant" /> <img src="https://img.shields.io/badge/REST_APIs-315D63?style=for-the-badge" alt="REST APIs" /></p>

**AI, Machine Learning & Scientific Computing**

<p><img src="https://skillicons.dev/icons?i=pytorch,sklearn,matlab" alt="PyTorch, scikit-learn, MATLAB" /></p>
<p><img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" /> <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" /> <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /> <img src="https://img.shields.io/badge/LangGraph-315D63?style=for-the-badge" alt="LangGraph" /> <img src="https://img.shields.io/badge/Ollama-222222?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" /> <img src="https://img.shields.io/badge/SymPy-3B5526?style=for-the-badge&logo=sympy&logoColor=white" alt="SymPy" /></p>

**Hardware, Embedded Systems & EDA**

<p><img src="https://img.shields.io/badge/Xilinx_Vivado-E1262C?style=for-the-badge" alt="Vivado" /> <img src="https://img.shields.io/badge/Artix--7_FPGA-8A2435?style=for-the-badge" alt="Artix-7" /> <img src="https://img.shields.io/badge/Verilator-364152?style=for-the-badge" alt="Verilator" /> <img src="https://img.shields.io/badge/Yosys-405B75?style=for-the-badge" alt="Yosys" /> <img src="https://img.shields.io/badge/ANSYS_HFSS-FFB71B?style=for-the-badge&logoColor=black" alt="HFSS" /></p>

**DevOps, Cloud & Developer Tools**

<p><img src="https://skillicons.dev/icons?i=docker,aws,git,github,githubactions,linux,apple,vscode" alt="Docker, AWS, Git, GitHub, GitHub Actions, Linux, macOS, VS Code" /></p>
<p><img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest" /> <img src="https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge" alt="uv" /> <img src="https://img.shields.io/badge/Hypothesis-315D63?style=for-the-badge" alt="Hypothesis" /></p>

**Frontend & Research Interfaces**

<p><img src="https://skillicons.dev/icons?i=react,vite,html,css" alt="React, Vite, HTML, CSS" /></p>

---

## Achievements & Leadership

- **Amazon SDE Internship** — API modernization and federated GraphQL integration.
- **IIT Indore Research Internship** — intelligent reflecting surfaces and metasurface modeling.
- **IEEE Student Body** — Executive Member.
- **Amateur Boxing** — Silver medal, district-level championship.

---

## GitHub Activity

<p align="center">
  <a href="https://github.com/pm2m1">
    <img src="https://github-readme-stats.vercel.app/api?username=pm2m1&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub statistics" width="48%" />
  </a>
  <a href="https://github.com/pm2m1?tab=repositories">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=pm2m1&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true" alt="Most used repository languages" width="40%" />
  </a>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=pm2m1&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub contribution streak" width="70%" />
</p>
<p align="center"><a href="https://github.com/pm2m1">View contribution activity on GitHub →</a></p>

---

<p align="center"><b>Build. Measure. Verify.</b><br />
Interested in building systems that hold up under real-world constraints — from database transactions to model evaluations and hardware datapaths.</p>

<p align="center"><a href="mailto:mishraparth787@gmail.com">Email</a> · <a href="https://www.linkedin.com/in/parthmishra1/">LinkedIn</a> · <a href="https://github.com/pm2m1">GitHub</a></p>
