# Yannik Krone

MSc Computer Science @ EPFL · Visiting Researcher @ MIT CSAIL (ALFA Group)  
Machine Learning · Language Models · Interpretability · Private & Robust Learning · Graph Algorithms  

[Website](https://naykinyt.github.io/yannik-krone.github.io/) · [CV (PDF)](https://naykinyt.github.io/yannik-krone.github.io/papers/YANNIK%20KRONE%20-%20CV.pdf) · [arXiv preprint](https://arxiv.org/abs/2611.33695) · [LinkedIn](https://www.linkedin.com/in/yannik-krone-690a212b7/)

---

## About

I am a Master’s student in Computer Science at EPFL (GPA 5.43/6) with a strong focus on **machine learning and language models**. I want to understand how neural networks acquire, represent and use information, which draws me to **mechanistic interpretability**.

I am currently a Visiting Researcher at MIT CSAIL in the ALFA Group (October 2026 – April 2027), writing my EPFL master’s thesis with advisors Una-May O’Reilly and Erik Hemberg, and Prof. Martin Jaggi as EPFL co-advisor. I work on **decentralized learning without a central server**, where each client keeps its data differentially private and must withstand malicious (Byzantine) neighbors. After our ICML 2027 submission, I plan to explore mechanistic interpretability at CSAIL.

Previously (March 2025 – June 2026), I was a Research Assistant at EPFL’s Laboratory of the Physics of Biological Systems, decoding behavior from neuronal activity in *C. elegans*. In a research project at EPFL’s Information and Network Dynamics Laboratory, I developed exact SAT/MaxSAT algorithms for treewidth, released as a [single-author arXiv preprint](https://arxiv.org/abs/2611.33695).

---

## Papers and Preprints

- **Y. Krone.** [SAT-Driven Exact Treewidth via Safe Separators and Structure-Aware Encodings](https://arxiv.org/abs/2611.33695). arXiv:2611.33695 [cs.DS], 2026. [Code](https://github.com/NaykinYT/Treewidth)
- *In preparation for ICML 2027.* Differentially private, Byzantine-robust decentralized learning with private neighbor selection. ALFA Group, MIT CSAIL; part of my master’s thesis.
- *In preparation.* A. Gross, A. Gaydakov, F. Ramezanzade, **Y. Krone**, S. J. Rahi. *Dynamic perturbations reveal C. elegans interneuron interactions.* EPFL.
- *Course report, 2025.* **Y. Krone**, A. Clément, Y. Lanzmann, H. Roniger. [Tiny Model, Big Ambitions: Is a Small LLM Up to the STEM Task?](papers/qwen3-ft-paper.pdf)
- *Course report, 2024.* M. Atallah, I. Golob, **Y. Krone**. [Secure Distributed Computing](papers/DSE-Report.pdf)
- *Course report, 2024.* M. Atallah, **Y. Krone**, A. Mourot. [Machine Learning for Early Detection of Growth Faltering in Children Under Five](papers/Machine%20Learning%20for%20Early%20Detection%20of%20Growth%20Faltering%20in%20Children%20Under%20Five.pdf)

---

## Current Research

### Differentially Private, Byzantine-Robust Decentralized Learning  
*Decentralized Learning · Differential Privacy · Byzantine Robustness*

Visiting Researcher — MIT CSAIL, ALFA Group (October 2026 – April 2027), master’s thesis  

- Took over the group’s project on decentralized learning without a central server, where each client keeps its data differentially private and withstands malicious (Byzantine) neighbors  
- Leading the next submission, targeting ICML 2027  
- Proposed a hybrid framework that privately selects and merges several neighbor models, designed to preserve differential privacy and balance robustness with data heterogeneity  
- Built a new codebase and a large-scale GPU evaluation across non-IID data and a broad range of attacks, with statistical significance tests  
- Promising early results: when Byzantine neighbors match or outnumber honest ones, the hybrid outperforms state-of-the-art robust baselines, under favorable configurations for the baselines  
- Supported by a Fondation Vincent Merkle scholarship

---

## Past Research

### Separator-Aware SAT Encoding for Exact Treewidth  
*Algorithms · Graph Theory · SAT/MaxSAT · Structural Decomposition*

Research Project — EPFL Information and Network Dynamics Laboratory (September 2025 – January 2026)  

- Developed two exact SAT/MaxSAT algorithms for treewidth, an NP-hard problem central to exact inference  
- Separator-aware encoding: embedded safe-separator decompositions with globally linked width constraints into a single incremental SAT instance, enabling learned-clause reuse  
- Recursive solver with graph-theoretic bounds; established correctness of both approaches  
- Cut timeouts on 1,040 synthetic clustered graphs from about 40% of runs (Berg–Järvisalo baseline) to 7% and 2%, with orders-of-magnitude speedups on structured instances; no gain on PACE 2017 instances  
- Supervised by Sepehr Elahi, in the group led by Prof. Matthias Grossglauser and Prof. Patrick Thiran (12 ECTS, grade 6/6)

Preprint: [arXiv:2611.33695](https://arxiv.org/abs/2611.33695)  
Repository: https://github.com/NaykinYT/Treewidth

---

### Applied Machine Learning for Neural Information Encoding  
*Computational Neuroscience · Representation Learning · Behavioral Modeling*

Research Assistant — EPFL Laboratory of the Physics of Biological Systems, Prof. Sahand Jamal Rahi (March 2025 – June 2026)  

- Analyzed calcium activity in freely moving *C. elegans*, extracted from 3D confocal microscopy with the lab’s CNN-based neuron segmentation and tracking pipeline  
- Investigated whether neuronal activity predicts behavior beyond the information contained in past behavior alone  
- Predicted future and past crawling velocity with linear regression, XGBoost and LightGBM, using leakage-free temporal cross-validation  
- For the lab’s manuscript in preparation, reproduced lag-resolved decoding of crawling direction across four datasets and conducted robustness analyses

---

## Selected Projects

### Fine-Tuning Compact LLMs for STEM Education  
*NLP · Large Language Models · Efficient Training* — EPFL CS-552 Modern NLP (2025)

- Group study of a small LLM (Qwen3-0.6B) as an offline STEM tutor, combining DPO, LoRA, quantization, and RAG  
- My part: trained the preference-aligned model with Direct Preference Optimization (DPO), on training data built from six preference datasets  
- Compared training recipes and data mixes, and evaluated generated answers with a GPT-4 judge  
- Reached 89% accuracy at picking the better of two STEM answers, vs 58% for the released Qwen3-0.6B  

Report: [PDF](papers/qwen3-ft-paper.pdf)  
Code: Not publicly available (academic property restrictions)

---

### Machine Learning for Early Detection of Growth Faltering  
*Applied Machine Learning · Healthcare Modeling · Large-Scale Data* — EPFL CS-433 Machine Learning (2024)

- Modeled longitudinal malnutrition prediction using 16M+ medical consultations from Burkina Faso  
- Evaluated Logistic Regression, Random Forest, and LightGBM; gradient-boosted trees performed best  
- Best model reached a macro-F1 of 76.54% on children whose status had not improved; most malnourished cases were still missed  
- ML4Science course project with the NGO Terre des hommes  

Report: [PDF](papers/Machine%20Learning%20for%20Early%20Detection%20of%20Growth%20Faltering%20in%20Children%20Under%20Five.pdf)  
Code: Not publicly available (data confidentiality constraints)

---

### Privacy-Preserving Federated Learning on a Peer-to-Peer System (Peerster)  
*Distributed Systems · Cryptography · Secure Computation* — EPFL CS-438 Decentralized Systems Engineering (2024)

- Added federated learning to Peerster, the gossip-based peer-to-peer system in Go built during the course  
- Wrote the protocol layer (round orchestration, message handlers, heartbeat failure detection) and its tests  
- Integrated multi-key homomorphic encryption (xMK-CKKS) so that the aggregator sees only the sum  
- Highest project grade among 29 teams  

Report: [PDF](papers/DSE-Report.pdf)

---

## Hackathons

### Sui x BSA Hackathon 2024 — 2nd Place (Prize Pool $20,000)  
*24-Hour International Hackathon · Decentralized Systems · Smart Contracts*

**Proximity — Decentralized Trust Graph for Presence Verification**

- Led a team of four building a multi-component decentralized proximity detection system within a 24-hour competition  
- Leveraged Bluetooth and blockchain to establish a real-time, immutable on-chain trust graph  
- Developed backend services, web interface, and Move smart contracts enabling verifiable peer-to-peer presence proofs  
- Achieved **2nd place** among 30+ international teams  

Organization Repository:  
https://github.com/Proximity-Hackaton

Components:
- Server: https://github.com/Proximity-Hackaton/proximity-server  
- Web Demo: https://github.com/Proximity-Hackaton/proximity-web-demo  
- Smart Contracts (Move): https://github.com/Proximity-Hackaton/proximity-move  

---

### Sui x BSA Hackathon 2023 — 3rd Place (Prize Pool $25,000)  
*24-Hour International Hackathon · Blockchain · Smart Contracts*

**TrustLink — Secure Smart Contract Escrow**

- Led the team that designed and built a Web3 escrow system within a 24-hour competition  
- Implemented smart contract logic leveraging Move’s object-ownership model for trustless and verifiable execution  
- Architected a full-stack decentralized application ensuring correctness and safety  
- Achieved **3rd place** in an international competition  

Repository:  
https://github.com/c0ntrolZ/TrustLink

---

## Industry Experience

### Bloomberg — Software Engineering Intern, June–September 2026, London

- Designed and evaluated eight Model Context Protocol (MCP) tools that let LLM agents carry out financial workflows, from first prototypes to a production-ready toolset  
- Built an LLM-as-a-judge pipeline over 150 persona-generated questions requiring multi-step tool use; scored quality with three judges and grounding with a fourth, and measured their agreement across several LLMs  
- Defined a “post-tool-confusion” metric for an agent’s reasoning right after a tool call; refined the tools using latency, token-usage and tool-transition analyses  
- Received a full-time return offer

---

### Coherent Corp. — Software Engineering Intern, July–September 2025, Zürich

- Automated five production processes in Python and SQL, saving about 16 hours of clean-room work per week  
- Built an Apache Airflow pipeline that monitors production data and raises alerts  
- Estimated process durations from noisy records with a Gaussian mixture model, cutting error by about 25%  
- Proposed and built a site-wide production scheduler on Google OR-Tools (CP-SAT)  

---

## Teaching

### EPFL — Teaching Assistant, Fall 2024

- General Physics: Mechanics (Prof. Christophe Galland) and General Physics: Electromagnetism (Prof. Fabio Avino)

---

## Education

### MIT CSAIL — Master’s Thesis Research (2026–2027)

ALFA Group; advisors Una-May O’Reilly and Erik Hemberg, EPFL co-advisor Prof. Martin Jaggi.

### EPFL — MSc Computer Science (2024–2027)

GPA 5.43/6 over all 90 coursework credits. Selected courses: Modern Natural Language Processing, Machine Learning, Foundations of Probabilistic Proofs, Systems for Data Management and Data Science.

### Politecnico di Milano — Exchange Year (2023–2024)

Third year of the BSc.

### EPFL — BSc Computer Science (2021–2024)

Selected courses: Algorithms, Theory of Computation, Probability and Statistics, Machine Learning, Functional Programming, Parallelism and Concurrency, System Programming, Computer Architecture.

---

## Honors and Funding

### Fondation Vincent Merkle Scholarship (2026)

About US$18,000 (CHF 15,000), for my research stay at MIT CSAIL.

---

### Swiss Philosophy Olympiad — Silver Medal (2nd Nationally, 2021)

Silver medal (2nd nationally) among about 150 participants, for analytical writing and philosophical argumentation; invited on regional radio afterwards.

Article:  
https://frapp.ch/fr/articles/stories/deux-medailles-aux-olympiades-de-philosophie

---

## Skills

**Programming:** Python, C, C++, Java, Scala, Go, SQL  
**ML libraries:** PyTorch, Hugging Face, Opacus, TensorFlow, NumPy, LightGBM, XGBoost  
**Methods:** LLM fine-tuning (SFT, DPO, LoRA), quantization, RAG, LLM-as-a-judge, differential privacy (DP-SGD), federated learning, SAT/MaxSAT, constraint solving  
**Tools:** Git, Apache Airflow, OR-Tools, SQLAlchemy, Pydantic, MySQL  
**Languages:** German (native), French (native), English (fluent)
