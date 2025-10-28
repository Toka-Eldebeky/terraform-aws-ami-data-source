# Terraform: Using AWS Data Sources to Fetch AMI Information

## 📖 Introduction

This Terraform exercise demonstrates how to use **AWS data sources** to retrieve the **most recent Ubuntu Amazon Machine Image (AMI)** and use it to launch an **EC2 instance**.
The task aims to strengthen your understanding of Terraform data sources, outputs, and resource dependencies.

---

## 🎯 Objectives

By completing this exercise, you will:

* Define an **AWS data source** to fetch the latest Ubuntu AMI.
* Create an **output variable** to display the retrieved AMI ID.
* Launch an **EC2 instance** using the AMI ID from the data source.
* Configure the instance’s **root block device** with the following properties:

  * Volume size: `10`
  * Volume type: `gp3`
  * Delete on termination: `true`

---

## 🧩 Prerequisites

* [Terraform](https://developer.hashicorp.com/terraform/downloads) installed.
* An [AWS account](https://aws.amazon.com/free/) with credentials configured locally.
* IAM permissions to launch EC2 instances.
* Basic understanding of Terraform commands (`init`, `plan`, `apply`, `destroy`).

---

## ⚙️ Configuration Overview

1. **Data Source**
   Retrieve the most recent Ubuntu AMI for your region:

   ```hcl
   data "aws_ami" "ubuntu" {
     most_recent = true
     owners      = ["099720109477"]

     filter {
       name   = "name"
       values = ["ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*"]
     }
   }
   ```

2. **Output Variable**
   Print the retrieved AMI ID:

   ```hcl
   output "ubuntu_ami_id" {
     value = data.aws_ami.ubuntu.id
   }
   ```

3. **EC2 Instance**
   Launch an instance using the AMI:

   ```hcl
   resource "aws_instance" "ubuntu_instance" {
     ami           = data.aws_ami.ubuntu.id
     instance_type = "t2.micro"

     root_block_device {
       volume_size           = 10
       volume_type           = "gp3"
       delete_on_termination = true
     }

     tags = {
       Name = "Ubuntu-Instance"
     }
   }
   ```

---

## 🚀 Deployment Steps

```bash
terraform init
terraform plan
terraform apply
```

To destroy resources when done:

```bash
terraform destroy
```

---

## 🔗 Useful Resources

* [AWS AMI Data Source Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami)
* [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest)

---

## 🧑‍💻 Author

**Toka El-Debeky**
Full Stack & Cloud Engineer
[LinkedIn](https://www.linkedin.com/in/toka-el-debeky-914595256) | [GitHub](https://github.com/Toka-Eldebeky)
