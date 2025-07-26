

# Lyod's technology 19-07-2025

1. How terraform is different from Iac tools

Terraform is just one of several popular infrastructure-as-code tools available today. Here are some key differences between Terraform and other infrastructure-as-code tools.

Configuration language. Terraform uses a custom declarative language called HashiCorp Configuration Language (HCL) to define infrastructure resources, while other tools like Ansible, Chef, and Puppet use their own configuration languages or rely on existing scripting languages like Python, Ruby, or YAML.
Cloud platform support. Terraform is cloud-agnostic and supports provisioning resources on multiple cloud platforms such as AWS, Azure, and Google Cloud, while other tools like AWS CloudFormation and Google Cloud Deployment Manager are specific to a single cloud platform.

Resource dependencies. Terraform has built-in support for managing dependencies between resources, so it can automatically order the provisioning and deletion of resources to avoid conflicts, while other tools may require manual management of dependencies.

State management. Terraform uses a state file to track the current state of infrastructure resources, which allows it to perform incremental updates and maintain a consistent infrastructure state, while other tools may require manual tracking of resource states.

Community support. Terraform has a large and active community of users and contributors, with a wide range of pre-built modules and plugins available, while other tools may have smaller communities and limited module support.

2. Difference between count and for_each
count: 
Mechanism:
count takes an integer value and creates that number of identical instances.
Addressing Instances:
Instances are addressed by their numerical index, starting from 0 (e.g., resource_type.name[0], resource_type.name[1]).

Use Case:
Best suited for creating a specific number of identical resources where the order of instances is not critical, or when conditionally creating a single resource (e.g., count = var.create_resource ? 1 : 0).

Change Impact:
Modifying a list used with count (e.g., adding or removing an item in the middle) can lead to the destruction and recreation of subsequent resources, as their indices change.

for_each:
Mechanism:
for_each takes a map or a set of strings, and creates an instance for each item in the collection.
Addressing Instances:
Instances are addressed by their unique keys (for maps) or values (for sets), providing stable and persistent identifiers (e.g., resource_type.name["key1"], resource_type.name["valueA"]).

Use Case:
Ideal for creating multiple resources with different configurations, where each instance needs a unique and stable identifier, or when the order of instances is not guaranteed or should not affect resource stability.
Change Impact:
Adding or removing items from the for_each collection only affects the corresponding instance, without impacting other existing instances, thus preventing unintended recreation of resources.

3. Difference between map and list

A list is an ordered sequence of items, allowing duplicates, while a map (also known as a dictionary or associative array) stores data as key-value pairs, where keys must be unique

4. What are lookups

5. How do you write modules with conditions

6. What are dependencies
7. Difference between for_each and dynamic blocks
8. What is terraform taint
9. What happens when we delete resources manually when already terraform setup is there whether it create resource or give error?
10. What are provisioners
11. What is terraform drift

# HCL 15-07-2025

# Capgemini 07-07-2025

Q. Terraform workflow
Q. Ci/CD
Q. Terraform Import
Q. Docker commands
Q. Terraform state file
Q. Kubernetes cluster connect to cluster and check on that fixing errors like crashloop.

# TCS 13-06-2025

Q. shell script for disk size


#!/bin/bash

THRESHOLD=90
USAGE=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')

if [ "$USAGE" -ge "$THRESHOLD" ]; then
  echo "⚠️ Disk usage is at ${USAGE}% — exceeds threshold of ${THRESHOLD}%!"
else
  echo "✅ Disk usage is at ${USAGE}% — all good."
fi

 Line-by-Line Explanation

#!/bin/bash


- This is called the shebang line.
- It tells your system to use the Bash shell to run the script.

THRESHOLD=90


- You're defining a variable called THRESHOLD and setting it to 90.
- This means the script will trigger a warning if disk usage is 90% or higher.

USAGE=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')


Let’s break this combo command down:
- df / shows disk usage for the root (/) partition.
- tail -1 grabs the last line of output (which contains actual usage).
- awk '{print $5}' extracts the 5th column, which is the percentage used (e.g., 42%).
- sed 's/%//' removes the percent sign, leaving just the number (e.g., 42).
This result is stored in the variable USAGE.

if [ "$USAGE" -ge "$THRESHOLD" ]; then


- Checks if the current disk usage (USAGE) is greater than or equal to the threshold.
- If true, it runs the block inside the then.

  echo "⚠️ Disk usage is at ${USAGE}% — exceeds threshold of ${THRESHOLD}%!"


- Prints a warning message showing current usage vs. the set threshold.

else


- Specifies what to do if the usage is below the threshold.

  echo "✅ Disk usage is at ${USAGE}% — all good."

- Prints a friendly message showing that everything is within limits.

fi
- Marks the end of the if-else block.


Q. Challenges you faced in ci/cd

In our project docker image was huge that also concerning security of docker image. Reduced image size by introducing docker multi stage build file and distroless images. Added security by removing the installed packages that are installed in the docker images.

In Docker, distroless images are ultra-minimal container images that contain only your application and its runtime dependencies

```
FROM golang:1.20 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

FROM gcr.io/distroless/static-debian12
COPY --from=builder /app/myapp /
CMD ["/myapp"]
```
To restrict Kubernetes pods to specific CPU and memory resources, you define <strong>resource requests and limits</strong> in your pod or container spec. This ensures your workloads don’t hog cluster resources or starve others.</p>
<p></p>
<p>⚙️ Key Concepts</p>
<p>
Term | Description
-- | --
Request | Minimum amount of CPU/memory guaranteed for the container
Limit | Maximum amount of CPU/memory the container is allowed to use


</p>
<p></p>
<p>📄 Example YAML Snippet</p>
<p><p>apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
spec:
  containers:
  - name: app-container
    image: nginx
    resources:
      requests:
        memory: "256Mi"
        cpu: "250m"
      limits:
        memory: "512Mi"
        cpu: "500m"
</p>
</p>
<ul><li><code>250m</code> means 0.25 CPU cores</li>
<li>If the container tries to use more than <code>500m</code> CPU or <code>512Mi</code> memory, Kubernetes will throttle or kill it</li>
</ul>
<p></p>
<p>🛡️ Why It Matters</p>
<ul><li>Prevents <strong>resource exhaustion</strong> on nodes</li>
<li>Improves <strong>cluster stability</strong></li>
<li>Enables <strong>fair scheduling</strong> by the Kubernetes scheduler</li>
</ul>
<p></p>
<p>🧩 Bonus: Enforce Defaults with LimitRange</p>
<p>You can use a <code>LimitRange</code> object to <strong>automatically apply default requests and limits</strong> in a namespace:</p>
<p><p>apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: dev
spec:
  limits:
  - default:
      cpu: "500m"
      memory: "512Mi"
    defaultRequest:
      cpu: "250m"
      memory: "256Mi"
    type: Container
</p>
</p>
<p>This ensures all containers in the <code>dev</code> namespace get sane defaults—even if developers forget to set them.</p>

Q. Difference between ansible and Terraform modules

Terraform modules</strong> differ from <strong>Ansible</strong>—they’re often used together, but they serve distinct purposes in the DevOps world:</p>
<p></p>
<p>🧱 Terraform Modules</p>
<ul><li><strong>Purpose</strong>: Reusable building blocks for provisioning infrastructure</li>
<li><strong>Language</strong>: Written in <strong>HCL (HashiCorp Configuration Language)</strong></li>
<li><strong>Functionality</strong>:</li>
<ul><li>Define cloud resources like VMs, networks, storage</li>
<li>Use modules to organize and reuse infrastructure code</li>
<li>Declarative: you describe the desired state, and Terraform figures out how to get there</li>
</ul>
<li><strong>Stateful</strong>: Maintains a state file to track infrastructure changes</li>
<li><strong>Example Use</strong>: Creating an AKS cluster with reusable networking and IAM modules</li>
</ul>
<p></p>
<p>🛠️ Ansible</p>
<ul><li><strong>Purpose</strong>: Configuration management and automation</li>
<li><strong>Language</strong>: Written in <strong>YAML</strong> (playbooks)</li>
<li><strong>Functionality</strong>:</li>
<ul><li>Install packages, configure services, manage users</li>
<li>Uses roles and tasks to organize automation logic</li>
<li>Imperative: you define step-by-step instructions</li>
</ul>
<li><strong>Stateless</strong>: Executes tasks without tracking previous state</li>
<li><strong>Example Use</strong>: Installing Java, setting up Maven, deploying a WAR file to Tomcat</li>
</ul>
<p></p>
<p>🔍 Side-by-Side Comparison</p>
<p>
Feature | Terraform Modules | Ansible
-- | -- | --
Primary Role | Infrastructure provisioning | Configuration & automation
Language | HCL | YAML
Execution Style | Declarative | Imperative
State Management | Maintains state file | Stateless by default
Reusability | Modules | Roles and tasks
Typical Use Case | Create AKS, VMs, networks | Configure apps, patch systems

