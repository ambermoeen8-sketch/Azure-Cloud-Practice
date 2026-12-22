# Azure Static Web Apps — Frontend Deployment

## 1. Objective

The objective of this practical is to deploy a frontend application using Azure Static Web Apps and integrate it with a GitHub repository.

Azure Static Web Apps is a hosting service for frontend applications built with HTML, CSS, JavaScript and supported frontend frameworks.

It can connect to GitHub and automatically build and deploy the application whenever changes are pushed to the configured repository branch.

## 2. Key Features

- Hosts static frontend applications.
- Integrates with GitHub repositories.
- Uses GitHub Actions for automated deployment.
- Provides a public URL for the deployed application.
- Supports continuous deployment when code changes are pushed.

## 3. Deployment Architecture

```text
Developer
   |
   | Push Code
   v
GitHub Repository
   |
   | GitHub Actions Workflow
   v
Azure Static Web Apps
   |
   | Build and Deploy
   v
Live Website
```

## 4. Prepare the Frontend Project

Before deployment:

1. Create or open your frontend project.
2. Verify that the project runs locally.
3. Check the project structure.
4. Push the frontend source code to GitHub.
5. Ensure the required build configuration is available.

## 5. Create Azure Static Web App

### Step 1: Open Azure Portal

1. Sign in to Azure Portal.
2. Search for **Static Web Apps**.
3. Click **Create**.

### Step 2: Configure Basic Settings

Select the following:

| Setting | Description |
|---|---|
| Subscription | Select your Azure subscription. |
| Resource Group | Select an existing resource group or create a new one. |
| Name | Enter a unique Static Web App name. |
| Hosting Plan | Select the plan required for the practical. |
| Region | Select an available region. |
| Deployment Source | GitHub |

### Step 3: Connect GitHub

1. Click **Sign in with GitHub** or authorize GitHub if prompted.
2. Select your GitHub account or organization.
3. Choose the frontend repository.
4. Select the deployment branch, for example `main`.

### Step 4: Configure Build Details

Configure the following paths according to your project structure:

| Setting | Purpose |
|---|---|
| App location | Directory containing the frontend source code. |
| API location | Directory containing API code, if applicable. |
| Output location | Directory containing the generated production build. |

These values depend on the frontend framework and repository structure. Do not use the same output location for every project.

### Step 5: Create the Static Web App

1. Review the configuration.
2. Click **Review + Create**.
3. Click **Create**.
4. Wait for the deployment to finish.

## 6. Understand GitHub Actions Deployment

After connecting GitHub, Azure configures a GitHub Actions workflow in the repository.

GitHub Actions automates the build and deployment process.

### Step 1: Open GitHub Actions

1. Open your GitHub repository.
2. Select the **Actions** tab.
3. Open the latest workflow run.
4. Check the deployment job.

### Step 2: Verify Deployment

Wait until the
