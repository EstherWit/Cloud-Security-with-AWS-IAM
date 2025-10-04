
[README (1).md](https://github.com/user-attachments/files/22695937/README.1.md)
<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-iam)

**Author:** Esther Moaweni  
**Email:** moaweniesther@gmail.com

---

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

In this project, I will demonstrate how to use IAM roles and policies to control who has access to an EC2 instance. I’m doing this project to learn how to manage permissions, improve security, and apply the principle of least privilege in AWS.

### Tools and concepts

Services I used were: AWS IAM, Amazon EC2, and the IAM Policy Simulator.
Key concepts I learnt include: creating IAM users and groups, attaching and testing IAM policies, using resource tags for access control and enforcing least privilege with explicit denies.

### Project reflection

This project took me approximately 2–3 hours to complete.
The most challenging part was understanding how tag-based conditions work in IAM policies and testing them correctly in the simulator.
It was most rewarding to see the policy enforce least privilege by allowing actions only on development resources while protecting production.

---

## Tags

Tags are...

The tag I’ve used on my EC2 instances is called... The value I’ve assigned for my instances are...

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

An IAM policy is a rule for who can do what with your AWS resources. It's all about giving permissions to IAM users, groups, or roles, saying what they can or can't do on certain resources, and when those rules kick in.

### The policy I set up

For this project, I’ve set up a policy using IAM that defines specific permissions and attaches it to a role, which is then assigned to the EC2 instance.

I’ve created a policy that allows full EC2 access only to resources tagged with Env=development.
It also grants describe permissions so users can view all EC2 resources.
Finally, it denies creating or deleting tags to prevent privilege escalation.

### When creating a JSON policy, you have to define its Effect, Action and Resource.

Effect: Defines whether the statement allows or denies the action.
Action: Specifies the AWS service operations (like ec2:StartInstances) the policy applies to.
Resource: Identifies the specific AWS resources (like an EC2 instance, S3 bucket, etc.) the action is applied to.

---

## My JSON Policy

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_1c864649)

---

## Account Alias

An Account Alias is a friendly name for your AWS account that you can use instead of your account ID (which is usually a bunch of digits) to sign in to the AWS Management Console.

Creating an account alias took me just a few steps. Now, my new AWS console sign-in URL is 'https://nextwork-alias-esther.signin.aws.amazon.com/console'

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### Users

AM users are individual identities in AWS created to represent a person or application.
They have their own credentials (username, password, and/or access keys) for accessing AWS.

### User Groups

An IAM user group is a collection of IAM users. It allows you to manage permissions for all the users in your group at the same time by attaching policies to the group rather than individual users.

I attached the policy I created to this user group, which means all members of the group automatically inherit those permissions.

---

## Logging in as an IAM User

The first way is to send the new user their AWS console username and temporary password so they can log in and set their own password.

The second way is to share the AWS account alias sign-in URL along with their credentials, making it easier for them to access the correct account directly.

Once I logged in as my IAM user, I noticed the AWS console treats you as starting from scratch.
This is because IAM users have their own separate permissions and resources, independent of the root account.

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

I tested my JSON IAM policy by performing actions on two EC2 instances: one development and one production.
I successfully stopped the development instance because it matched the Env=development tag.


### Stopping the production instance

When I tried to stop the production instance, I was denied access. This was because the IAM policy only allows EC2 actions on resources tagged with Env=development.


![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_0e7a9d6a)

---

## Testing IAM Policies

### Stopping the development instance

Next, when I tried to stop the development instance, I was denied access to the production instance, which confirmed that the policy correctly restricted actions on untagged or production resources.

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_1811801c)

---

## The IAM Policy Simulator

The IAM Policy Simulator is a tool provided by AWS to test and troubleshoot IAM policies without affecting real resources.
It’s useful for verifying which actions a user or group is allowed or denied before applying policies in production.

### How I used the simulator

I tested for both StopInstances and DeleteTags in the IAM Policy Simulator.
The result for StopInstances was initially denied, 
I had to adjust the input by adding development under 'ec2:resourcetag/env', and then the simulation returned allowed.
The result for DeleteTags was correctly denied, confirming the policy works as intended.

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-security-iam_069d8a621)

---

---