Q. count and for each function

- Multiple Resource Creation
You need to provision five identical Azure Network Security Groups. How would you define your resource block to handle this repetition dynamically based on input?
- Dynamic Naming Convention
Assume you're deploying resources in multiple regions. How would you generate region-specific names and ensure each resource gets tagged appropriately during creation?
- Conditional Deployment
You’re setting up a monitoring agent, but it should only be deployed if an enable_monitoring flag is true. What logic would you use inside your resource definition to control this condition?
- List-Based VM Provisioning
Given a list of VM names, how would you structure your configuration to provision each VM with its respective name, size, and tags—assuming the list is defined in a variable?
- Map-Based Storage Deployment
You're provided a map containing storage account names and SKU types. How would you structure your configuration so each storage account is created with its corresponding settings from the map?
- Selective Execution Based on Attributes
You have a list of virtual machines, each with an attribute indicating whether logging is enabled. How would you define the configuration so that logging resources are created only for the ones with logging = true?
- Referencing Dynamically Created Resources
You've created multiple subnets dynamically. How would you refer to one specific subnet (say, the one in the prod environment) in another resource like a VM configuration block?
- Tag Generation Inside a Resource Block
How would you define tagging logic for a resource so that multiple tags can be applied based on a variable-defined map of keys and values


Q. kubernetes cluster / vulnerabilities resolve

Q. How you bind ssl certificates for webapps

o bind an SSL certificate to an Azure Web App, you're essentially securing a custom domain with HTTPS. Here's how you can do it step by step:
🔒 Steps to Bind SSL Certificate in Azure Web App
1. Upload the Certificate
- Go to your Web App in the Azure Portal.
- Navigate to TLS/SSL settings → Private Key Certificates (.pfx).
- Click Upload Certificate, select your .pfx file, and enter the password.
2. Add a Custom Domain
- Under Custom domains, add the domain you want to secure.
- Verify ownership via DNS records (CNAME and TXT).
3. Bind the Certificate
- Go to the Bindings tab under TLS/SSL settings.
- Click Add TLS/SSL Binding.
- Choose your custom domain and the uploaded certificate.
- Select SNI SSL as the binding type.
- Click Add Binding.
4. Force HTTPS (Optional but Recommended)
- Under General settings, set HTTPS Only to On.
- Set Minimum TLS Version to 1.2 for better security

# Public Sapient 14-06-2025

### Q 1. What is Azure Virtual Network (VNet), and why is it important?
 
Azure Virtual Network (VNet) is a service in Azure that allows different resources, like virtual machines (VMs), databases, and applications, to communicate securely with each other. It works just like a traditional network in an office or data center but in the cloud.

