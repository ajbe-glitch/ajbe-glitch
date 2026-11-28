# Project
How I created and connected to a EC2 instance using terraform on ubuntu
# Creating AWS Infrastructure with Terraform on Ubuntu

## Project goal

I used Terraform to create and manage an Ubuntu EC2 instance on AWS.
I then expanded the configuration to create a new VPC and replace the
original instance with one in the new network.

This project helped me understand how infrastructure as code works:
I describe the infrastructure I want in configuration files, review
Terraform's proposed changes, and apply them.

I followed a guided tutorial and used documentation and assistance
to understand the configuration and troubleshoot errors.

## 1. Setting up Terraform and VS Code

I installed Terraform inside my Ubuntu environment on Windows.

Following HashiCorp's Ubuntu installation instructions, I added its
package-signing key and official APT repository, then installed Terraform:

```bash
sudo apt update
sudo apt install terraform
```

These installation commands require the HashiCorp repository to have
been configured first.

I checked the installation with:

```bash
terraform version
```

Installation reference:
https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli

I used Visual Studio Code as my text editor and its WSL extension
to work with files inside Ubuntu.

From my project directory in the Ubuntu terminal, I opened VS Code:

```bash
cd ~/learn-terraform-aws
code .
```

The dot means "the current directory".

VS Code lets me edit the files, while Terraform runs in Ubuntu and
reads those saved files. I learned to save changes with Ctrl+S before
running Terraform commands.

## 2. Prerequisites and AWS access

My setup required:

- An AWS account.
- Terraform installed in Ubuntu.
- AWS credentials with permission to manage the resources in this lab.
- The AWS CLI for configuring and checking authentication.
- VS Code for editing the configuration.

I configured my AWS credentials separately from the Terraform code.
An AWS access key ID and secret access key are different from an
AWS console sign-in password.

I used the following commands to inspect my configuration and check
which AWS identity my terminal was using:

```bash
aws configure list
aws sts get-caller-identity
```

My AWS provider was configured to use the eu-north-1 region.

## 3. Creating the configuration files

I created the Terraform files in the same project directory and added
the configuration needed for each part of the project.

| File | Purpose |
|---|---|
| `terraform.tf` | Declares Terraform version requirements and the required provider, including its source and version constraints. |
| `main.tf` | Contains the AWS provider configuration, AMI lookup, EC2 resource and, later, the VPC module. |
| `variables.tf` | Defines inputs that let me customise the configuration. |
| `outputs.tf` | Defines information Terraform should expose about the infrastructure. |

These files use Terraform's configuration language, based on HCL,
rather than Python.

Terraform reads the `.tf` files in this directory together. Splitting
the configuration across files helps me organise it; they are not
separate scripts that I run one at a time.

## 4. Understanding the blocks in main.tf

### Provider block

The `provider "aws"` block configures the AWS provider, which Terraform
uses to communicate with AWS.

The `region` setting specifies where the regional resources will
be managed.

### Data block

The `data "aws_ami" "ubuntu"` block looks up an existing Ubuntu AMI.
It does not create the AMI.

- `filter` narrows the search to images matching the specified criteria.
- `owners` restricts the search to the specified publisher.
- `most_recent = true` selects the newest image among those matches.

The EC2 resource references the result through:

```hcl
ami = data.aws_ami.ubuntu.id
```

### Resource block

The `resource "aws_instance" "app_server"` block describes the EC2
instance I want Terraform to manage.

It includes settings such as the AMI, instance type and tags.

The `Name` tag gives the instance a useful label in AWS. The Terraform
label `app_server` identifies the resource within my configuration.

## 5. Initialising, planning and applying

I used these commands from the project directory:

```bash
terraform init
terraform plan
terraform apply
```

- `terraform init` prepares the directory and installs required providers
  and referenced modules.
- `terraform plan` previews the changes without making them.
- `terraform apply` shows a plan and asks for approval before carrying
  out the changes.

I learned to read what Terraform intends to add, change or destroy
before approving an apply.

Editing and saving a file does not immediately change anything in AWS.

## 6. Adding a VPC module and replacing the instance

I later added a `module` block to `main.tf` to create a new VPC and
its networking resources.

A module is a reusable collection of Terraform configuration. It lets
me use an existing implementation instead of writing every networking
resource individually.

The module source and version:
source  = "terraform-aws-modules/vpc/aws"
version = "5.19.0"

I also updated the EC2 resource to reference the subnet and security
group provided by the module. Adding the VPC module alone would not
place my existing instance into that VPC.

After adding the module, I ran `terraform init` again to download it,
then reviewed the proposed changes.

For this change, Terraform identified that the original EC2 instance
needed to be replaced. After I approved the apply, it removed the old
instance and created a replacement in the new network.

It did not move the old instance between VPCs or log into the new
instance. It provisioned the replacement and updated its state to
track it.

## 7. Understanding Terraform state

Terraform state links the resources in my configuration to the actual
resources it manages in AWS.

When planning, Terraform normally checks the current resources through
the provider and compares them with my desired configuration.

This explains how it can recognise existing resources and determine
what needs to change.

The state is different from my `.tf` files:

- Configuration describes what I want.
- State records the resources Terraform is managing.

I need to preserve the state while managing the project and keep it
out of Git because it can contain sensitive information.

## 8. Using variables and outputs

### Variables

A `variable` block defines an input, such as an instance name or type.

I can reference an input using syntax such as:

```hcl
instance_type = var.instance_type
```

Variables make the configuration easier to customise without changing
the resource definition each time.

A variable can have a description, a type and an optional default value.

### Outputs

An `output` block exposes a useful value from the configuration,
such as an instance's private DNS hostname.

Outputs help me retrieve information about the infrastructure without
searching for it manually in the AWS console.

I can inspect the saved output values with:

```bash
terraform output
```

Variables provide inputs to the configuration; outputs expose results.

## 9. Destroying resources versus commenting out a resource

I learned that these actions affect the configuration differently.

### Running terraform destroy

```bash
terraform destroy
```

By default, this proposes deleting all resources managed in the
current Terraform workspace/state.

It does not delete my `.tf` configuration files. If I keep the
configuration, a later `terraform apply` can recreate the resources.

It does not delete unrelated resources elsewhere in my AWS account.

### Commenting out a resource block

Commenting out an entire resource block removes it from the active
configuration.

If Terraform still tracks that resource in state, a normal plan will
propose deleting it because it is no longer requested.

The resource is not deleted just because I comment out the code.
Deletion happens when I apply and approve the relevant plan.

I also need to update any remaining references to that resource,
such as output values, or the configuration may be invalid.

If I leave the block commented out after deletion, a later apply
will not recreate it.

## Troubleshooting

Through troubleshooting, I realized what type of aws credentials I needed after
seeing the terraform apply command not working and displaying an error relating to 
the credentials.

And when the instance type differed with the one on the code from the tutorial 
and my correction following that.

## 10. HCP Terraform: postponed

I attempted to create an HCP Terraform organisation, but my new
account displayed this error:

"Free tier organizations created by user limit reached."

No organisations were visible in my account.

I have postponed the HCP section. I have not added a `cloud` block,
migrated my state or completed remote runs.

My Terraform project currently uses local execution and local state.

## 11. Current cleanup status

[Add the actual result here: are the lab resources still present,
or has terraform destroy completed successfully?]

I will keep my project files so I can repeat the exercise later.
I will not assume that closing VS Code or the terminal removes
the AWS resources.
