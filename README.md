# Hi, I'm Subham Tirkey 👋

**B.Tech CSE (AI & ML), 2nd year**

I'm a computer science student who enjoys building things with data: training models, cleaning messy datasets and turning experiments into small apps people can actually use. Right now I'm learning machine learning, deep learning and NLP.

🎯 **Looking for AI/ML internships for Summer 2027.**

### 🔧 What I work with

| Area | Tools |
|---|---|
| Languages | Python, C, JavaScript |
| ML / Data | NumPy, Pandas, scikit-learn, Matplotlib, Seaborn |
| Deep Learning | PyTorch (CNNs, transfer learning, GNNs), YOLO, CLIP/SigLIP, LoRA fine-tuning, reinforcement learning (DQN), federated learning |
| NLP / LLMs | TF-IDF, sentence embeddings, RAG |
| Apps & MLOps | FastAPI, React + TypeScript, Streamlit, Docker, Prefect, MLflow, Prometheus, GitHub Actions |
| Tools | Git, Jupyter, VS Code, Linux |

### 🚀 Featured projects

| Project | What it does | Key result | Stack |
|---|---|---|---|
| 🧾 [SplitSnap](https://github.com/SUBHAM09713/splitsnap) · [**live demo**](https://splitsnap-xkai.onrender.com) | Full-stack app: photo of a restaurant bill → OCR reads every item → friends tap what they ate → fair split to the paisa | Self-check "adds up" banner is right 79% of the time on 100 unseen CORD receipts | FastAPI, React + TypeScript, SQLite, OCR |
| 🎓 [Campus Copilot](https://github.com/SUBHAM09713/Campus-Copilot) · [**live demo**](https://huggingface.co/spaces/Raiden4772/campus-copilot) | AI assistant that answers students' questions from any college's rulebook, with page citations | Works without an API key; refused 8/8 off-topic questions | RAG, LLMs, Streamlit |
| 📝 [LoRA Question Generator](https://github.com/SUBHAM09713/lora-question-generator) | Fine-tunes an open LLM with LoRA to turn notes into exam questions | 100% valid format, 94% of answers found in the notes (200 unseen paragraphs); trains 0.44% of weights | PyTorch, Transformers, PEFT |
| 🛰️ [Fake News Detection API](https://github.com/SUBHAM09713/fake-news-api) | ML model as a production service with monitoring | ~300 req/s, p95 ≈ 100 ms; Docker CI | FastAPI, Docker, Prometheus |
| 📉 [Churn Prediction + SHAP](https://github.com/SUBHAM09713/churn-prediction-shap) | Who to give a retention offer, and why | ROC-AUC 0.84; ~2× profit vs offering everyone | scikit-learn, SHAP, MLflow |
| 🌿 [Plant Disease Detector](https://github.com/SUBHAM09713/plant-disease-detector) | Identifies 38 crop leaf diseases from a photo, with Grad-CAM heatmaps | 99.4% accuracy, macro-F1 0.99 on 10,709 unseen leaf photos | PyTorch, CNN, transfer learning |
| 🚲 [Bike Demand Forecasting](https://github.com/SUBHAM09713/bike-demand-forecasting) | 14-day demand forecasts with backtesting and prediction intervals | 31% lower error than the best naive baseline over 13 backtest windows | sktime, statsmodels |

**More projects:** [RAG Evaluation Harness](https://github.com/SUBHAM09713/rag-evaluation-harness) (5 hallucination detectors vs 2,700 human labels: small LLM judges at chance, word overlap matches NLI) · [Text-to-SQL with Local LLMs](https://github.com/SUBHAM09713/text-to-sql-local-llm) (Qwen2.5-Coder 3B 72% on Spider; read-only guard blocked every destructive query in a red team) · [Time-Series Foundation Models Benchmark](https://github.com/SUBHAM09713/time-series-foundation-models-benchmark) (Chronos/TimesFM vs ARIMA: 19% better on air quality, a tie on bike demand) · [ResNet Paper Reproduction](https://github.com/SUBHAM09713/resnet-cifar10-reproduction) (ResNet-56 6.74% error vs 6.97% in the paper; degradation problem reproduced) · [Model Compression](https://github.com/SUBHAM09713/model-compression-plant-disease) (distillation, int8 quantisation, pruning; 3.7 ms student at 99%, and where int8 breaks) · [Image Captioning](https://github.com/SUBHAM09713/image-captioning-flickr8k) (CNN + transformer from scratch, CIDEr 58.7 vs BLIP 67.1; hallucination examples) · [Federated Learning](https://github.com/SUBHAM09713/federated-learning-mnist) (FedAvg vs FedSGD vs FedProx over 100 non-IID clients; differential privacy at ε≈1.8 costs 8 points) · [DQN on LunarLander](https://github.com/SUBHAM09713/lunarlander-dqn) (from scratch; ablation shows replay is essential and no target network can diverge) · [CLIP Photo Search](https://github.com/SUBHAM09713/clip-photo-search) (SigLIP 74.6% R@1 on Flickr30k; int8 index is free; models miss swapped nouns) · [Log Anomaly Detection](https://github.com/SUBHAM09713/log-anomaly-detection) (575k Hadoop blocks on a time split; why ROC and alert budgets mislead) · [Satellite Land Use](https://github.com/SUBHAM09713/eurosat-land-use) (13-band Sentinel-2, 97.7% on unseen regions) · [Chest X-ray Pneumonia](https://github.com/SUBHAM09713/chest-xray-pneumonia) (AUC 0.98, shortcut-learning checks, Grad-CAM) · [India Air-Quality Forecast](https://github.com/SUBHAM09713/india-air-quality-forecast) (179 CPCB stations, 20 cities; a missing worst station makes a city look 9% cleaner) · [Bike Retraining Pipeline](https://github.com/SUBHAM09713/bike-retraining-pipeline) (Prefect; monthly retraining 32% → 14% error, data check stops a bug the model gate can't) · [Churn Drift Monitor](https://github.com/SUBHAM09713/churn-drift-monitor) (which drift alerts matter: 88% precision vs 22 false KS alarms a year) · [GNNs from Scratch](https://github.com/SUBHAM09713/gnn-citation-network) (GCN 81.9% / GAT 82.3% on Cora; graph stops helping below 50% homophily) · [Sign Language Letters](https://github.com/SUBHAM09713/asl-hand-landmarks) (97% within a dataset, 35–71% across datasets) · [Object Detection with YOLO11](https://github.com/SUBHAM09713/object-detection-yolo) (mAP50-95 0.81; pretraining beats 4× the data) · [Lecture to Notes](https://github.com/SUBHAM09713/lecture-to-notes) (Whisper 3.0% WER on 2.5 h of talks; local-LLM notes checked against the transcript) · [Speech Emotion Recognition](https://github.com/SUBHAM09713/speech-emotion-recognition) (WavLM 77% on voices never heard; random splits flip the model ranking) · [Music Genre Classification](https://github.com/SUBHAM09713/music-genre-classification) (GTZAN with an artist-filtered split; CLAP 78%) · [Resume-Job Matcher](https://github.com/SUBHAM09713/resume-job-matcher) (found a resume leak in the benchmark; fine-tuned cross-encoder best on unseen data) · [Resume NER](https://github.com/SUBHAM09713/resume-ner) (RoBERTa F1 0.55 vs 0.31 rules baseline, with a label-quality audit) · [Sentiment: TF-IDF vs DistilBERT](https://github.com/SUBHAM09713/sentiment-tfidf-vs-distilbert) (found and fixed a truncation weakness: 91.4% → 93.1%) · [Credit Card Fraud Detection](https://github.com/SUBHAM09713/credit-card-fraud-detection) (time split, cost-tuned threshold cuts losses 54%) · [Traffic Sign Classifier](https://github.com/SUBHAM09713/traffic-sign-classifier) (99.0% on GTSRB, leak-free validation) · [A/B Testing Toolkit](https://github.com/SUBHAM09713/ab-testing-toolkit) (validated by simulation, real 64k-customer experiment) · [IPL Stats Dashboard](https://github.com/SUBHAM09713/ipl-stats-dashboard) (all 295k balls 2008–2026) · [Neural Network from Scratch](https://github.com/SUBHAM09713/neural-network-from-scratch) (NumPy only, 98.3% MNIST) · [House Price Prediction](https://github.com/SUBHAM09713/house-price-prediction) (median error $8.2k) · [Customer Segmentation](https://github.com/SUBHAM09713/customer-segmentation-rfm) (RFM + k-means, checked on future spend) · [Fake News Classifier](https://github.com/SUBHAM09713/fake-news-classifier) (97.3%, leakage analysis) · [Movie Recommender](https://github.com/SUBHAM09713/movie-recommender) (SVD +60% vs baseline) · [PDF Q&A Chatbot](https://github.com/SUBHAM09713/pdf-qa-chatbot) (hybrid RAG) · [Student Performance Predictor](https://github.com/SUBHAM09713/student-performance-predictor) (R² 0.80)

All projects have tests running on GitHub Actions; most have an interactive Streamlit app.

### 🌍 Open source

- **[sktime](https://github.com/sktime/sktime)** (time-series ML library): [#12019](https://github.com/sktime/sktime/pull/12019) adds a docstring example to the `LogLoss` metric (open)

### 📚 Currently learning

- Evaluating LLM systems: RAG retrieval and answer quality, tool-using agents
- Contributing to sktime (time-series foundation models)
- Data structures & algorithms

### 📫 Reach me

- LinkedIn: [Subham Tirkey](https://www.linkedin.com/in/subham-tirkey-0bba392a6/)
- GitHub: [@SUBHAM09713](https://github.com/SUBHAM09713)
