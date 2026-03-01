![](https://i.imgur.com/waxVImv.png)
### [View all Roadmaps](https://github.com/nholuongut/all-roadmaps) &nbsp;&middot;&nbsp; [Best Practices](https://github.com/nholuongut/all-roadmaps/blob/main/public/best-practices/) &nbsp;&middot;&nbsp; [Questions](https://www.linkedin.com/in/nholuong/)
<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&pause=1000&color=F7931E&width=435&lines=Hello%2C+I'm+Nho+Luong🇻🇳🇻🇳🇻🇳🇻🇳🇻)](https://git.io/typing-svg)

# **About Me🇻**
- ✍️ Blogger
- ⚽ Football Player
- ♾️ DevOps Engineer
- ⭐ Open-source Contributor
- 😄 Pronouns: Mr. Nho Luong
- 📚 Lifelong Learner | Always exploring something new
- 📫 How to reach me: luongutnho@hotmail.com

![GitHub Grade](https://img.shields.io/badge/GitHub%20Grade-A%2B-brightgreen?style=for-the-badge&logo=github)
<p align="left"> <img src="https://komarev.com/ghpvc/?username=amanpathak-devops&label=Profile%20views&color=0e75b6&style=flat" alt="amanpathak-devops" /> </p>

# Terraform State Overview for the LLMOps Project

## Introduction
This document delineates the Terraform state management for the `LLMOps` project. It covers resource management and infrastructure provisioning within the Databricks environment.

## Terraform Details
- **Version**: 1.5.5
- **State File Serial Number**: 7
- **Lineage Identifier**: 8ac9ae2e-dc90-fc6f-07e9-e0a885d24582

The Terraform state file (`terraform.tfstate`) is pivotal for tracking the state of resources, their metadata, and the configuration mapping to the real-world cloud environment.

![1](https://github.com/nholuongut/RAG-using-Azure-Databricks-CI-CD/assets/78248225/73ea0928-daab-408a-9e37-a5c5e6fe3639)


## Managed Resources

### Databricks Grants
- **Type**: `databricks_grants`
- **Name**: `registered_model_model`
- **Function**: Grants EXECUTE privileges on the model's associated function to `account users`.

### Databricks Jobs
#### Batch Inference Job
- **Type**: `databricks_job`
- **Name**: `batch_inference_job`
- **Description**: Orchestrates batch inference tasks using a specified bundle.

#### Model Training Job
- **Type**: `databricks_job`
- **Name**: `model_training_job`
- **Description**: Sequentially manages model training tasks upon successful completion of predecessors.

### Databricks MLflow Experiment
- **Type**: `databricks_mlflow_experiment`
- **Name**: `experiment`
- **Description**: Manages MLflow experiments for artifact and data tracking.

### Databricks Permissions
- **Type**: `databricks_permissions`
- **Name**: `mlflow_experiment_experiment`
- **Description**: Provides CAN_READ access to the `users` group for the MLflow experiment.

### Databricks Registered Model
- **Type**: `databricks_registered_model`
- **Name**: `model`
- **Description**: Manages a model in Unity Catalog designated for production.

## Infrastructure Provisioning

- **Storage Location**: Specifies the Azure Blob storage location for the model's data.
- **Cluster ID**: Identifies the cluster for the batch inference job execution.

## Metadata and Deployment

- **Metadata File Path**: `/Users/maaheshwarispandan97@outlook.com/.bundle/LLMOps/prod/state/metadata.json`
- **Model Function Identifier**: `prod.LLMOps.LLMOps-model`

## Additional Notes

The Terraform state ensures synchronization between expected and real configurations, conflict prevention through state locking, and tracking of resource dependencies for orderly management.

## Resource Relationships

The state file encapsulates not only the state of resources but also the dependencies between them, ensuring orderly creation, update, and deletion processes.

![](https://i.imgur.com/waxVImv.png)
# I'm are always open to your feedback🚀
# **[Contact Me🇻]**
* [Name: Nho Luong]
* [Telegram](+84983630781)
* [WhatsApp](+84983630781)
* [PayPal.Me](https://www.paypal.com/paypalme/nholuongut)
* [Linkedin](https://www.linkedin.com/in/nholuong/)

![](https://i.imgur.com/waxVImv.png)
![](Donate.png)
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/nholuong)

# License🇻
* Nho Luong (c). All Rights Reserved.🌟
