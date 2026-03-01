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

## MLFlow Overview in Test Environment

MLFlow is an integral part of our MLOps pipeline, providing model versioning, management, and serving capabilities. This document outlines the key aspects of MLFlow operations within the test environment, detailing version controls, artifact handling, and how to utilize the models within the Databricks environment.

### Registered Models in Test Environment

Our MLFlow setup includes several versions of the model, with detailed tracking of experiments and model performance metrics.

![](/images/dev08.jpg)


#### About Version 7
Version 7 of the model is currently in the ready state and is serving predictions. This model incorporates improvements over previous versions and includes comprehensive logging of input and output schemas as well as detailed artifact storage.

![](/images/dev09.jpg)


#### Previous Versions
Version 6, which was active before Version 7, is also documented to provide insights into the model's evolution and basis for improvements.

![](/images/dev010.jpg)


Version 6 has the following experimental details as shown:

![](/images/dev011.jpg)


### MLFlow Model Serving Example

Here's how you can load and serve predictions using the MLFlow models:

```python
import mlflow
from pyspark.sql.functions import struct, col

# Load the model as a Spark UDF from the MLFlow run.
logged_model = 'runs:/4f3e6879586b452d9ed31298ccd4f102/chain'
loaded_model = mlflow.pyfunc.spark_udf(spark, model_uri=logged_model)

# Predict on a Spark DataFrame.
df = df.withColumn('predictions', loaded_model(struct(*map(col, df.columns))))

## Alternatively, for predictions in a non-Spark environment:

import mlflow
import pandas as pd

# Load the model as a PyFuncModel.
logged_model = 'runs:/4f3e6879586b452d9ed31298ccd4f102/chain'
loaded_model = mlflow.pyfunc.load_model(logged_model)

# Example DataFrame for predictions.
data = {'feature1': [value1], 'feature2': [value2]}
test_data = pd.DataFrame(data)

# Generate predictions.
predictions = loaded_model.predict(test_data)
```

### Artifacts and MLmodel File

The artifacts stored in MLFlow provide a detailed breakdown of the model components. The MLmodel file is a key artifact that outlines the model configuration, dependencies, and the environment setup required to run the model. 

Artifacts details are shown below:

![](/images/dev012.jpg)


The example snippet from the MLmodel file:

```yaml

artifact_path: chain
databricks_runtime: 12.2.x-cpu-ml-scala2.12
flavors:
  langchain:
    langchain_version: 0.1.5
    model_data: model
    model_load: runnable_load
    model_type: RunnableSequence
  python_function:
    env:
      conda: conda.yaml
      virtualenv: python_env.yaml
    loader_module: mlflow.langchain
    model_data: model
    model_load: runnable_load
    python_version: 3.9.5
mlflow_version: 2.10.1
model_size_bytes: 19481
model_uuid: c997795cb0e34606a411055e061b341c
run_id: 4f3e6879586b452d9ed31298ccd4f102
signature:
  inputs: '[{"type": "array", "items": {"type": "object", "properties": {"content":
    {"type": "string", "required": true}, "role": {"type": "string", "required": true}}},
    "name": "messages", "required": true}]'
  outputs: '[{"type": "string", "required": true}]'
utc_time_created: '2024-04-19 05:12:22.800387'

```
This configuration outlines the structure, environment, and dependencies required to operate the model within our MLOps infrastructure, ensuring efficient model testing and deployment cycles.

Overall details of Model Schema, MLFlow Model is shown:

![](/images/dev013.jpg)



## Prod Environment Overview

In the production environment, model versioning and management follow a streamlined process tailored for operational stability and performance. This section outlines how models are handled in production within our MLOps setup using MLFlow.

### Models in Production

Once the production models are fully operational, they serve the advanced functionalities of a chatbot, which is a significant component of our service offerings. The models in production are managed with distinct versioning practices to ensure stability and traceability.

#### Model Registry and Versioning

Model versioning in production is handled through the MLFlow model registry, where each model version is meticulously documented and stored. Below are the details of a typical model setup in production:

![](/images/dev014.jpg)

![](/images/dev015.jpg)

![](/images/dev016.jpg)


- **Model Name**: `dbdemos_advanced_chatbot_model`
- **Version**: Version 1 is currently deployed and serving.
- **Status**: Ready
- **Signature**:
  - **Inputs**: Array of messages
  - **Outputs**: Processed responses

#### Training and Artifacts

Each model version in production is linked to a specific training run, allowing us to trace back to the experimental setups and configurations. This traceability ensures that any deployed model can be audited and validated against its training parameters and outcomes.

- **Training Run**: `dbdemos_chatbot_rag`
- **Artifact Path**: `dbfs:/databricks/mlflow-tracking/2982109369405491/f528c9ed83f546fab22c57f4bdd00e49/artifacts/chain`

This path provides access to all relevant artifacts associated with the model, including the MLmodel configuration files, environmental dependencies, and the actual model data.

### Accessing and Managing Models

To access and manage the deployed models in production:

1. Navigate to the MLFlow model registry via the Databricks workspace.
2. Select the `dbdemos_advanced_chatbot_model` to view all versions and their details.
3. Each model version can be examined for its input and output signatures, artifacts, and the exact time of creation and last modification.

#### Example of Model Use in Production

Using the deployed model in production involves loading the model through MLFlow and applying it to incoming data streams for real-time predictions.

```python
import mlflow
import pandas as pd

# Load the production model as a PyFuncModel.
logged_model = 'runs:/f528c9ed83f546fab22c57f4bdd00e49/chain'
loaded_model = mlflow.pyfunc.load_model(logged_model)

# Example DataFrame for real-time predictions.
data = {'messages': ['Hello, how can I assist you today?']}
prod_data = pd.DataFrame(data)

# Generate predictions.
prod_predictions = loaded_model.predict(prod_data)

```

## Model Version Rollback

It is possible to revert to a previous version of a model in the production environment using MLFlow. For detailed steps on how to perform a model rollback, please refer to our [Model Version Rollback Guide](https://github.com/nholuongut/RAG-using-Azure-Databricks-CI-CD/blob/main/README/README_MODEL_VERSION_ROLLBACK.md)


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
