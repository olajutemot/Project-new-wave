# Project New Wave — AWS DevOps & CI/CD

A hands-on AWS DevOps project focused on building, automating, deploying, and troubleshooting cloud infrastructure and application delivery pipelines.

This repository documents my practical learning journey in AWS DevOps engineering, including CI/CD automation, infrastructure as code, multi-Region deployments, application testing, monitoring, and troubleshooting.

## Project Overview

Project New Wave uses a Node.js and Express application that serves the DevTim training site to practise DevOps workflows with AWS services and automation tools.

The project focuses on developing practical skills in:

- Continuous integration and continuous delivery (CI/CD)
- AWS CodePipeline and AWS CodeBuild
- Infrastructure as code with AWS CloudFormation
- Amazon S3 artifact storage
- Multi-Region deployment strategies
- IAM roles, policies, and permissions
- Application testing and build automation
- CloudWatch logging and debugging
- Deployment monitoring and failure recovery

## Architecture and AWS Services

The [CodeBuild buildspec](buildspec.yml) packages the Express application and runs a Node.js smoke test. At runtime, the application uses AppConfig to choose between the homepage and the maintenance page. In the documented multi-Region exercise, CodePipeline in `us-east-1` copied the required artifacts to S3 in `eu-west-1` for a regional CloudFormation deployment.

| AWS service | Purpose in this project |
| --- | --- |
| AWS CodePipeline | Orchestrates delivery and runs the documented CloudFormation deployment actions across two Regions |
| AWS CodeBuild | Installs dependencies, packages the application, and runs the HTTP smoke test |
| AWS CloudFormation | Defines and provisions S3 buckets for the website, assets, and logs |
| Amazon S3 | Stores pipeline artifacts and provides buckets for website content, assets, and logs |
| AWS IAM | Controls pipeline artifact access and the CloudFormation execution role's access to stack resources |
| AWS AppConfig | Supplies the runtime maintenance-mode setting to Express |
| AWS CodeDeploy | Provides deployment specifications for the EC2 and Lambda examples |
| Amazon EC2 | Is the target for the Linux deployment specification, which starts the application under PM2 |
| AWS Lambda | Provides a separate Python function and an alias-based deployment example |

## Repository Structure

```text
Project-new-wave/
├── .gitignore
├── README.md
├── __tests__/
│   └── app.test.js
├── appconfig.js
├── appspec-ec2.yml
├── appspec-lambda-template.yml
├── build/
├── buildspec.yml
├── docs/
│   ├── class-02/
│   │   └── task-07-multi-region-deployment.md
│   ├── class-03/
│   ├── images/
│   │   ├── class-02/
│   │   └── class-03/
│   └── troubleshooting/
│       └── cross-region-deployment.md
├── infrastructure.yml
├── lambda_function.py
├── package-lock.json
├── package.json
├── public/
│   ├── index.html
│   └── maintenance.html
├── scripts/
│   ├── before_install.sh
│   ├── install_dependencies.sh
│   ├── start_server.sh
│   ├── stop_server.sh
│   └── validate_service.sh
├── server.js
└── smoke-test.js
```

The `docs/` directory contains task write-ups, implementation steps, troubleshooting, and lessons learned. The tree includes the empty local Class 03 and image folders. They will appear on GitHub once they contain tracked files. The `build/` directory contains the packaged application.

## Practical Tasks and Documentation

### Class 02 — AWS DevOps and CI/CD

| Task | Description | Documentation |
| --- | --- | --- |
| Task 07 | Multi-Region deployment using AWS CodePipeline and CloudFormation | [Read documentation](docs/class-02/task-07-multi-region-deployment.md) |

### Class 03 — Build Automation and Testing

Planned documentation covers automated application builds, testing, buildspec configuration, and pipeline validation.

## Troubleshooting and Lessons Learned

The [cross-Region troubleshooting guide](docs/troubleshooting/cross-region-deployment.md) records the errors encountered in Class 02, Task 07 and how they were resolved:

- IAM access denied during cross-Region artifact copying
- CloudFormation stack creation and rollback failures
- Failed-stack recovery and pipeline verification

## Key Learning Outcomes

Through this project, I am developing practical experience in:

- Designing and managing automated CI/CD pipelines.
- Building and deploying applications using AWS services.
- Writing and managing infrastructure using CloudFormation.
- Configuring IAM roles and policies for AWS service integrations.
- Implementing multi-Region deployment configurations.
- Diagnosing deployment failures using the AWS CLI and developing CloudWatch log analysis skills.
- Recovering failed infrastructure deployments.
- Understanding how AWS services interact within automated delivery workflows.

## Technologies

- AWS and AWS CLI
- Linux and Bash
- Node.js, Express, and JavaScript
- HTML and CSS
- Jest and Supertest
- Python
- Git and GitHub
- YAML and JSON

## Project Status

**Ongoing.** Class 02, Task 07 records a successful pipeline rerun after IAM and stack recovery fixes. I continue to add documentation as I complete AWS DevOps exercises and infrastructure automation work.

## Author

**Timilehin Olajutemo**

Cloud and DevOps Engineering | Medical Laboratory Science | Health Technology

[GitHub Profile](https://github.com/olajutemot)

---

*This repository is maintained as a practical learning and portfolio project. AWS resources, configurations, and implementation details may evolve as new tasks are completed.*
