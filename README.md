This project uses a hub-and-spoke multi-account AWS architecture to automate EC2 disk usage collection and dashboard creation.


Architecture & Workflow

• Hub-and-Spoke Setup. A central AWS Hub Account running Ansible Tower orchestrates tasks across multiple target accounts (AWS Spoke Account A, Spoke Account B, etc.).

• Cross-Account IAM Authentication. Ansible Tower uses an AnsibleTowerHubRole to assume an AnsibleSpokeExecutionRole in each spoke account via AWS STS (sts:AssumeRole).

• Agentless Execution via SSM. Once authenticated, the hub communicates with AWS Systems Manager (SSM) Session Manager and AWS APIs in the spoke accounts to inspect target EC2 Instances without needing SSH keys or direct inbound network access.


![Project Screenshot](ArchitectureDiagram.jpg)
