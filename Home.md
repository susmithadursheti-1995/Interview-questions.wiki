Capgemini

Azure Advisor Azure cost management Azure monitor and metrics help in checking and analyzing cost and cloud optimization activities

Send emails in pipeline when job failed
- task: SendEmail@1
  displayName: 'Send an email with subject Job A failed!'
  inputs:
    To: 'user@test.com'
    From: 'test@test.com'
    Subject: 'Job A failed!'
    SmtpServer: 'my smtp server'
  condition: failed()

Complete ci/cd setup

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

Modules
templates in terraform
resource life cycle how to ignore condition
learn how to right modules