![image](https://github.com/user-attachments/assets/41552fa0-8bb3-4080-bc67-82ccc2b81b57)

Why is it important?

It connects different Azure services so they can work together.

It keeps data safe by controlling who can access it.

It allows secure connections between on-premises networks and Azure.

It supports private communication without using the Internet.

You can divide a VNet into smaller sections (subnets) to improve security and performance.

### Q2. Explain the difference between Azure Load Balancer and Azure Application Gateway.

Azure Load Balancer and Azure Application Gateway are both services that help distribute network traffic, but they have different uses.

![image](https://github.com/user-attachments/assets/a82acd1d-d430-488d-a73d-288051971375)

Ways to connect on-premises to azure

There are three primary ways to connect an on-premises network to Azure: Site-to-Site VPN, Azure ExpressRoute, and Point-to-Site VPN. 
On-Premise to Azure Connectivity Options - Beyond the Horizon...
Here's a more detailed explanation of each:

1. Site-to-Site VPN:

This option establishes a secure, encrypted connection over the internet between your on-premises network and Azure Virtual Network (VNet). It requires a VPN device on your premises and a VPN gateway in Azure. This is suitable for connecting an entire on-premises network to Azure.

2. Azure ExpressRoute:

ExpressRoute provides a dedicated, private connection to Azure, bypassing the public internet. This offers higher bandwidth, lower latency, and more consistent performance compared to VPN. ExpressRoute connections can be established through various methods, including CloudExchange Colocation, Point-to-point Ethernet Connection, Any-to-any (IPVPN) Connection, and ExpressRoute Direct. This is ideal for large-scale, mission-critical workloads that require high bandwidth and reliability.
 
3. Point-to-Site VPN:

This allows individual devices, like laptops or remote computers, to connect to Azure Virtual Network over the internet using a VPN client. This is useful for connecting remote users or branch offices to Azure resources. Azure Network Adapter can be used to simplify Point-to-Site VPN setup and configuration. 

### ways to restrict access to virtual machine

In Azure, restricting access to virtual machines (VMs) can be achieved through various methods, including network security groups, Azure Firewall, Azure Bastion, and Azure Active Directory (Azure AD) conditional access policies. Additionally, Azure RBAC policies can be used to control who has access to manage the VM itself.

Here's a breakdown of the different ways to restrict access:

1. Network Security Groups (NSGs):

NSGs act as virtual firewalls for VMs, controlling network traffic at the subnet or individual VM level. 
You can create rules to allow or deny traffic based on IP addresses, ports, and protocols. 
For example, you can create an NSG rule to block all inbound traffic to port 3389 (RDP) on your VM, except for specific IP addresses or a VPN gateway, [according to Learn Microsoft](https://learn.microsoft.com/en-us/answers/questions/1184527/how-to-block-public-ip-access-and-only-allow-priva). 
Azure Defender for Cloud can also be integrated with NSGs to enable just-in-time (JIT) VM access, which dynamically opens ports when access is needed.

2. Azure Firewall:

Azure Firewall is a managed, cloud-based network security service that protects your Azure Virtual Network resources.
It provides features like application and network rules, threat intelligence-based filtering, and integration with Azure Monitor for logging and analytics.
You can use Azure Firewall to define rules that restrict traffic based on URLs, FQDNs, or IP addresses.
 
3. Azure Bastion:

Azure Bastion provides secure and seamless RDP/SSH connectivity to your VMs over TLS, without exposing your VMs to the public internet.
It eliminates the need for public IP addresses on your VMs and reduces the attack surface.

4. Azure Active Directory (Azure AD) Conditional Access:

Conditional access policies in Azure AD allow you to control access to Azure resources, including VMs, based on various conditions, such as user identity, device state, and location.
For example, you can create a policy that requires multi-factor authentication (MFA) for all users accessing Azure VMs, or restrict access based on specific user groups.
Conditional access can also be used to block access to the Azure portal for certain users or groups.

5. Azure Role-Based Access Control (Azure RBAC):

Azure RBAC allows you to manage access to Azure resources, including VMs, by assigning roles to users, groups, or service principals. 
You can use built-in roles like "Virtual Machine Administrator Login" or "Virtual Machine User Login" or create custom roles with specific permissions. 
This helps you control who can perform actions like starting, stopping, or managing the VM.

6. Operating System Level Restrictions:

Within the VM's operating system (Windows or Linux), you can configure firewall rules, user accounts, and security policies to further restrict access.
For example, you can disable or restrict the use of RDP or SSH for certain users.
You can also implement policies to enforce strong passwords or use SSH keys for authentication.

### Where do you store Terraform state file.

Terraform stores the state in a remote backend like Azure Blob Storage

### Created infrastructure manually in azure and want to get it into terraform what is the process? 

### If state file get locked after pipeline failure.

If your Terraform state gets locked due to a pipeline failure, you can manually unlock it using the terraform force-unlock command. Here's how:

- Find the Lock ID – When Terraform locks the state, it provides a unique Lock ID in the error message.

- Run the Unlock Command – Use the following command to forcefully unlock the state:
`terraform force-unlock LOCK_ID`
- Replace LOCK_ID with the actual ID from the error message.

- Use the -force Flag (Optional) – If you want to bypass confirmation prompts, you can use:
`terraform force-unlock -force LOCK_ID`
- Check the Backend – If your state is stored remotely (e.g., Azure Blob Storage, S3, or Consul), you may need to manually remove the lock from the storage service.

Be cautious when using force-unlock, as unlocking a state while another process is modifying it can lead to inconsistencies. If your state is local, you may need to terminate the process holding the lock.

Write a condition in ci/cd it should take by default dev -- devpool test -- test pool 

You can achieve this in an Azure DevOps YAML pipeline by using parameters to dynamically select the agent pool based on the environment. Here's an example:
```YAML

parameters:
  - name: environment
    displayName: 'Select Environment'
    type: string
    default: dev
    values:
      - dev
      - test

pool:
  name: ${{ parameters.environment == 'dev' && 'devpool' || parameters.environment == 'test' && 'testpool' || 'defaultpool' }}

steps:
- script: echo "Running in ${{ parameters.environment }} environment using the appropriate pool"

```
Explanation:
- The parameters section defines an environment parameter with possible values dev and test.
- The pool selection uses conditional logic to assign DevPool for dev and TestPool for test.
- The pipeline will execute on the appropriate pool based on the selected environment.

Write a condition that test Stage should run only when pipeline is automatically triggered from the main branch, while also checking a variable condition.

You can configure an Azure DevOps YAML pipeline to automatically trigger when changes are pushed to the main branch, while also checking a variable condition and ensuring it runs only when triggered automatically. Here's how:

<img width="1230" height="741" alt="image" src="https://github.com/user-attachments/assets/b16f66a2-7c9c-48d3-8fd8-d54d7cbac27d" />

<img width="1225" height="743" alt="image" src="https://github.com/user-attachments/assets/4675314d-d908-45c5-9b6e-4f378adf311e" />

```YAML

trigger:
  branches:
    include:
      - main  # Automatically triggers when changes are pushed to the main branch

variables:
  testEnabled: true  # Define a variable to control test execution

stages:
  - stage: Test
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'), eq(variables['Build.Reason'], 'IndividualCI'), eq(variables['testEnabled'], 'true'))
    jobs:
      - job: RunTests
        steps:
          - script: echo "Running tests because the pipeline was triggered automatically from the main branch and testEnabled is true"
```

Explanation:

- The trigger section ensures the pipeline automatically runs when changes are pushed to the main branch.

- The testEnabled variable controls whether the Test stage should execute.

- The condition ensures the Test stage runs only if:

- The pipeline execution is successful (succeeded()).

- The pipeline was triggered from the main branch (eq(variables['Build.SourceBranch'], 'refs/heads/main')).

- The pipeline was automatically triggered (eq(variables['Build.Reason'], 'IndividualCI')).

- The variable testEnabled is set to true (eq(variables['testEnabled'], 'true')).

This setup ensures that the Test stage runs only when all three conditions are met


Shell script
if disk exceeds 80 percentage write commands

You can integrate disk usage monitoring into your CI/CD pipeline to trigger alerts when disk space exceeds 80%. Here's how you can do it in an Azure DevOps pipeline:
```YAML
trigger:
  branches:
    include:
      - main  # Automatically triggers when changes are pushed to the main branch

variables:
  diskThreshold: 80  # Set the disk usage threshold

stages:
  - stage: MonitorDisk
    jobs:
      - job: CheckDiskUsage
        steps:
          - script: |
              DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
              if [ "$DISK_USAGE" -ge "${{ variables.diskThreshold }}" ]; then
                echo "Warning: Disk usage is at $DISK_USAGE%"
                exit 1  # Fail the pipeline if disk usage exceeds threshold
              else
                echo "Disk usage is within limits: $DISK_USAGE%"
              fi
```
Explanation:
- The pipeline automatically triggers when changes are pushed to the main branch.
- The diskThreshold variable defines the maximum allowed disk usage.
- The script:
- Retrieves the disk usage percentage.
- Compares it against the threshold (80%).
- Fails the pipeline (exit 1) if disk usage exceeds the limit.
- Prints a warning message.
Enhancements:
- You can send an email alert using a notification service.
- Extend this to monitor multiple disks.
- Add logging for historical tracking.


# TCS 05-06-2025

1. Linux commands how to check ports

To check which ports are in use on a Linux system, you can use these commands:
- List all listening ports
`netstat -tuln`
- This shows TCP (-t) and UDP (-u) ports that are listening (-l) in numeric format (-n).
- Check active connections
`ss -tulnp`
- A more modern alternative to netstat, this displays all listening (-l) TCP/UDP ports along with process names (-p).
- Use lsof to check ports used by specific processes
`lsof -i :PORT`
- Replace PORT with the actual port number to see which process is using it.
- Scan open ports with nmap (if installed)
`nmap -p- localhost`
- This scans all (1-65535) ports on the local system.


2. Azure vm disk corrupted how to get back

If your Azure VM disk is corrupted, you can try repairing or restoring it using Azure's built-in tools. Here are some steps you can follow:
### 1. Use Azure VM Repair Commands
- Launch Azure Cloud Shell.
- Run az extension add/update.
- Create a repair VM using az vm repair create.
- Run repair scripts (az vm repair run) or perform manual mitigation steps.
- Restore the repaired disk using az vm repair restore.
### 2. Check for Available Backup
- If you have Azure Backup enabled, you can restore the VM to a previous state.
- Go to Azure Portal → Virtual Machines → Backup → Select a restore point.
### 3. Manually Attach the Disk to Another VM
- Create a new VM and attach the corrupted disk as a data disk.
- Use disk repair tools like chkdsk (Windows) or fsck (Linux) to fix errors


3. difference between subscription id and resource group

In Azure, a Subscription ID and a Resource Group serve different purposes:

- Subscription ID: A unique identifier assigned to an Azure subscription. It defines the billing scope and access control for all resources within that subscription. Multiple resource groups can exist within a single subscription.

- Resource Group: A logical container for managing related Azure resources. It helps organize and manage resources like virtual machines, storage accounts, and databases under a common scope.


4. difference between dynamic block and foreach

In Terraform (especially with Azure resources), both dynamic blocks and for_each are used to handle repetition and iteration, but they serve different purposes and are used in different contexts.

foreach block

Used to create multiple instances of a resource, module, or inline block.
Works at the resource or module level.
Ideal when you want to instantiate multiple copies of something.

```HCL
resource "azurerm_resource_group" "example" {
  for_each = toset(["dev", "test", "prod"])
  name     = "rg-${each.key}"
  location = "East US"
}
```

Dynamic block

Used inside a resource to dynamically generate nested blocks (like tags, settings, ip_configuration, etc.).
Useful when the number or structure of nested blocks is not fixed.
Cannot be used to create multiple resources—only nested blocks within a resource.

```HCL
resource "azurerm_network_interface" "example" {
  name                = "nic-example"
  location            = "East US"
  resource_group_name = "example-rg"

  dynamic "ip_configuration" {
    for_each = var.ip_configs
    content {
      name                          = ip_configuration.value.name
      subnet_id                     = ip_configuration.value.subnet_id
      private_ip_address_allocation = "Dynamic"
    }
  }
}
```

5. what is microsoft entra id.

Microsoft Entra ID is a cloud-based identity and access management service that helps organizations securely manage user authentication and access to resources. It is part of the Microsoft Entra product family and was formerly known as Azure Active Directory (Azure AD).

6. role for terraform

To create resources using Terraform in Azure, you need a role with appropriate permissions. The most commonly used roles are:
Recommended Roles for Terraform in Azure
- Contributor – Allows resource creation and management but does not allow role assignments.
- Owner – Grants full control, including role assignments and policy management.
- User Access Administrator – Allows managing role assignments but does not grant resource creation permissions.
- Custom Role – You can define a custom role with specific permissions tailored for Terraform operations.

7. what is terraform drift used for

Terraform drift refers to the situation where the actual state of your infrastructure differs from the state defined in your Terraform configuration. This can happen due to manual changes, external automation, or unexpected modifications in cloud resources.

Why is Terraform Drift Important?

- Detects Unintended Changes – Helps identify unauthorized or accidental modifications.

- Maintains Infrastructure Consistency – Ensures your environment matches the desired state.

- Prevents Configuration Conflicts – Avoids issues when applying new Terraform changes.

How to Detect and Manage Drift?

- Terraform Refresh – Updates the state file to reflect real-world changes.

- Terraform Plan – Compares the current state with the configuration to highlight differences.

- Terraform Apply – Reverts drifted resources back to the desired state.

- Automated Drift Detection – Some tools like HCP Terraform provide built-in drift detection.

6. git ammend.

The git commit --amend command is used to modify the most recent commit without creating a new one. It’s helpful when you need to fix typos, add forgotten files, or update the commit message.
Common Use Cases
- Change the last commit message:
git commit --amend -m "Updated commit message"
- 

8. terraform workspace

Terraform Workspaces allow you to manage multiple environments (like dev, staging, and production) using the same Terraform configuration while maintaining separate state files.
Why Use Terraform Workspaces?
- Isolate Environments: Each workspace has its own state file, preventing conflicts.
- Easier Testing: Create temporary environments for testing changes before applying them to production.
- Multi-Region Deployments: Deploy infrastructure in different regions using the same configuration.
- Simplifies Management: No need to duplicate Terraform code for different environments.


9. How did you get vulnerabilities list and how do you resolve them.

Azure provides vulnerability management through various security tools and best practices to identify, assess, and remediate security risks.

How Vulnerabilities Are Identified

- Azure Security Center: Continuously scans virtual machines, containers, and databases for vulnerabilities.
- Microsoft Defender for Cloud: Provides security recommendations and alerts for misconfigurations.
- Azure Policy & Compliance: Ensures security policies are enforced across resources.
- Third-Party Scanners: Tools like Qualys and Nessus can be integrated for deeper vulnerability assessments.
How Vulnerabilities Are Resolved
- Automated Patching: Use Azure Update Management to apply security patches to VMs.
- Configuration Hardening: Restrict access, enforce multi-factor authentication, and disable unnecessary services.
- Network Security: Implement Azure Firewall, NSGs, and DDoS protection to mitigate threats.
- Continuous Monitoring: Compare vulnerability scans over time to ensure remediation.
- Risk-Based Prioritization: Use Common Vulnerability Scoring System (CVSS) to prioritize fixes.

10. terraform destroy command

In Azure, the terraform destroy command is used to delete all resources managed by Terraform within a given configuration. This helps in removing infrastructure that is no longer needed, reducing costs and security risks.
Example: Destroying Azure Resources
Let's say you have an Azure Resource Group and a Virtual Network created using Terraform:
```HCL
resource "azurerm_resource_group" "rg" {
  name     = "myTFResourceGroup"
  location = "West US"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "myTFVnet"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}
```

To destroy these resources, run:
terraform destroy


Terraform will prompt for confirmation before deleting the resources.
Example Output
Terraform will perform the following actions:

  azurerm_resource_group.rg will be destroyed
  azurerm_virtual_network.vnet will be destroyed

Plan: 0 to add, 0 to change, 2 to destroy.
Do you really want to destroy all resources? [yes/no]


Once confirmed, Terraform will remove the Resource Group and Virtual Network from Azure.

11. what are the tools used to automate patching vm.

There are several tools available to automate VM patching, ensuring security and compliance while reducing manual effort. Here are some commonly used solutions:
Azure-Based Tools

- Azure Update Management: A built-in service that automates patching for Windows and Linux VMs across Azure and on-premises environments. It allows scheduling updates and monitoring compliance.
- Automatic VM Guest Patching: Azure automatically applies critical and security patches to VMs during off-peak hours, reducing downtime.

Third-Party Tools

- VMware Update Manager (VUM): Automates patching for VMware ESXi hosts and VMs, ensuring they remain up to date.
- Qualys Patch Management: Provides automated patching for cloud and on-premises VMs, integrating with security assessments.
- Microsoft System Center Configuration Manager (SCCM): Helps manage and deploy patches across enterprise environments.
- Ansible & PowerShell Scripts: Custom automation scripts for patching VMs in Azure, AWS, and VMware environments.

12. ticketing tool.

servicenow, Azure Boards

13. config maps in kubernetes.

In Kubernetes, ConfigMaps are used to store non-confidential configuration data in key-value pairs. They allow you to separate configuration settings from application code, making applications more portable and easier to manage across different environments.

Key Features of ConfigMaps:

- Store configuration data as key-value pairs.

- Can be used as environment variables, command-line arguments, or mounted as configuration files inside a container.

- Help in decoupling configuration from container images.

- Not encrypted—for sensitive data, use Secrets instead.

- Size limit of 1 MiB—for larger configurations, consider using a volume or external storage.

Example of a ConfigMap:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  database_host: "localhost"
  app_mode: "production"
```

How to Use ConfigMaps:

- Create a ConfigMap using kubectl:

`kubectl create configmap my-config --from-literal=database_host=localhost --from-literal=app_mode=production`

Mount it in a Pod:
```yaml
envFrom:
  - configMapRef:
      name: my-config
```





# Cognizant 20-05-2025
## The release pipeline shows success, but the app is not updated in Azure Web App.
 Question:
 What’s your troubleshooting strategy?
 Answer
 I’d check the deployment logs first. A common reason
 is the wrong artifact path or a failed slot swap. I’d
 verify the deployment task targets the correct
 slot/environment and that the zip or artifact contains
 the latest build. Application Insights or App Service
 logs help confirm actual deployment.


How do you handle concurrency limits and avoid
 queue bottlenecks?
 Answer
 I’d increase the job pool capacity by adding more
 agents or using Microsoft-hosted agents for less
 resource-heavy tasks. I’d also prioritize critical
 pipelines using "demands" and set concurrency limits
 at stage level. Non-urgent jobs can be scheduled or
 batched during off-hours.

## When azuredevops-build-pipeline-takes-too-long 
https://stackoverflow.com/questions/67162371/azuredevops-build-pipeline-takes-too-long25-30-minutes

## How you can roll back a deployment using Azure Artifacts in Azure Pipelines.
### Step 1: Publish Artifacts for Each Deployment
Each successful deployment should store its artifacts in Azure Artifacts so they can be used for rollback.

```YAML
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

steps:
- script: dotnet build
  displayName: 'Build the project'

- script: dotnet pack --output $(Build.ArtifactStagingDirectory)
  displayName: 'Package the project'

- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: '$(Build.ArtifactStagingDirectory)'
    artifactName: 'release-artifact'

```

### Step 2: Rollback Using Previous Artifacts
If a deployment fails, you can redeploy a previous artifact stored in Azure Artifacts.


```YAML
trigger:
- none

pool:
  vmImage: 'ubuntu-latest'

steps:
- task: DownloadBuildArtifacts@0
  inputs:
    buildType: 'specific'
    buildVersionToDownload: 'lastSuccessful'
    artifactName: 'release-artifact'
    targetPath: '$(Build.ArtifactStagingDirectory)'

- script: dotnet restore --source $(Build.ArtifactStagingDirectory)
  displayName: 'Restore previous successful deployment'

- script: dotnet publish -o $(Build.ArtifactStagingDirectory)
  displayName: 'Redeploy previous version'
```

### Alternative: Automatic Rollback
You can automate rollback by checking if the deployment fails and triggering a rollback.

```YAML
jobs:
- job: Deploy
  steps:
  - script: dotnet publish
    displayName: 'Deploy new version'
  - task: PowerShell@2
    condition: failed()
    script: |
      Write-Host "Deployment failed! Rolling back..."
      az pipelines run --name 'RollbackPipeline'

```

For more details, check out [this guide](https://stackoverflow.com/questions/62071863/how-to-rollback-to-previous-build-in-azure-devops-using-yaml) and [this article](https://autosysops.com/blog/automatic-rollback-for-azure-deploy-with-pipeline). Would you like help integrating this into your pipeline?

## Set up IIS on Windows Virtual Machine

https://devblogs.microsoft.com/premier-developer/set-up-iis-on-windows-virtual-machine/

# Capgemini 19-05-2025

## Which replication type used for storage account and why and how much data is stored in storage account.

- Locally Redundant Storage (LRS) – Data is replicated three times within a single datacenter.
- Zone-Redundant Storage (ZRS) – Replicates data across multiple availability zones in the same region.
- Geo-Redundant Storage (GRS) – Replicates data across two geographically separated regions.
- Read-Access Geo-Redundant Storage (RA-GRS) – Similar to GRS but allows read access to the secondary region.

We used Read-Access Geo-Redundant Storage (RA-GRS) provides both durability and disaster recovery, ensuring data is replicated across two geographically separated regions while allowing read access to the secondary region.

An Azure Standard v2 storage account can handle up to 5 PiB (Petabytes) of data. This is the default maximum capacity, but you can request higher limits if needed by contacting Azure Support.

## Explain Terraform Project structure

![image](https://github.com/user-attachments/assets/c94a798d-6bf5-43a5-bdcf-09fbf958883c)

![image](https://github.com/user-attachments/assets/64dd0854-00c7-46ff-bd46-6b2d42eef60d)

![image](https://github.com/user-attachments/assets/c9eaa229-7660-4e7d-9ae9-80a557e78357)

Explaining a Terraform project structure effectively requires breaking it down into key components while showing how they interact. Here’s a solid way to structure your explanation:
1. Directory Layout
Terraform projects typically follow a structured directory layout:
```
`terraform-project/`
`│── modules/          # Reusable modules`
`│── environments/     # Environment-specific configs (dev, prod)`
`│── main.tf           # Core configuration file`
`│── variables.tf      # Input variables definition`
`│── outputs.tf        # Output values`
`│── terraform.tfvars  # Variable values (overriding defaults)`
`│── providers.tf      # Cloud provider configuration`
`│── backend.tf        # Remote state backend config`
`│── .terraform/       # Terraform initialization folder`
`│── .tfstate          # State file managing infrastructure`
```

This modular setup keeps things organized, scalable, and maintainable.
2. Core Files Explanation
- main.tf → Defines resources (VMs, storage, databases).
- variables.tf → Defines inputs to make configurations flexible.
- outputs.tf → Captures and exposes useful values from deployments.
- terraform.tfvars → Stores default variable values for environments.
- .tfstate → Maintains state of provisioned infrastructure (important for tracking changes).
3. Modules
A Terraform project often uses modules for reusability:
```
`modules/`
`│── network/`
`│   │── main.tf`
`│   │── variables.tf`
`│   │── outputs.tf`
`│── compute/`
`│   │── main.tf`
`│   │── variables.tf`
`│   │── outputs.tf`
```

Modules help avoid duplication and make your Terraform project scalable.
4. Execution Flow
- Initialize: terraform init → Sets up provider plugins.
- Plan: terraform plan → Previews changes.
- Apply: terraform apply → Creates/updates infrastructure.
- Destroy: terraform destroy → Removes resources.


## Terraform state commands like terraform pull state

Terraform state commands help manage the Terraform state file, which keeps track of deployed infrastructure. Here are the key ones:
Common Terraform State Commands
- ### View State Information
- `terraform state list` → Lists all resources managed in the state.
- `terraform state show <resource>` → Displays details of a specific resource in state.
- ### Modify State
- `terraform state mv <source> <destination>` → Moves a resource in the state file.
- `terraform state rm <resource>` → Removes a resource from state (without destroying it).
### - Retrieve and Refresh State
- `terraform state pull` → Retrieves the entire state as JSON.
- `terraform apply -refresh-only` → Refreshes state without changing infrastructure.
### - Backup & Locking
- Terraform automatically creates .tfstate.backup before modifying the state file.
- `terraform force-unlock <LOCK_ID>` → Unlocks a Terraform state if it was accidentally left locked.
Since the state file is critical, always use remote state backends (like S3, Azure Blob Storage) for better resilience.

### for each
### Count

https://dev.to/pwd9000/terraform-understanding-count-and-foreach-loops-c6i

Modules structure

![image](https://github.com/user-attachments/assets/f7de3e76-cd04-41f6-ab93-22ae8c7cb336)

![image](https://github.com/user-attachments/assets/4d374b85-7e53-4551-bc6a-1d5fa18d1db6)

# Capgemini 12-05-2025

# Terraform backend I don't want storage account accesskey to use

We need to provide contributor role to user or Service principal then we don't need any access keys to store state file in storage account.

     terraform {
         backend "azurerm" {
         resource_group_name = "tfstate-day04"
         storage_account_name = "day0417691"
         container_name       = "tfstate"
         key                  = "dev.terraform.tfstate"
        }
     }

![image](https://github.com/user-attachments/assets/de76275c-463f-4cf0-940b-71206ff976af)

# Terraform taint

The terraform taint command was used to manually mark a Terraform-managed resource as tainted, forcing it to be destroyed and recreated on the next apply. This was useful when a resource was in an undesirable state but its configuration hadn't changed.
However, this command has been deprecated since Terraform v0.15.2. Instead, you should use the -replace option with terraform apply, which provides better visibility into the changes before they happen.
Would you like help with an example of how to use -replace instead?

Instead of using the deprecated terraform taint command, you can use terraform apply -replace to target a specific resource for replacement.
Here’s an example:

`terraform apply -replace="aws_instance.example"`

This tells Terraform to forcefully replace the resource named aws_instance.example, even if its configuration hasn't changed. Terraform will first destroy the existing resource and then create a new one.

# Terraform workspace

To avoid duplicating the code and to manage multiple state files we use terraform workspace.

Terraform workspaces allow you to manage multiple instances of the same infrastructure configuration within a single working directory. Each workspace maintains its own state file, enabling you to create and manage separate environments without needing multiple directories.

## Key Features:
- Isolation of State: Each workspace has its own state file, preventing conflicts between different deployments.
- Easy Switching: You can switch between workspaces using **_terraform workspace select <workspace_name>_**.
- Parallel Environments: Useful for managing different environments like dev, staging, and prod without duplicating configurations.
## Common Commands:

### List available workspaces
`terraform workspace list`

### Create a new workspace
`terraform workspace new <workspace_name>`

### Select an existing workspace
`terraform workspace select <workspace_name>`

### Shows on which workspace we are
`terraform workspace show`

### Delete a workspace
`terraform workspace delete <workspace_name>`

https://github.com/nextopsvideos/terraformyt/tree/main/Azure_Example_Workspaces

Switch to workspace and run `terraform apply -var-file dev.tfvars`

Switch to workspace and run `terraform apply -var-file prod.tfvars`

Terraform modules structure

If we want to implement template based deployment and to avoid repetitive code we use terraform modules

https://github.com/nextopsvideos/terraformyt/tree/main/Azure_Example_Modules

![image](https://github.com/user-attachments/assets/35be96ff-4fc6-4533-9a91-1f78b29ef0a0)

Terraform keyvault how do we call secrets with out hardcoding 

We can use tfvars and provide secrets at runtime

or we want to retrieve in code itself also in the code as shown below

![image](https://github.com/user-attachments/assets/0d303b94-f6ac-4ceb-b35a-69abdc036df6)

Or

      data "azurerm_key_vault" "terrakv" {
           name                = "terrakv" // KeyVault name
           resource_group_name = "mykv" // resourceGroup
      }

      data "azurerm_key_vault_secret" "kvsecret" {
         name = "secret" // Name of secret
         key_vault_id = data.azurerm_key_vault.terrakv.id
      }

         os_profile {
         computer_name  = "vm-01"
         admin_username = "testadmin"
         admin_password = data.azurerm_key_vault_secret.kvsecret.value // Toget actual value
      }

Ci/cd yaml code

How do we declare parameters in yaml script

Where do we declare agent pools

What are databricks artifacts?

In Azure Databricks, artifacts refer to various files and dependencies that are used within Databricks workspaces, clusters, and jobs. These artifacts can include:
- JAR, Wheel, and Python Packages: Used for deploying custom libraries and dependencies to Databricks clusters.
- Configuration Files (JSON, XML): Environment-specific settings and mappings required for running notebooks.
- Global Init Scripts: Scripts that run on every cluster in a workspace, useful for enforcing organization-wide configurations.
- Private Artifacts: Files stored in third-party tools like JFrog Artifactory or private repositories, which can be included in Databricks Asset Bundles.
- CI/CD Pipeline Artifacts: Files generated during Continuous Integration (CI) processes, such as .whl files built using setup.py, which are later deployed via Continuous Deployment (CD) pipelines.

# Complete ci/cd setup

Docker
Build and push an image to Azure Container Registry
https://docs.microsoft.com/azure/devops/pipelines/languages/docker

```YAML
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


```

 

#Parametes in pipeline

# File: azure-pipelines.yml
```YAML
parameters:
- name: image
  displayName: Pool Image
  type: string
  default: ubuntu-latest
  values:
    - windows-latest
    - ubuntu-latest
    - macOS-latest

trigger: none

jobs:
  - job: build
    displayName: build
    pool: 
      vmImage: ${{ parameters.image }}
    steps:
      - script: echo The image parameter is ${{ parameters.image }}

```

Node.js Function App to Linux on Azure
Build a Node.js function app and deploy it to Azure as a Linux function app.
Add steps that analyze code, save build artifacts, deploy, and more:
https://docs.microsoft.com/azure/devops/pipelines/languages/javascript


```YAML
trigger:
- iac-implementation

variables:

  # Azure Resource Manager connection created during pipeline creation
  azureSubscription: '<Your subscription ID>'

  # Function app name
  functionAppName: '<Function App Name>'

  # Environment name
  environmentName: '<Function App Name>'
  system.debug: true

  # Agent VM image name
  vmImageName: 'ubuntu-latest'

stages:
- stage: Build
  displayName: Build stage
  jobs:
  - job: Build
    displayName: Build
    pool:
      vmImage: $(vmImageName)

    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: '18.x'
      displayName: 'Install Node.js'

    - script: |
        cd qrCodeGenerator
        npm install
        npm run build --if-present
        npm run test --if-present
      displayName: 'Prepare binaries'

    - task: CopyFiles@2
      inputs:
        SourceFolder: '$(System.DefaultWorkingDirectory)/qrCodeGenerator/GenerateQRCode/'
        Contents: '**'
        TargetFolder: '$(System.DefaultWorkingDirectory)/qrCodeGenerator/'
    - task: ArchiveFiles@2
      displayName: 'Archive files'
      inputs:
        rootFolderOrFile: '$(System.DefaultWorkingDirectory)/qrCodeGenerator/'
        includeRootFolder: false
        archiveType: zip
        archiveFile: $(Build.ArtifactStagingDirectory)/qrCodeGenerator/$(Build.BuildId).zip
        replaceExistingArchive: true

    - upload: $(Build.ArtifactStagingDirectory)/qrCodeGenerator/$(Build.BuildId).zip
      artifact: drop

- stage: Deploy
  displayName: Deploy stage
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: Deploy
    displayName: Deploy
    environment: $(environmentName)
    pool:
      vmImage: $(vmImageName)
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureFunctionApp@2
            inputs:
              connectedServiceNameARM: '<Your service connection>'
              appType: 'functionApp'
              appName: '$(functionAppName)'
              package: '$(Pipeline.Workspace)/drop/$(Build.BuildID).zip'
              deploymentMethod: 'zipDeploy'
```

scripting languages


Capgemini

# Azure Advisor Azure cost management Azure monitor and metrics help in checking and analyzing cost and cloud optimization activities

Send emails in pipeline when job failed
```YAML
- task: SendEmail@1
  displayName: 'Send an email with subject Job A failed!'
  inputs:
    To: 'user@test.com'
    From: 'test@test.com'
    Subject: 'Job A failed!'
    SmtpServer: 'my smtp server'
  condition: failed()

```




Cognizant interview

# Modules
templates in terraform
resource life cycle how to ignore condition
learn how to right modules

Here are some expert-level scenario-based Terraform module interview questions to test deep understanding:
# 1. Handling Provider API Rate Limits
## Scenario: You are deploying infrastructure using Terraform, but the cloud provider imposes API rate limits, causing failures. How would you handle this?

When deploying infrastructure using Terraform in Azure, API rate limits can cause failures if too many requests are sent in a short period. Azure imposes throttling limits on Resource Manager API calls, which can lead to errors like 429 Too Many Requests.

Strategies to Handle API Rate Limits in Azure Terraform

1. Use -parallelism to Reduce Concurrent Requests
Terraform executes multiple operations in parallel by default. You can limit parallel execution to reduce API calls.

terraform apply -parallelism=5


This ensures Terraform only makes 5 concurrent API requests instead of the default 10.

2. Implement time_sleep to Introduce Delays
You can use the time_sleep resource to pause execution between resource creations.

```hcl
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
```
This ensures Terraform waits 5 seconds before creating the VM, reducing API pressure.

3. Split Terraform State into Smaller Modules

Instead of managing hundreds of resources in one Terraform state, break them into smaller modules.
```hcl
module "network" {
  source = "./modules/network"
}

module "compute" {
  source = "./modules/compute"
}

```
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

Recovering a corrupted Terraform state file in Azure without a backup requires a strategic approach. Here’s how you can restore your infrastructure:
1. Attempt to Pull the Latest State
If your Terraform state is stored remotely in Azure Blob Storage, try retrieving the latest valid state:
terraform state pull > backup.tfstate


This command fetches the latest state from the backend and saves it locally.
2. Restore from Azure Blob Storage Versioning
If Blob versioning is enabled, you can restore a previous version:
- List available versions:az storage blob list --container-name terraform-state --account-name myaccount

- Restore the last valid version:az storage blob copy start --destination-blob terraform.tfstate --destination-container terraform-state --source-uri <previous_version_url>


3. Manually Reconstruct the State
If the state file is completely lost:
- Identify existing resources using Azure CLI:az resource list --resource-group my-resource-group

- Re-import resources into Terraform:terraform import azurerm_virtual_machine.example /subscriptions/<sub_id>/resourceGroups/<rg>/providers/Microsoft.Compute/virtualMachines/<vm_name>
Repeat this for all resources.

4. Remove Corrupted Resources and Reapply
If only certain resources are affected:
terraform state rm azurerm_storage_account.example
terraform apply


This removes the broken resource from state and recreates it.
5. Use Terraform Debugging
Enable debugging to analyze state corruption:
TF_LOG=DEBUG terraform plan


This helps identify issues within the state file.
For more details, check out [this guide](https://www.fosstechnix.com/terraform-state-file-corruption-recovery/) on Terraform state recovery. Would you like help implementing this in your project?

# 3. Migrating Terraform Backend
# Scenario: Your team wants to migrate Terraform state from local storage to remote backend (S3, Azure Blob, etc.). What steps would you take to ensure a smooth transition?


Migrating Terraform state from local storage to Azure Blob Storage ensures better collaboration, security, and disaster recovery. Here’s how you can do it smoothly:
1. Configure the Remote Backend in Azure
First, create an Azure Storage Account and a Blob Container to store the Terraform state.
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "my-resource-group"
    storage_account_name = "myterraformstorage"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
  }
}
```

This tells Terraform to store the state file in Azure Blob Storage instead of locally.
2. Initialize Terraform with Migration
Run the following command to migrate the state:
terraform init -migrate-state


This moves the existing local state to the Azure backend.
3. Verify the Migration
Check if the state file exists in Azure Blob Storage:
az storage blob list --container-name tfstate --account-name myterraformstorage


You should see terraform.tfstate in the output.
4. Lock State to Prevent Conflicts
Enable state locking using Azure Storage Account’s blob lease mechanism to prevent simultaneous updates.
5. Test Terraform Apply
Run:
terraform apply


Ensure Terraform correctly reads the state from Azure Blob Storage.
6. Backup the State File
Before migration, always create a backup:
cp terraform.tfstate terraform.tfstate.backup


For more details, check out [this guide](https://spacelift.io/blog/terraform-migrate-state) on Terraform state migration. Would you like help implementing this in your project?

# 4. Conditional Resource Creation
# Scenario: You need to create an Azure Storage Account only if a specific variable is set to true. How would you implement this using Terraform modules?

To conditionally create an Azure Storage Account in Terraform modules, you can use the count or for_each meta-arguments. These ensure the resource is only created when a specific variable is set to true.
Example Terraform Module
1. Define Variables
```hcl
variable "enable_storage" {
  description = "Enable Azure Storage Account"
  type        = bool
  default     = false
}

variable "resource_group_name" {
  description = "Name of the Azure Resource Group"
  type        = string
}

```
2. Conditional Resource Creation Using count
```hcl
resource "azurerm_storage_account" "example" {
  count               = var.enable_storage ? 1 : 0
  name                = "mystorageaccount"
  resource_group_name = var.resource_group_name
  location            = "East US"
  account_tier        = "Standard"
  account_replication_type = "LRS"
}
```

- If enable_storage is true, Terraform creates one storage account.
- If enable_storage is false, Terraform creates zero storage accounts.

3. Conditional Outputs
```hcl
output "storage_account_name" {
  value = var.enable_storage ? azurerm_storage_account.example[0].name : "Storage Disabled"
}
```
This ensures that if the storage account isn't created, Terraform returns "Storage Disabled" instead of an error.
4. Module Usage
```hcl
module "azure_storage" {
  source              = "./modules/storage"
  resource_group_name = "my-resource-group"
  enable_storage      = true
}
```

Alternative Approach: Using for_each
If you need multiple storage accounts dynamically:
```hcl
resource "azurerm_storage_account" "example" {
  for_each = var.enable_storage ? { "storage1" = "mystorageaccount" } : {}

  name                = each.value
  resource_group_name = var.resource_group_name
  location            = "East US"
  account_tier        = "Standard"
  account_replication_type = "LRS"
}
```
This method avoids indexing issues that count sometimes introduces.
Would you like help refining this further? 🚀 You can also check out [this Stack Overflow discussion](https://stackoverflow.com/questions/60231309/conditional-creation-of-a-resource-based-on-a-variable-in-tfvars) for more insights

# 5. Managing Multi-Environment Deployments
# Scenario: Your company has dev, staging, and production environments. How would you structure Terraform modules to ensure consistency while allowing environment-specific configurations?

Yes! Another approach is to use a single Terraform configuration with environment variables and input variables, instead of maintaining separate directories for each environment. Here’s how it works:
1. Parameterized Configuration Using Input Variables
Instead of having separate Terraform configurations for each environment, you use a single set of modules and pass environment-specific values via input variables.
```hcl
variable "environment" {}
variable "vm_size" {}
variable "resource_group_name" {}

module "network" {
  source              = "./modules/network"
  environment         = var.environment
}

module "compute" {
  source              = "./modules/compute"
  vm_size             = var.vm_size
  resource_group_name = var.resource_group_name
}

```
2. Define Environment Variables
You can specify values using environment-specific terraform.tfvars files:
Dev (dev.tfvars)

```hcl
environment          = "dev"
vm_size             = "Standard_DS1_v2"
resource_group_name = "dev-resource-group"


Staging (staging.tfvars)
environment          = "staging"
vm_size             = "Standard_DS2_v2"
resource_group_name = "staging-resource-group"


Prod (prod.tfvars)
environment          = "prod"
vm_size             = "Standard_DS3_v2"
resource_group_name = "prod-resource-group"
```

3. Use Environment Variables in CLI
Instead of manually editing files, you can apply different environments by using:
```hcl
terraform apply -var-file="dev.tfvars"
terraform apply -var-file="staging.tfvars"
terraform apply -var-file="prod.tfvars"

```
4. Dynamically Set Backend State
You can make the backend configuration dynamic using environment variables:
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "terraformstate"
    container_name       = "tfstate"
    key                  = "${var.environment}.terraform.tfstate"
  }
}
```

Advantages of This Approach
✅ Avoids duplicate code
✅ Centralized management of environments
✅ Consistent module usage across environments
✅ Easier maintenance and scalability
Would you like a comparison between this and the previous approach? Let me know how you’d like to refine it further!


# 6. Handling Secrets Securely
# Scenario: You need to pass sensitive credentials (like database passwords) to Terraform modules. How would you ensure they are securely managed?

Handling secrets securely in Terraform for Azure is critical to avoid exposing sensitive data like database passwords. Here are some best practices to ensure safe secret management:
Approach 1: Use Azure Key Vault
Azure Key Vault is a secure way to store and access secrets.
Steps to Integrate with Terraform
- Create an Azure Key Vault
```hcl
resource "azurerm_key_vault" "example" {
  name                        = "example-keyvault"
  location                    = "East US"
  resource_group_name         = "example-rg"
  sku_name                    = "standard"
  tenant_id                   = "YOUR_TENANT_ID"
}
```

- Store a secret in Azure Key Vault
```hcl
resource "azurerm_key_vault_secret" "example" {
  name         = "db-password"
  value        = "SuperSecurePassword"
  key_vault_id = azurerm_key_vault.example.id
}

```
- Retrieve the secret in Terraform
```hcl
data "azurerm_key_vault_secret" "db_password" {
  name         = "db-password"
  key_vault_id = azurerm_key_vault.example.id
}

output "db_password" {
  value = data.azurerm_key_vault_secret.db_password.value
  sensitive = true
}
```

✅ Secrets are securely stored in Key Vault, preventing exposure in Terraform files.

Approach 2: Use Environment Variables
Instead of hardcoding credentials, store secrets in environment variables.
Example
export TF_VAR_db_password="SuperSecurePassword"
```hcl

Then, use in Terraform:
variable "db_password" {
  type      = string
  sensitive = true
}
```

✅ Avoids storing passwords in Terraform state or source files.

Approach 3: Use Remote State with Encryption
Store Terraform state remotely in Azure Storage with encryption.
Example
```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "terraformsecure"
    container_name       = "tfstate"
    key                 = "prod.terraform.tfstate"
  }
}
```

✅ Ensures state files (which may contain secrets) are protected.

Approach 4: Use HashiCorp Vault
For more advanced use cases, HashiCorp Vault can securely manage secrets dynamically.
Would you like me to explore any of these in more depth? Let me know how you’d like to implement this in your environment!


# 7. Terraform Module Versioning
# Scenario: Your Terraform module is used across multiple projects, and you need to introduce breaking changes. How would you manage versioning to avoid disruptions?

To manage Terraform module versioning effectively while introducing breaking changes, you should follow a structured approach to minimize disruptions across multiple projects.
Approach: Using Version Constraints & Semantic Versioning
- Versioning Strategy- Use semantic versioning (MAJOR.MINOR.PATCH) for modules:- Major (X.0.0) → Breaking changes (structural modifications).
- Minor (X.Y.0) → Backward-compatible feature updates.
- Patch (X.Y.Z) → Bug fixes.


- Explicit Version Pinning in Projects- Each project using the module should specify an exact version or a range of versions in versions.tf:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0" # Allows updates within 3.x but prevents breaking changes in 4.x
    }
  }
}
```
- Module Version Constraints- In each project’s Terraform configuration, restrict versions using the source parameter:
```hcl
module "network" {
  source  = "git::https://github.com/org/terraform-azure-network.git?ref=v2.3.0"
}
- Or, if using Terraform Registry:
module "network" {
  source  = "app.terraform.io/org/network-module/azure"
  version = "~> 2.0" # Allows updates within 2.x but prevents breaking changes in 3.x
}
```


Handling Breaking Changes
When introducing major updates, follow these steps:
- Deprecation Notices- Announce upcoming breaking changes with documentation and migration guides.

- Maintain Older Versions- Keep prior versions accessible, allowing projects to transition gradually.

- Introduce a Compatibility Layer- Provide backward-compatible configurations for a limited time.

- Use Branching for Development- Manage updates in separate branches (v1.x, v2.x) before merging.

- Automated Testing Before Upgrade- Test new versions against multiple projects before rollout.



Example in Azure Context
Suppose you're managing an Azure Virtual Network (VNet) module with changes affecting subnets.
Older version (v1.0.0 - stable)

```hcl
variable "subnet_count" {
  default = 3
}

resource "azurerm_virtual_network" "example" {
  name                = "my-vnet"
  location            = "East US"
  resource_group_name = "example-rg"
  address_space       = ["10.0.0.0/16"]
}
```

New version (v2.0.0 - breaking change)
- Changes:- subnet_count is replaced with an explicit list of subnets.
- Breaking change requiring updates in all projects using v1.0.0.
```hcl

variable "subnets" {
  type = list(object({
    name           = string
    address_prefix = string
  }))
}

resource "azurerm_virtual_network" "example" {
  name                = "my-vnet"
  location            = "East US"
  resource_group_name = "example-rg"
  address_space       = ["10.0.0.0/16"]
}
```

- Mitigation:- Create a migration guide for users moving from subnet_count to subnets.
- Release v1.0.0 and v2.0.0 in different branches (v1.x and v2.x).
- Pin version constraints to prevent accidental upgrades.


By following these best practices, you ensure a smooth transition while keeping projects stable. Would you like additional guidance on a specific aspect?

# 8. Debugging Terraform Apply Failures
# Scenario: Terraform apply fails due to dependency issues between resources. How would you debug and resolve this?

Debugging Terraform apply failures due to resource dependencies requires a systematic approach. Here's a real-world example in Azure and how to resolve it.

Scenario: Terraform Apply Fails Due to Resource Dependencies
You're provisioning an Azure Virtual Machine (VM) and an Azure Storage Account. The VM requires the storage account to exist first, but Terraform fails due to a dependency issue.
Terraform Code (Before Fix)
```hcl
resource "azurerm_storage_account" "example" {
  name                     = "examplestoracc"
  resource_group_name      = "example-rg"
  location                 = "East US"
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_virtual_machine" "example" {
  name                  = "examplevm"
  resource_group_name   = "example-rg"
  location              = "East US"
  vm_size               = "Standard_DS1_v2"
}
```

🛑 Issue: The VM relies on the storage account, but Terraform doesn't recognize this dependency. Terraform applies resources in parallel, causing failures when VM creation starts before the storage account exists.

Step-by-Step Debugging & Resolution
1️⃣ Identify the Root Cause
Run Terraform with debug logs:

TF_LOG=DEBUG terraform apply


Or, visualize dependencies:
terraform graph | dot -Tpng > graph.png


This will help identify missing dependencies.
2️⃣ Explicitly Define Dependencies Using depends_on
Modify the VM resource to explicitly depend on the storage account:
```hcl
resource "azurerm_virtual_machine" "example" {
  name                = "examplevm"
  resource_group_name = "example-rg"
  location            = "East US"
  vm_size             = "Standard_DS1_v2"

  depends_on = [azurerm_storage_account.example]
}
```

✅ Now, Terraform waits for the storage account before provisioning the VM.
3️⃣ Ensure Proper Resource Referencing
Instead of hardcoding values, reference resources properly:
```hcl
resource "azurerm_virtual_machine" "example" {
  name                = "examplevm"
  resource_group_name = azurerm_storage_account.example.resource_group_name
  location            = azurerm_storage_account.example.location
}

```
✅ Terraform understands the resource relationship, reducing dependency conflicts.
4️⃣ Apply Incrementally (If Needed)
Run Terraform in smaller steps:
```hcl
terraform apply --target=azurerm_storage_account.example
terraform apply --target=azurerm_virtual_machine.example
```

This helps when debugging complex configurations.

Final Thoughts
✅ Use depends_on wisely
✅ Run terraform graph to visualize dependencies
✅ Use proper resource referencing (azurerm_storage_account.example.resource_group_name)
✅ Apply resources incrementally if necessary
Would you like me to help troubleshoot a specific error message you encountered?


# 9. Implementing Terraform CI/CD Pipelines
# Scenario: Your team wants to integrate Terraform into a CI/CD pipeline for automated deployments. What best practices would you follow?

Integrating Terraform into a CI/CD pipeline enables automated infrastructure provisioning, updates, and management. Here’s a best practice approach with an example using GitHub Actions & Azure.

Best Practices for Terraform CI/CD Pipelines
✅ Use Remote State → Store Terraform state files in Azure Storage
✅ Use Environment Variables → Secure credentials & configurations
✅ Implement Code Validation → terraform fmt & terraform validate
✅ Use PR-Based Workflows → Approve changes before applying
✅ Automate Plan & Apply → Run terraform plan for validation, then terraform apply in production
✅ Implement Secret Management → Use Azure Key Vault or GitHub Secrets

Example: Terraform CI/CD Pipeline Using GitHub Actions & Azure
1. Create .github/workflows/terraform.yml
name: Terraform CI/CD Pipeline
```YML
on:
  push:
    branches:
      - main

jobs:
  terraform:
    name: Deploy Infrastructure
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Install Terraform
        uses: hashicorp/setup-terraform@v1

      - name: Initialize Terraform
        run: terraform init

      - name: Validate Terraform Code
        run: terraform validate

      - name: Terraform Plan
        run: terraform plan

      - name: Terraform Apply (Only on `main`)
        if: github.ref == 'refs/heads/main'
        run: terraform apply -auto-approve

```
2. Secure Secrets Using GitHub
Store sensitive credentials like Azure Service Principal in GitHub Secrets:
```YAML
AZURE_CLIENT_ID=your-client-id
AZURE_TENANT_ID=your-tenant-id
AZURE_SUBSCRIPTION_ID=your-subscription-id


Then, access them in the pipeline:
      - name: Set Environment Variables
        run: |
          echo "ARM_CLIENT_ID=${{ secrets.AZURE_CLIENT_ID }}" >> $GITHUB_ENV
          echo "ARM_TENANT_ID=${{ secrets.AZURE_TENANT_ID }}" >> $GITHUB_ENV

```
```hcl
3. Store Terraform State in Azure
Modify the backend configuration:
terraform {
  backend "azurerm" {
    resource_group_name   = "terraform-state-rg"
    storage_account_name  = "terraformstorage"
    container_name        = "tfstate"
    key                   = "terraform.tfstate"
  }
}
```

4. Manual Approval for Production
- Use GitHub Environments or Terraform Cloud to allow manual approvals before applying changes.


Final Thoughts
✅ Automates deployments securely
✅ Ensures validation before applying changes
✅ Uses remote state for consistency
✅ Enhances security with secret management
Would you like guidance on integrating with another CI/CD tool like Azure DevOps or GitLab? Let me know!


# 10. Handling Drift Detection
# Scenario: Some infrastructure changes were made manually outside Terraform. How would you detect and reconcile these changes?
# For more detailed answers, check out [this resource](https://livingdevops.com/devops/20-scenario-based-terraform-questions-with-answers-for-devops-interviews/) and [this guide](https://geekflare.com/cloud/terraform-interview-questions-and-answers/). Would you like me to dive deeper into any of these scenarios?


Handling drift detection in Terraform is crucial when changes are made outside of Terraform, such as manual updates via the Azure portal. Detecting and reconciling these changes ensures infrastructure consistency.

Approach: Detect & Reconcile Drift
Terraform does not automatically detect drift, but you can identify and correct it using terraform plan and terraform refresh.
Step 1: Detect Drift Using terraform plan
Run the following command to compare the current state with Terraform configurations:
terraform plan -out=tfplan


✅ Terraform will show differences if changes were made outside its control.
Example Drift Detection Output
Suppose you manually changed the VM size in the Azure portal from Standard_DS1_v2 to Standard_DS2_v2. Running terraform plan shows:
~ azurerm_virtual_machine.example
    vm_size: "Standard_DS1_v2" => "Standard_DS2_v2"


📌 Terraform detects drift since the VM size differs from what’s declared.

Step 2: Refresh State with terraform refresh
Update Terraform’s state file to reflect the actual infrastructure:
terraform refresh


✅ This updates Terraform’s internal state without modifying infrastructure.

Step 3: Decide Whether to Revert or Accept the Drift
- To revert drift: Run terraform apply to restore the declared configuration:terraform apply -auto-approve

- To accept the drift: Update the Terraform configuration file to match the new state.


Automating Drift Detection
Integrate Terraform drift detection into CI/CD:
```YAML
jobs:
  detect-drift:
    runs-on: ubuntu-latest
    steps:
      - name: Terraform Plan
        run: terraform plan
```

✅ This flags unexpected infrastructure changes.
Would you like an automated drift reconciliation strategy for production environments

# lifecycle Ignore change 

In Terraform, the ignore_changes lifecycle rule is used when you want Terraform to ignore modifications to specific resource attributes that may change outside Terraform. This is useful when certain properties are managed manually or modified by Azure and should not trigger unnecessary updates.

Example Use Case in Azure
Scenario:
You are deploying an Azure Virtual Machine (VM), but the public IP address is dynamically allocated by Azure. If you don't use ignore_changes, Terraform will detect it as a difference every time and try to reapply the configuration.

Terraform Code Without ignore_changes (Problem)

```hcl
resource "azurerm_public_ip" "example" {
  name                = "example-pip"
  location            = "East US"
  resource_group_name = "example-rg"
  allocation_method   = "Dynamic"
}
```

🔴 Issue: The IP changes every time Terraform runs. Terraform will try to reapply the configuration, even though this behavior is expected.

Using ignore_changes to Fix This
Modify the resource to ignore changes to the ip_address field:
```hcl
resource "azurerm_public_ip" "example" {
  name                = "example-pip"
  location            = "East US"
  resource_group_name = "example-rg"
  allocation_method   = "Dynamic"

  lifecycle {
    ignore_changes = [ip_address]
  }
}
```

✅ Now, Terraform will NOT attempt to overwrite the IP address if Azure changes it.

Other Use Cases in Azure
- Managed Passwords or Access Keys- Some services generate passwords or keys dynamically, and you don’t want Terraform to override them.
lifecycle {
  ignore_changes = [admin_password]
}

- Auto-Scaling Properties- If an Azure VM Scale Set is manually scaled outside Terraform, you can prevent Terraform from resetting it:
lifecycle {
  ignore_changes = [instance_count]
}

- Azure Tags Updated Outside Terraform- If tags are modified by another process (e.g., Azure Policy), ignore changes to prevent conflicts.
lifecycle {
  ignore_changes = [tags]
}



Key Takeaways
✅ Use ignore_changes when Azure modifies a property dynamically.
✅ Prevents Terraform from unnecessary reapplications.
✅ Ideal for cases like IP addresses, auto-scaling, passwords, or externally managed tags.
Would you like an advanced example on handling auto-scaling in Terraform? Let me know!

ere’s an example of how you can roll back a deployment using Azure Artifacts in Azure Pipelines.
Step 1: Publish Artifacts for Each Deployment
Each successful deployment should store its artifacts in Azure Artifacts so they can be used for rollback.
```YAML
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

steps:
- script: dotnet build
  displayName: 'Build the project'

- script: dotnet pack --output $(Build.ArtifactStagingDirectory)
  displayName: 'Package the project'

- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: '$(Build.ArtifactStagingDirectory)'
    artifactName: 'release-artifact'

```
Step 2: Rollback Using Previous Artifacts
If a deployment fails, you can redeploy a previous artifact stored in Azure Artifacts.
```YAML
trigger:
- none

pool:
  vmImage: 'ubuntu-latest'

steps:
- task: DownloadBuildArtifacts@0
  inputs:
    buildType: 'specific'
    buildVersionToDownload: 'lastSuccessful'
    artifactName: 'release-artifact'
    targetPath: '$(Build.ArtifactStagingDirectory)'

- script: dotnet restore --source $(Build.ArtifactStagingDirectory)
  displayName: 'Restore previous successful deployment'

- script: dotnet publish -o $(Build.ArtifactStagingDirectory)
  displayName: 'Redeploy previous version'

```
Alternative: Automatic Rollback
You can automate rollback by checking if the deployment fails and triggering a rollback.
```YAML
jobs:
- job: Deploy
  steps:
  - script: dotnet publish
    displayName: 'Deploy new version'
  - task: PowerShell@2
    condition: failed()
    script: |
      Write-Host "Deployment failed! Rolling back..."
      az pipelines run --name 'RollbackPipeline'

```

For more details, check out [this guide](https://stackoverflow.com/questions/62071863/how-to-rollback-to-previous-build-in-azure-devops-using-yaml) and [this article](https://autosysops.com/blog/automatic-rollback-for-azure-deploy-with-pipeline). Would you like help integrating this into your pipeline?Q2. Explain the difference between Azure Load Balancer and Azure Application Gateway.
[Azure Load Balancer](https://www.scholarhat.com/tutorial/azure/azure-load-balancer#:~:text=Azure%20Load%20Balancer%20is%20a%20cloud%20service%20that%20automatically%20distributes,to%20provide%20optimal%20resource%20management.) and Azure Application Gatewayare both services that help distribute network traffic, but they have different uses.

Factor	Azure Load Balancer	Azure Application Gateway
Function	Distributes traffic based on IP address and port number.	Routes traffic based on URL, hostname, or HTTP headers.
Works At	Network Level (Layer 4 - TCP/UDP)	Application Level (Layer 7 - HTTP/HTTPS)
Purpose	Spreads traffic based on IP address and port	Routes web traffic and secures websites
Use Cases	Best for general traffic like database servers, VMs, and gaming servers	Best for web applications needing SSL termination and security
Security	No security features	Has a built-in Web Application Firewall (WAF)
SSL Termination	Does not support SSL termination.	Supports SSL termination, making HTTPS traffic management easier.























