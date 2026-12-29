# Awesome ML Engineering



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists) [![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists)

> A curated list of tools, frameworks, platforms, research, workflows, and learning resources for Machine Learning Engineering.

Machine Learning Engineering bridges software engineering, data engineering, MLOps, and artificial intelligence to build, deploy, monitor, and maintain machine learning systems in production. It focuses on turning models into reliable, scalable, secure, and maintainable applications.

This list is intended for machine learning engineers, software engineers, MLOps practitioners, data scientists, AI engineers, researchers, platform teams, and technical leaders building production ML systems.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Table of Contents

- [ML Frameworks](#ml-frameworks)
- [Data Pipelines & Feature Engineering](#data-pipelines-feature-engineering)
- [Experiment Tracking](#experiment-tracking)
- [Model Training & Orchestration](#model-training-orchestration)
- [Model Serving & Deployment](#model-serving-deployment)
- [Feature Stores](#feature-stores)
- [Model Monitoring & Observability](#model-monitoring-observability)
- [MLOps Platforms](#mlops-platforms)
- [Responsible AI & Governance](#responsible-ai-governance)
- [Learning Resources](#learning-resources)
- [Communities](#communities)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

## ML Frameworks

Core frameworks for building and training machine learning models.

- [PyTorch](https://pytorch.org/) — Open-source deep learning framework developed by Meta.
- [TensorFlow](https://www.tensorflow.org/) — End-to-end machine learning platform from Google.
- [JAX](https://jax.readthedocs.io/) — High-performance numerical computing and machine learning framework.
- [Keras](https://keras.io/) — Deep learning API for rapid model development.
- [scikit-learn](https://scikit-learn.org/) — Popular machine learning library for classical ML algorithms.
- [XGBoost](https://xgboost.ai/) — Gradient boosting framework for structured data.
- [LightGBM](https://lightgbm.readthedocs.io/) — High-performance gradient boosting framework.
- [CatBoost](https://catboost.ai/) — Gradient boosting library optimized for categorical features.

## Data Pipelines & Feature Engineering

Tools for data preparation, processing, and feature engineering workflows.

- [Apache Spark](https://spark.apache.org/) — Distributed data processing engine.
- [Apache Beam](https://beam.apache.org/) — Unified programming model for batch and stream processing.
- [Dagster](https://dagster.io/) — Data orchestration and asset management platform.
- [Apache Airflow](https://airflow.apache.org/) — Workflow orchestration platform.
- [Prefect](https://www.prefect.io/) — Modern workflow orchestration framework.
- [dbt](https://www.getdbt.com/) — Data transformation framework for analytics engineering.
- [Polars](https://pola.rs/) — High-performance DataFrame library.
- [Pandas](https://pandas.pydata.org/) — Data analysis and manipulation library.

## Experiment Tracking

Platforms for tracking experiments, metrics, parameters, and model versions.

- [MLflow](https://mlflow.org/) — Open-source platform for ML lifecycle management.
- [Weights & Biases](https://wandb.ai/) — Experiment tracking and model management platform.
- [Neptune](https://neptune.ai/) — Metadata store for machine learning experiments.
- [Comet](https://www.comet.com/) — Experiment tracking and model management platform.
- [Aim](https://aimstack.io/) — Open-source experiment tracking system.
- [ClearML](https://clear.ml/) — ML experiment management and orchestration platform.

## Model Training & Orchestration

Tools for large-scale model training and workflow orchestration.

- [Kubeflow](https://www.kubeflow.org/) — Kubernetes-native machine learning platform.
- [Ray](https://www.ray.io/) — Distributed computing framework for AI applications.
- [Ray Train](https://docs.ray.io/en/latest/train/train.html) — Distributed model training framework.
- [Flyte](https://flyte.org/) — Workflow orchestration platform for data and ML workloads.
- [Metaflow](https://metaflow.org/) — Human-friendly framework for data science workflows.
- [Horovod](https://horovod.ai/) — Distributed deep learning training framework.

## Model Serving & Deployment

Tools and platforms for deploying machine learning models into production.

- [KServe](https://kserve.github.io/website/) — Kubernetes-native model serving platform.
- [Seldon Core](https://www.seldon.io/) — Machine learning deployment framework for Kubernetes.
- [BentoML](https://bentoml.com/) — Framework for packaging and serving ML models.
- [TorchServe](https://pytorch.org/serve/) — Model serving platform for PyTorch.
- [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) — Production serving system for TensorFlow models.
- [NVIDIA Triton Inference Server](https://developer.nvidia.com/triton-inference-server) — Multi-framework inference serving platform.
- [Modal](https://modal.com/) — Cloud platform for AI inference and workloads.

## Feature Stores

Platforms for managing and serving machine learning features.

- [Feast](https://feast.dev/) — Open-source feature store for machine learning.
- [Tecton](https://www.tecton.ai/) — Enterprise feature platform.
- [Hopsworks](https://www.hopsworks.ai/) — Feature store and ML platform.
- [Databricks Feature Store](https://www.databricks.com/) — Feature management within Databricks.

## Model Monitoring & Observability

Tools for monitoring models, detecting drift, and maintaining production reliability.

- [Evidently](https://www.evidentlyai.com/) — Open-source ML monitoring and evaluation toolkit.
- [Arize AI](https://arize.com/) — ML observability and monitoring platform.
- [Fiddler](https://www.fiddler.ai/) — Model monitoring and explainability platform.
- [WhyLabs](https://whylabs.ai/) — Data and ML observability platform.
- [Prometheus](https://prometheus.io/) — Monitoring and alerting toolkit.
- [Grafana](https://grafana.com/) — Visualization and monitoring platform.

## MLOps Platforms

Platforms that support end-to-end machine learning operations.

- [Databricks](https://www.databricks.com/) — Unified analytics and AI platform.
- [Vertex AI](https://cloud.google.com/vertex-ai) — Managed ML platform from Google Cloud.
- [Azure Machine Learning](https://azure.microsoft.com/en-us/products/machine-learning) — Enterprise ML platform from Microsoft.
- [Amazon SageMaker](https://aws.amazon.com/sagemaker/) — Managed machine learning platform from AWS.
- [Dataiku](https://www.dataiku.com/) — Enterprise AI and analytics platform.
- [ClearML](https://clear.ml/) — Open-source MLOps platform.

## Responsible AI & Governance

Tools and frameworks supporting trustworthy and responsible machine learning.

- [Fairlearn](https://fairlearn.org/) — Fairness assessment and mitigation toolkit.
- [AIF360](https://aif360.mybluemix.net/) — Toolkit for detecting and mitigating AI bias.
- [InterpretML](https://interpret.ml/) — Explainable machine learning framework.
- [SHAP](https://shap.readthedocs.io/) — Explainability framework based on Shapley values.
- [Model Card Toolkit](https://github.com/tensorflow/model-card-toolkit) — Framework for model documentation.
- [Responsible AI Toolbox](https://responsibleaitoolbox.ai/) — Microsoft's responsible AI toolkit.

## Learning Resources

Books, courses, documentation, and educational resources for ML Engineering.

- [Made With ML](https://madewithml.com/) — Open curriculum for production machine learning.
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) — Course focused on production AI systems.
- [Google Machine Learning Engineering Course](https://developers.google.com/machine-learning) — Learning resources for ML engineering.
- [ML Engineering for Production (MLOps)](https://www.deeplearning.ai/courses/machine-learning-engineering-for-production-mlops/) — Professional MLOps specialization.
- [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) — Book on production ML systems.
- [Machine Learning Engineering](https://www.oreilly.com/library/view/machine-learning-engineering/9781098107956/) — Practical guide to ML engineering.

## Communities

Organizations, projects, and communities supporting ML Engineering.

- [MLOps Community](https://mlops.community/) — Community for machine learning operations practitioners.
- [LF AI & Data Foundation](https://lfaidata.foundation/) — Open-source AI and data ecosystem foundation.
- [PyTorch Foundation](https://pytorch.org/foundation/) — Open ecosystem supporting PyTorch.
- [Kubeflow Community](https://www.kubeflow.org/) — Community focused on Kubernetes-based ML workflows.
- [MLflow Community](https://mlflow.org/) — Open-source ML lifecycle management community.

## Related Awesome Lists

- [Awesome Machine Learning](https://github.com/brandonhimpfen/awesome-machine-learning) — A comprehensive list of libraries, frameworks, and tools for machine learning.
- [Awesome MLOps](https://github.com/brandonhimpfen/awesome-mlops) — Tools, frameworks, platforms, and resources for Machine Learning Operations.
- [Awesome AI Infrastructure](https://github.com/brandonhimpfen/awesome-ai-infrastructure) — Resources for building scalable AI infrastructure.
- [Awesome LLMOps](https://github.com/brandonhimpfen/awesome-llmops) — Tools, frameworks, platforms, and resources for Large Language Model Operations.
- [Awesome Data Engineering](https://github.com/brandonhimpfen/awesome-data-engineering) — Tools, platforms, and learning resources for data engineering.
- [Awesome Data Science](https://github.com/brandonhimpfen/awesome-data-science) — Tools, datasets, workflows, and learning resources for data science.
- [Awesome AI](https://github.com/brandonhimpfen/awesome-ai) — A general list of resources, libraries, and tools for artificial intelligence.
- [Awesome AI Research Tools](https://github.com/brandonhimpfen/awesome-ai-research-tools) — Tools and platforms supporting AI and ML research.
- [Awesome Deep Learning](https://github.com/brandonhimpfen/awesome-deep-learning) — Resources and frameworks for deep learning.
- [Awesome Generative AI](https://github.com/brandonhimpfen/awesome-generative-ai) — Tools, models, datasets, papers, and resources related to generative AI.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
You can tune link checking behavior in `lychee.toml`.

Automated checks: link checking (PR + weekly), duplicate URL detection, and a lightweight Awesome List lint.
