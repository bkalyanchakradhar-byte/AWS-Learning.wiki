# Introduction to IAM

Core Components: AWS IAM consists of Users, groups, policies, and Roles.

• Bank Analogy: To explain access levels, the notes use a bank as an example:

    ◦ A User has access only to the service desk.

    ◦ An Employee has access only to the employee desk.

    ◦ A Manager has some access to entry into sensitive areas as well.

• **The Problem:** Without an authentication and authorization process, anyone with root access can perform any action, access any service, or even knowingly or unknowingly delete the database (DB) service.

• **The Solution:** AWS created IAM to solve these security and access control problems

# Authentication, Authorization, and Groups

• **Management Workflow:** An AWS admin or DevOps engineer creates an AWS account with root access. When a new employee joins, they are given access only to the services they require (read or write access).

• Policies: Access is granted by creating a User and applying Policies. For example, if a user has only "read access," they cannot delete anything.

• **IAM Definitions:**

    ◦ Users: Fall under the authentication part; the user requests access, but their actions are decided by policies that grant access to services.

    ◦ Groups: Used to improve efficiency by categorizing users with specific policies. Examples include groups for Dev, QA, and DB.

    ◦ Process: When a user joins a company, the admin determines which group they belong to, creates the user, and adds them to that specific group

# Roles

• Scenario for Roles: If a developer creates a DB service in AWS and an app in a private cloud, and a customer requests data, the request must go from the private cloud to the AWS DB service.

• Temporary Access: In such cases, a Role is created to access AWS because roles are temporary.

• Key Characteristics of Roles:

    ◦ They are similar to Users but are intended for temporary purposes.

    ◦ They are created to allow one AWS account to talk to another AWS account
