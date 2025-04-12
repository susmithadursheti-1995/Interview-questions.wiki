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