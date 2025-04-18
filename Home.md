Capgemini

# Azure Advisor Azure cost management Azure monitor and metrics help in checking and analyzing cost and cloud optimization activities

Send emails in pipeline when job failed
- task: SendEmail@1
  displayName: 'Send an email with subject Job A failed!'
  inputs:
    To: 'user@test.com'
    From: 'test@test.com'
    Subject: 'Job A failed!'
    SmtpServer: 'my smtp server'
  condition: failed()

# Complete ci/cd setup

# Docker
# Build and push an image to Azure Container Registry
# https://docs.microsoft.com/azure/devops/pipelines/languages/docker

trigger:
 paths:
   include:
     - vote/*    #the repo we are using

resources:
- repo: self

variables:
  # Container registry service connection established during pipeline creation
  dockerRegistryServiceConnection: '37868c72-32ef-488d-a490-1415f4b73792'
  imageRepository: 'votingapp'
  containerRegistry: 'gabvotingappacr.azurecr.io'
  dockerfilePath: '$(Build.SourcesDirectory)/vote/Dockerfile'
  tag: '$(Build.BuildId)'

  # Agent VM image name
pool:
  name: 'votingApp-Agent'    #the name of my newly created selfhosted agent

stages:                               
- stage: Build                        
  displayName: Build the Voting App
  jobs:
  - job: Build
    displayName: Build

    steps:
    - task: Docker@2
      inputs:
        containerRegistry: 'gabVotingAppACR'
        repository: 'votingapp/vote'          
        command: 'build'
        Dockerfile: 'vote/Dockerfile'

- stage: Push                           
  displayName: Push the Voting App        
  jobs:
  - job: Push
    displayName: Pushing the voting App
    steps:
    - task: Docker@2
      inputs:
        containerRegistry: 'gabVotingAppACR'
        repository: 'votingapp/vote'
        command: 'push' 

Cognizant interview

# Modules
templates in terraform
resource life cycle how to ignore condition
learn how to right modules

Here are some expert-level scenario-based Terraform module interview questions to test deep understanding:
# 1. Handling Provider API Rate Limits
# Scenario: You are deploying infrastructure using Terraform, but the cloud provider imposes API rate limits, causing failures. How would you handle this?

When deploying infrastructure using Terraform in Azure, API rate limits can cause failures if too many requests are sent in a short period. Azure imposes throttling limits on Resource Manager API calls, which can lead to errors like 429 Too Many Requests.

Strategies to Handle API Rate Limits in Azure Terraform

1. Use -parallelism to Reduce Concurrent Requests
Terraform executes multiple operations in parallel by default. You can limit parallel execution to reduce API calls.

terraform apply -parallelism=5


This ensures Terraform only makes 5 concurrent API requests instead of the default 10.

2. Implement time_sleep to Introduce Delays
You can use the time_sleep resource to pause execution between resource creations.

resource "time_sleep" "wait_5_seconds" {
  create_duration = "5s"
}

resource "azurerm_virtual_machine" "example" {
  name                = "myvm"
  resource_group_name = "my-resource-group"
  location            = "East US"
  vm_size             = "Standard_DS1_v2"

  depends_on = [time_sleep.wait_5_seconds]
}

This ensures Terraform waits 5 seconds before creating the VM, reducing API pressure.

3. Split Terraform State into Smaller Modules

Instead of managing hundreds of resources in one Terraform state, break them into smaller modules.

module "network" {
  source = "./modules/network"
}

module "compute" {
  source = "./modules/compute"
}


This reduces the number of API calls per Terraform execution.

4. Use Azure’s Built-in Retry Mechanism

Azure’s Resource Manager API automatically retries failed requests due to rate limits. Terraform’s AzureRM provider respects the Retry-After header, ensuring retries happen automatically.

5. Monitor API Usage and Adjust Limits
Use Azure Monitor to track API usage and adjust Terraform execution accordingly.
Example Scenario
If you are deploying 500 VMs, Azure may throttle API calls. To prevent failures:
- Reduce parallelism (terraform apply -parallelism=5).
- Introduce delays (time_sleep resource).
- Split deployments into smaller modules.

For more details, check out [this discussion](https://stackoverflow.com/questions/72172547/how-do-i-avoid-hitting-a-rate-limit-with-terraform-refresh-apply-causing-the-op) on handling Terraform rate limits in Azure. Would you like help implementing this in your project?


# 2. State File Corruption Recovery
# Scenario: Your Terraform state file is corrupted, and you don’t have a backup. How would you recover your infrastructure?

# 3. Migrating Terraform Backend
# Scenario: Your team wants to migrate Terraform state from local storage to remote backend (S3, Azure Blob, etc.). What steps would you take to ensure a smooth transition?

# 4. Conditional Resource Creation
# Scenario: You need to create an Azure Storage Account only if a specific variable is set to true. How would you implement this using Terraform modules?

# 5. Managing Multi-Environment Deployments
# Scenario: Your company has dev, staging, and production environments. How would you structure Terraform modules to ensure consistency while allowing environment-specific configurations?

# 6. Handling Secrets Securely
# Scenario: You need to pass sensitive credentials (like database passwords) to Terraform modules. How would you ensure they are securely managed?

# 7. Terraform Module Versioning
# Scenario: Your Terraform module is used across multiple projects, and you need to introduce breaking changes. How would you manage versioning to avoid disruptions?

# 8. Debugging Terraform Apply Failures
# Scenario: Terraform apply fails due to dependency issues between resources. How would you debug and resolve this?

# 9. Implementing Terraform CI/CD Pipelines
# Scenario: Your team wants to integrate Terraform into a CI/CD pipeline for automated deployments. What best practices would you follow?

# 10. Handling Drift Detection
# Scenario: Some infrastructure changes were made manually outside Terraform. How would you detect and reconcile these changes?
# For more detailed answers, check out [this resource](https://livingdevops.com/devops/20-scenario-based-terraform-questions-with-answers-for-devops-interviews/) and [this guide](https://geekflare.com/cloud/terraform-interview-questions-and-answers/). Would you like me to dive deeper into any of these scenarios?
