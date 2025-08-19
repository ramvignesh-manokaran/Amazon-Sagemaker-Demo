### Amazon Sagemaker

- Entire project is execute in AWS environment.
- We will see how to deploy HuggingFaceModel into Amazon Sagemaker.
- Amazon Sagemaker : AWS Service where we can complete the entire life cycle of a data science / AI project with MLOPS.
- Note: Please be aware of charges before executing this project.

## Environment Set UP
- Amazon Sagemaker > Set up SageMaker Domain
    - Set up for single user (Quick Setup) -> Setup
- Create a default user in Sagemaker > User Profiles with default configs.
- Launch Studio from default user profile.
- Click on JupyterLab
- Create a jupyterLab Space with Instance 'ml.m5.2xlarge' and default settings. Click on Run Space. (Please check cost before using an Instance.)
- Once Space is created , click on 'Open JupyterLab'.
- Select Notebook with Python (ipykernel)

## Executing the project

1. Copy the code from SagemakerTest.ipynb.
2. Execute the ipynb file to get result.
3. Can also test the endpoint via SagemakerStudio > Deployements > Endpoints. Can test (Test Inference) the endpoint created for our ipynb file.
4. This endpoint can be used any place in our code.