# # 🏗️ Terraform-AWS-mfa

<p align="center">
  <img src="https://img.shields.io/badge/Terraform-Module-6610f2?style=for-the-badge&logo=terraform&logoColor=white"/>
  <img src="https://img.shields.io/github/stars/yrahul05/terraform-aws-mfa?style=for-the-badge"/>
</p>


> A clean and opinionated Terraform module by **[Rahul Yadav](https://github.com/yrahul05)**  
> To use this module, include it in your Terraform configuration file and provide the required input variables. Below is an example of how to use the module:
---

👤 ABOUT ME

Rahul Yadav  
Certified Cloud & DevOps Engineer

## 🔗 Links

### Personal Profiles
> **GitHub:** [https://github.com/yrahul05](https://github.com/yrahul05)  
> **LinkedIn:** [https://www.linkedin.com/in/rahulyadavdevops/](https://www.linkedin.com/in/rahulyadavdevops/)  
> **Upwork:** [https://www.upwork.com/freelancers/~0183ad8a41e8284283](https://www.upwork.com/freelancers/~0183ad8a41e8284283)

---
## 🌟 Features

- ✅ Enables and manages **AWS Multi-Factor Authentication (MFA)** for IAM users
- ✅ Supports both **virtual MFA devices** (Google Authenticator, Authy) and **hardware MFA tokens**
- ✅ Automatically configures **MFA-enabled IAM policies** for secure access control
- ✅ Supports **console login**, **CLI**, and **API-level** MFA authentication mechanisms
- ✅ Integrates seamlessly with **IAM Users**, **IAM Groups**, and **IAM Roles**
- ✅ Optional enforcement of **root account MFA** for maximum security
- ✅ Supports **MFA-protected API operations** to prevent unauthorized sensitive actions
- ✅ Enables tagging and naming conventions through the **Labels module**
- ✅ Follows AWS best practices for **identity security**, **compliance**, and **least privilege**
- ✅ Fully compatible with other **yrahul05 Terraform IAM modules**
---

# Example : mfa
```hcl
module "mfa" {
  source      = "git::https://github.com/yrahul05/terraform-aws-mfa.git?ref=v1.0.0"
  name        = "mfa1"
  environment = "test"
  users       = []
  groups      = []

}

```
### 🔐 Outputs (AWS MFA Module)

| Name                      | Description                                                                           |
|---------------------------|----------------------------------------------------------------------------------------|
| `user_name`               | The **IAM user name** for whom MFA has been enabled.                                  |
| `mfa_enabled`             | Shows whether **MFA is enabled** (`true/false`) for the user.                         |
| `mfa_device_serial`       | The **serial number** of the assigned MFA device (virtual or hardware).               |
| `mfa_device_type`         | The type of the MFA device (**virtual** or **hardware token**).                       |
| `mfa_status`              | The current **status of MFA configuration** for the IAM user.                         |
| `policy_arn`              | The ARN of the **MFA-enforced IAM policy** attached to the user.                      |
| `attached_policies`       | A list of all **IAM policy ARNs** attached to the user for MFA enforcement.           |
| `user_arn`                | The **ARN of the IAM user** with MFA enabled.                                         |
| `login_profile_status`    | Indicates whether the **login profile** exists (`true/false`) for console access.     |
| `access_key_status`       | Indicates whether the user’s **access keys** are active and MFA-protected.            |
| `tags`                    | A mapping of **tags** assigned to the IAM user and MFA resources.                     |


### ☁️ Tag Normalization Rules (AWS)

| Cloud | Case      | Allowed Characters | Example                            |
|--------|-----------|------------------|------------------------------------|
| **AWS** | TitleCase | Any              | `Name`, `Environment`, `CostCenter` |


## 💙 Maintained by Rahul Yadav
Helping teams build stable, scalable and consistent cloud infrastructure.

---
