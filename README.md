<p align="center">
  <img src="./assets/banner.svg" alt="Venkata Krishna Saadhvik Muddana" width="100%"/>
</p>

<h1 align="center">Hi, I'm Saadhvik 👋</h1>

<p align="center">
AI Engineer and MS Computer & Information Science student (University of Cincinnati, May 2027) building LLM workflows, production ML pipelines, and evaluation-first ML systems. My background spans an internal ML platform at Infosys, physics-simulation surrogate modeling, and hyperspectral imaging research — with 3 publications and 2 patent applications along the way.
</p>

- 🎯 **Open to full-time AI Engineer / ML Engineer roles starting June 2027**
- 🌐 **Portfolio and case studies: [saadhvik.github.io](https://saadhvik.github.io)**
- 💼 Previously **Data Scientist & Engineer at Infosys**, building an ML platform for corporate data scientists and analyzing large datasets in Spark and Hive to improve technician safety
- 🔭 Currently a **Research Assistant at the University of Cincinnati**, building PyTorch/scikit-learn surrogate models for large-scale physics simulations
- 🔬 3 publications and 2 published patent applications in hyperspectral imaging and ML
- 🌱 Currently deepening LLM evaluation, fine-tuning, and agentic workflows
- 📫 Reach me at [muddanvk@mail.uc.edu](mailto:muddanvk@mail.uc.edu) or [LinkedIn](https://linkedin.com/in/venkatakrishnasaadhvikmuddana)

## 🚀 What I work on

- **ML platform for data scientists** (Infosys) — a microservice-based platform giving corporate data scientists H2O, NIA and other tools to build and train models, plus Spark and Hive analysis of large datasets to improve technician safety.
- **Surrogate modeling for physics simulations** (University of Cincinnati) — PyTorch/scikit-learn models that replace 8-hour simulation runs with sub-second predictions, screening 85% of candidate designs before full analysis.
- **Checking AI-written data fixes** ([FixReferee](https://github.com/saadhvik/fixreferee)) — a judge with frozen rules and no AI that tests each proposed fix on real New York taxi files. Of 40 AI-written fixes, 10 were wrong: ordinary dbt tests approved all 10, FixReferee approved none. It sent 22 of the 40 to a person.
- **Edge model compression** ([Orbit-8](https://github.com/saadhvik/orbit-8)) — a satellite-image CNN compressed 7.5× to a 0.83 MB INT8 ONNX model: 95.7% top-1, 0.76 ms p95 on one CPU core, and 95.9% accuracy retained under simulated radiation bit-flips.
- **Evaluation-ready synthetic data** ([Contract-to-Cash](https://github.com/saadhvik/contract-to-cash-leakage)) — a byte-reproducible 326K-line billing ledger with five leakage patterns injected at known rates and a quarantined ground truth, so detectors can be scored honestly.
- **Hyperspectral image classification** (Hispec Lab, SRM University AP) — a production HSI pipeline on EO-1 Hyperion satellite imagery (ENVI correction → endmember detection); benchmarked 25 deep learning and ensemble architectures, with a Stacking LSTM-CNN model outperforming all standalone baselines.
- **Self-serve analytics platform** ([NorthPeak](https://github.com/saadhvik/northpeak-analytics-platform)) — a dbt/Kimball warehouse over 3.3M+ e-commerce records with a governed metric dictionary, 73 dbt tests, 25 Great Expectations checks, and Dagster orchestration.
- **Causal marketing attribution** ([Streamly](https://github.com/saadhvik/streamly-growth-platform)) — Shapley-value multi-touch attribution validated against a known ground truth, recovering true channel importance with 82% less error than last-touch.

## 📌 Pinned projects

Case studies with the reasoning behind each: **[saadhvik.github.io](https://saadhvik.github.io)**

<table>
  <tr>
    <td colspan="2" valign="top"><a href="https://github.com/saadhvik/fixreferee"><b>FixReferee</b></a><br/><sub>Can you trust an AI's fix to a data pipeline? Of 40 real AI-written fixes, 10 were wrong. Ordinary dbt tests approved all 10; FixReferee approved none and sent 22 of the 40 to a person. Live on AWS, with Power BI and Tableau reports on 205.8M real NYC taxi trips. <a href="https://d87lriqk1c7mf.cloudfront.net">Judge a fix yourself</a></sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/saadhvik/service-desk-agent"><b>Service Desk Agent</b></a><br/><sub>LangGraph agent on a local LLM with approval-gated tool calls: 0 unauthorized changes across 100 adversarial tickets; 2.4 ms ONNX routing at 0.900 F1.</sub></td>
    <td width="50%" valign="top"><a href="https://github.com/saadhvik/ap-three-way-match"><b>AP Three-Way Match</b></a><br/><sub>Invoice match and exception triage with a certified false-approval bound: 0.156% at 95% confidence on three unseen synthetic datasets.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/saadhvik/clinical-trial-match-rag"><b>Clinical Trial Match</b></a><br/><sub>Patient-to-trial retrieval (BM25, dense, RRF, MedCPT re-ranking) on TREC expert labels: +47% nDCG@10 over BM25.</sub></td>
    <td width="50%" valign="top"><a href="https://github.com/saadhvik/orbit-8"><b>Orbit-8</b></a><br/><sub>Satellite-image CNN compressed 7.5× to a 0.83 MB INT8 ONNX model: 95.7% top-1, 0.76 ms p95 on one CPU core.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/saadhvik/streamly-growth-platform"><b>Streamly</b></a><br/><sub>Shapley multi-touch attribution validated against known ground truth: 82% less error than last-touch.</sub></td>
    <td width="50%" valign="top"><a href="https://github.com/saadhvik/northpeak-analytics-platform"><b>NorthPeak</b></a><br/><sub>Governed self-serve analytics: dbt/Kimball warehouse over 3.3M+ records, 73 dbt tests, Dagster orchestration.</sub></td>
  </tr>
</table>

## 🛠️ Skills

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-006ACC?style=flat" />
  <br/>
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white" />
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />
</p>

## 📄 Publications

- Muddana, V.K.S., et al. "Efficient Hyperspectral Image Classification of the Krishna River Basin in Andhra Pradesh Using Hybrid Ensemble Learning Models." *Optica Imaging Congress*, 2025. [Link](https://opg.optica.org/abstract.cfm?uri=3D-2025-3Tu3A.5)
- Muddana, V.K.S., et al. "Hyperspectral Image Classification with Deep Learning: Unleashed by Feature Selection and Extraction." *Innovations in Computer Science and Engineering*, Springer Nature, 2025. [Link](https://link.springer.com/chapter/10.1007/978-3-031-78925-0_40)
- Muddana, V.K.S., et al. "Non-Invasive Oral Cancer Detection Using Hyperspectral Imaging and Advanced Spectral Unmixing Models." IEEE, 2024. [Link](https://ieeexplore.ieee.org/document/10837017/)

## 🏅 Certifications

<p align="left">
  <img src="https://img.shields.io/badge/OCI%202025-Certified%20Data%20Science%20Professional-C74634?style=flat&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/OCI%202025-Certified%20Generative%20AI%20Professional-C74634?style=flat&logo=oracle&logoColor=white" />
</p>

## 📫 Connect

<p align="left">
  <a href="https://saadhvik.github.io"><img src="https://img.shields.io/badge/Portfolio-saadhvik.github.io-1B4332?style=flat&logo=googlechrome&logoColor=white" /></a>
  <a href="mailto:muddanvk@mail.uc.edu"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/venkatakrishnasaadhvikmuddana"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" /></a>
</p>
