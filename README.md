# Terraform_user_count_index_creation

## Create multiple IAM users with `count.index` (Terraform)

This exercise shows how to create **multiple AWS IAM users** using Terraform’s `count` and `count.index`.

### Key idea
Terraform will create one IAM user per item in your list:
- `count` tells Terraform **how many** users to create
- `count.index` selects the **correct username** from the list for each created resource (index starts at `0`)

---

## Before you apply
✅ **Make sure your user list is final before running `terraform apply`.**

Because `count` is index-based, removing or reordering names later can cause Terraform to destroy and recreate users.

If you need to change the list after creating users, one simple approach is:
1. `terraform destroy -auto-approve`
2. update your list
3. `terraform apply -auto-approve`

> Note: A better long-term approach for frequently changing lists is `for_each`, but that’s outside the scope of this exercise.

---

## Example (User list in Terraform)
<img width="1145" height="321" alt="image" src="https://github.com/user-attachments/assets/41c7b3aa-5ce4-4977-b610-d2cd7228f40e" />

---

## Result (Users created in AWS Console)
After applying, you should see the new IAM users in the AWS Console:

<img width="782" height="318" alt="image" src="https://github.com/user-attachments/assets/cc0a375e-8379-4a2c-a2c5-c3c4c2af117d" />

---

## Run the Terraform commands
From your project folder:

```bash
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
