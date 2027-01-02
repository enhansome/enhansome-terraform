# Awesome Terraform with stars

[![Link Checker](https://github.com/shuaibiyy/awesome-tf/actions/workflows/link-checker.yml/badge.svg)](https://github.com/shuaibiyy/awesome-tf/actions/workflows/link-checker.yml) ⭐ 6,699 | 🐛 56 | 📅 2026-12-25
[![Misspell Check](https://github.com/shuaibiyy/awesome-tf/actions/workflows/misspell.yml/badge.svg)](https://github.com/shuaibiyy/awesome-tf/actions/workflows/misspell.yml) ⭐ 6,699 | 🐛 56 | 📅 2026-12-25

> A curated list of resources on [HashiCorp's Terraform](https://www.terraform.io/).
> [<img src="https://raw.githubusercontent.com/shuaibiyy/awesome-terraform/master/terraform.svg" align="right" width="100">](https://terraform.io)
> Your [contributions](https://github.com/shuaibiyy/awesome-tf/blob/master/contributing.md) ⭐ 6,699 | 🐛 56 | 📅 2026-12-25 are welcome!

Terraform enables you to safely and predictably create, change, and improve production infrastructure. It is an open source tool that codifies APIs into declarative configuration files that can be shared amongst team members, treated as code, edited, reviewed, and versioned.

## Contents <!-- omit in toc -->

* [Legend](#legend)
* [Official Resources](#official-resources)
* [Community](#community)
* [Books](#books)
* [Learning and Studying](#learning-and-studying)
* [Apps](#apps)
* [Tutorials and Blog Posts](#tutorials-and-blog-posts)
  * [Beginner Guides](#beginner-guides)
  * [Writing Custom Providers](#writing-custom-providers)
  * [How-To](#how-to)
  * [Multi-Environment Configuration](#multi-environment-configuration)
  * [Azure](#azure)
  * [AWS](#aws)
  * [Google Cloud](#google-cloud)
  * [Miscellaneous](#miscellaneous)
* [Community Modules](#community-modules)
* [Self-Hosted Registries](#self-hosted-registries)
* [Managed Registries](#managed-registries)
* [Providers](#providers)
  * [Hashicorp supported providers](#hashicorp-supported-providers)
  * [Vendor supported providers](#vendor-supported-providers)
  * [Community providers](#community-providers)
* [Testing](#testing)
* [Tools](#tools)
  * [CI](#ci)
  * [VS Code Extensions](#vs-code-extensions)
* [Libraries](#libraries)
* [Boilerplates](#boilerplates)
* [Self-hosted Terraform Platforms](#self-hosted-terraform-platforms)
* [Managed Terraform Platforms :heavy\_dollar\_sign:](#managed-terraform-platforms-heavy_dollar_sign)
* [Terraform Enterprise Tooling](#terraform-enterprise-tooling)
* [Videos](#videos)
* [Editor Plugins](#editor-plugins)
* [License](#license)

## Legend

* Not compatible with *terraform >= 0.12* :ghost:
* Abandoned :skull:
* Monetized :heavy\_dollar\_sign:

## Official Resources

* [Hashicorp Terraform Blog](https://www.hashicorp.com/en/blog/products/terraform)
* [Introduction to Terraform](https://developer.hashicorp.com/terraform/intro)
* [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
* [Terraform learn](https://developer.hashicorp.com/terraform/tutorials)

## Community

* [Terraform Bug Tracker](https://github.com/hashicorp/terraform/issues) ⭐ 50,751 | 🐛 1,988 | 🌐 Go | 📅 2026-12-30
* [Terraform and OpenTofu Skill for AI Agents](https://github.com/antonbabenko/terraform-skill) ⭐ 2,553 | 🐛 2 | 📅 2026-11-19 - Agent skill with Terraform and OpenTofu best practices for testing, module design, CI/CD workflows and production patterns. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode, Kiro and other Agent Skills-compatible tools.
* [Terragrunt Reference Architecture](https://github.com/antonbabenko/terragrunt-reference-architecture) ⭐ 377 | 🐛 1 | 🌐 HCL | 📅 2022-02-09 :skull:
* [Complete Terraform documentation as PDF files (Updated nightly)](https://github.com/antonbabenko/terraform-docs-as-pdf) ⭐ 209 | 🐛 6 | 🌐 Shell | 📅 2026-10-24 :skull:
* [awesome-terraform-compliance](https://github.com/antonbabenko/awesome-terraform-compliance) ⭐ 151 | 🐛 7 | 📅 2026-12-27 - Curated list of tools, frameworks, and resources for Terraform compliance and security.
* [Terraform AWS Modules](https://github.com/terraform-aws-modules) + [meta-configurations repository](https://github.com/terraform-aws-modules/meta) ⭐ 80 | 🐛 0 | 🌐 HCL | 📅 2022-04-28
* [Terraform PDF Doc](https://github.com/dohsimpson/terraform-doc-pdf) ⭐ 68 | 🐛 0 | 🌐 Python | 📅 2020-04-03 :skull:
* [weekly.tf - Terraform Weekly Newsletter](https://www.weekly.tf/) - Weekly newsletter covering Terraform news, open-source projects, announcements, and discussions.
* [Terraform Cheatsheet](https://vivid-badger-c30.notion.site/Terraform-Cheatsheet-352d7b505fb980618d5de73aa086d1d4)
* [Terraform Community Modules](https://github.com/terraform-community-modules)
* [Terraform Twitter Community](https://twitter.com/i/communities/1501688565884928007) <!-- markdown-link-check-disable-line -->
* [Terraform Discuss](https://discuss.hashicorp.com/c/terraform-core/27)
* [Terraform Provider/Module Registry](https://registry.terraform.io/)
* [Terraform Roadmap](https://roadmap.sh/terraform)
* [The Ultimate Terraform Cheatsheet for DevOps Engineers](https://atulcodes.hashnode.dev/ultimate-terraform-cheatsheet-devops)

## Books

* [Big Little Book On Terraform](https://www.amazon.com/Big-Little-Book-Terraform-Omos-ebook/dp/B07PWYPNX8/)
* [Bootstrapping Microservices with Docker, Kubernetes, and Terraform, Second Edition](https://www.manning.com/books/bootstrapping-microservices-second-edition)
* [Deep-Dive Terraform on Azure](https://link.springer.com/book/10.1007/978-1-4842-7328-9)
* [Getting Started with Terraform, 2nd ed.](https://www.amazon.com/Getting-Started-Terraform-production-infrastructure/dp/1788623533/)
* [HashiCorp Infrastructure Automation Certification Guide](https://www.amazon.com/HashiCorp-Infrastructure-Automation-Certification-Guide-ebook/dp/B092KM7LXC/)
* [IaC starting with Terraform (Korean)](https://product.kyobobook.co.kr/detail/S000202478097)
* [Infrastructure as Code](https://www.oreilly.com/library/view/infrastructure-as-code/9781491924334/)
* [Patterns and Practices for Infrastructure as Code: With examples in Python and Terraform](https://www.manning.com/books/infrastructure-as-code-patterns-and-practices)
* [Terraform Best Practices](https://www.terraform-best-practices.com/) - [open-source ebook](https://github.com/antonbabenko/terraform-best-practices) ⭐ 2,581 | 🐛 15 | 🌐 HCL | 📅 2026-03-20
* [Terraform Cookbook](https://www.amazon.com/Terraform-Cookbook-Efficiently-Infrastructure-platforms/dp/1800207557)
* [Terraform for Ops e-book](https://www.terraformforops.com)
* [Terraform in Action](https://www.manning.com/books/terraform-in-action)
* [Terraform in Depth](https://www.manning.com/books/terraform-in-depth)
* [Terraform: Up & Running, 3rd ed.](https://www.terraformupandrunning.com/)
* [The Terraform Book](https://terraformbook.com/) :skull:

## Learning and Studying

* [BytePatterns: Terraform Associate (004) practice exam](https://bytepatterns.com/certifications/terraform-associate) - Free timed 57-question practice exam for the HashiCorp Terraform Associate (004) exam, no signup, with every answer option explained. Further exams are paid. :heavy\_dollar\_sign:
* [Terraform Academy](https://www.terraformacademy.app) - Interactive Terraform / IaC learning platform with hands-on labs, certification prep (HashiCorp, AWS, GCP, Azure, Docker, Kubernetes, GitOps), AI coaching, and progress tracking. See also the [SRE Pro Tips blog](https://www.terraformacademy.app/protips/?cat=sre-pro-tips) and the mobile apps below. It also installs as a web app that works offline.
* [IT Playbook: Terraform on AWS](https://itplaybook.org/courses/terraform-aws-deep-dive/index.html) - Text course in 13 chapters with audio narration covering state, modules, providers, testing, CI and production operations, with AWS as the example provider. A [Google Cloud edition](https://itplaybook.org/courses/terraform-gcp-deep-dive/index.html) covers the same ground on GCP. Chapter 1 of each is free without an account. :heavy\_dollar\_sign:
* [Terraform Terminal Simulator](https://devops-daily.com/games/terraform-terminal-simulator) - Practice init, plan, and apply in a simulated terminal in the browser. Free and open source, no signup.
* [compliance.tf docs](https://compliance.tf/docs/) - Free reference that maps SOC 2, PCI DSS, HIPAA, NIST 800-53, CIS AWS and other framework controls to Terraform resource settings. Includes a [cookbook](https://compliance.tf/docs/cookbook/) of recipes for terraform-aws-modules users.
* [DevOpsLesson Terraform Playground](https://devopslesson.com/playground/terraform) - Free browser-based Terraform simulator with guided HCL exercises and practice commands.

## Apps

Mobile, desktop, and PWA apps for learning and working with Terraform on the go.

* [Terraform Academy — iOS](https://apps.apple.com/us/app/terraform-academy/id6745738634) - Native iOS app for the Terraform Academy interactive learning platform. Hands-on labs, certification prep (HashiCorp, AWS, GCP, Azure, Docker, Kubernetes, GitOps), AI coaching, and progress sync across devices.
* [Terraform Academy — Android](https://play.google.com/store/apps/details?id=com.terraformacade1.app) - Native Android app for the Terraform Academy learning platform with the same labs, cert prep, and AI coaching as the iOS and web versions.

## Tutorials and Blog Posts

### Beginner Guides

* [A Comprehensive Guide to Terraform](https://www.gruntwork.io/blog/a-comprehensive-guide-to-terraform) - Series of blog posts from the author of "Terraform: Up & Running" that guide the reader from beginning with Terraform to using it in the real world.
* [Using Terraform for Cloud Deployments - Part 1](https://dev.to/koenighotze/using-terraform-for-cloud-deployments---part-1) - Provisioning an EC2 instance.
* [Hello, world: The Fargate/Terraform tutorial I wish I had](https://section411.com/2019/07/hello-world/) - Blog post describing setting up an ECS Fargate cluster from scratch
* [Terraform Security Guide](https://www.sysdig.com/blog/terraform-security-best-practices) - Blog post describing security best practices when working with Terraform
* [Building a SaaS API? Don't Forget Your Terraform Provider](https://www.speakeasy.com/blog/build-terraform-providers) - Why you should write a terraform provider
* [Complete Terraform Course in French (Free)](https://blog.stephane-robert.info/docs/infra-as-code/provisionnement/terraform/) – A comprehensive and free course in French to master Terraform, from beginner to advanced usage, with hands-on examples and best practices.
* [Introduction to Terraform](https://devopslesson.com/tutorials/terraform/introduction-to-terraform) - Beginner-friendly guide to Terraform fundamentals — providers, resources, state, and your first apply with hands-on examples.

### Writing Custom Providers

* [Creating custom terraform providers](https://blog.pelo.tech/creating-custom-terraform-providers-341311823fa2) - Guide for creating custom providers.
* [Writing a Terraform provider](https://web.archive.org/web/20220516140659/http://blog.jfabre.net/2017/01/22/writing-terraform-provider/) - Guide for creating custom providers.
* [Writing Custom Providers](https://developer.hashicorp.com/terraform/plugin/sdkv2) - Official documentation for creating custom providers.
* [Terraform Provider Code generation](https://www.speakeasy.com/docs/terraform/create-terraform) - Guide to generating a terraform provider from an OpenAPI specification (Vendor Supported)

### How-To

* [Google Cloud Platform for 10$ a month using terraform](https://github.com/nufailtd/terraform-budget-gcp) ⭐ 50 | 🐛 0 | 🌐 HCL | 📅 2021-07-15 - Shows how to use terraform to create a secure Google Kubernetes Cluster, Google Cloud Run Services and other infrastructure elements for less than [10$](https://nufailtd.github.io/budget-gcp/) a month.
* [How To Write OPA for Terraform](https://scalr.com/learning-center/opa-series-part-1-open-policy-agent-and-terraform) - How to use Open Policy Agent to evaluate and enforce policy on your Terraform plans
* [Deploying Discourse with Terraform](https://www.hashicorp.com/en/blog/deploying-discourse-with-terraform) - Shows how Terraform can create a running instance of Discourse on DigitalOcean in one command.
* [Deploying Django to AWS ECS with Terraform](https://testdriven.io/blog/deploying-django-to-ecs-with-terraform/) - Looks at how to use Terraform to spin up the required AWS infrastructure for running a Django app on ECS.
* [Easily Deploy A Seneca Microservice to ECS with Wercker and Terraform: Part I](https://chiefy.github.io/easily-deploy-a-seneca-microservice-to-ecs-with-wercker-and-terraform-part-i/), [II](https://chiefy.github.io/easily-deploy-a-seneca-microservice-to-ecs-with-wercker-and-terraform-part-ii/) & [III](https://chiefy.github.io/easily-deploy-a-seneca-microservice-to-ecs-with-wercker-and-terraform-part-iii/) - Illustrates how Terraform can be incorporated into a microservice deployment pipeline.
* [Terraform for a Highly Available VPN between AWS and Azure](https://web.archive.org/web/20210616132857/https://deployeveryday.com/2020/04/13/vpn-aws-azure-terraform.html) - Terraform code to deploy a highly available VPN between AWS and Azure.
* [Terraforming 1Password](https://1password.com/blog/terraforming-1password) - How 1Password migrated from CloudFormation to Terraform.
* [Tutorial: How to Use Terraform to Deploy OpenStack Workloads](https://web.archive.org/web/20170611135511/http://www.stratoscale.com/blog/openstack/tutorial-how-to-use-terraform-to-deploy-openstack-workloads/) - Illustrates how easy it is to use the OpenStack Terraform provider to deploy a web server.
* [Zero Downtime Updates with HashiCorp Terraform](https://www.hashicorp.com/en/blog/zero-downtime-updates-with-terraform) - Ensuring zero downtime of your infrastructure.
* [Infracost + Terraform + GitHub Actions = Automate Cloud Cost Management](https://medium.com/better-programming/infracost-terraform-github-actions-automate-cloud-cost-management-a62b329f2834) - How to use Infracost as the guardrail to manage cloud cost during Terraform development.
* [How To Wrap Your Terraform Provider for Pulumi](https://www.speakeasy.com/blog/pulumi-terraform-provider) - Making your terraform provider pulumi-ready
* [How to Build an AWS Account Vending Machine](https://medium.com/@StackGuardian/how-to-build-an-aws-account-vending-machine-by-stackguardian-f2895e35a27b) - Automated, self-service AWS account lifecycle management using Terraform stacks orchestrated by StackGuardian, with SSM-based allocation, EventBridge cleanup triggers, and Tirith policy enforcement.
* [Terraform for Indie Hackers: Just Enough Infrastructure as Code](https://hboon.com/terraform-for-indie-hackers-just-enough-infrastructure-as-code/) - Four-file setup for one Hetzner Cloud server with cloud-init, a cloud firewall and Cloudflare DNS records, with Kamal handling app deploys.
* [Terraform moved blocks: refactor into a module and switch count to for\_each without a destroy](https://runbook-lab.pages.dev/posts/terraform-moved-block-module-count-to-for-each/) - Plan output with and without moved blocks, run on Terraform 1.17.2 with the local provider.

### Multi-Environment Configuration

* [Terraform Design Patterns: the Terrafile](https://web.archive.org/web/20260213070554/https://bensnape.com/2016/01/14/terraform-design-patterns-the-terrafile/) - Managing Terraform modules and their versions within Terraform projects with Terrafile.
* [Terraform, VPC, and why you want a tfstate file per env](https://charity.wtf/p/terraform-vpc-and-why-you-want-a-tfstate-file-per-env) - Some gotchas surrounding using Terraform in large projects with multiple environments and how to avoid them.
* [Using Pipelines to Manage Environments with Infrastructure as Code](https://medium.com/@kief/https-medium-com-kief-using-pipelines-to-manage-environments-with-infrastructure-as-code-b37285a1cbf5) - Explains different approaches for building a pipeline to handle infrastructure changes moving from one environment to the next.

### Azure

* [azure-az104](https://github.com/victorlane/azure-az104) ⭐ 1 | 🐛 0 | 🌐 HCL | 📅 2026-08-23 - AZ-104 Azure Administrator study notes and hands-on Terraform examples, including a landing-zone reference architecture.
* [Learning HashiCorp Terraform](https://web.archive.org/web/20201108000713/https://www.g10s.io/hashicorp-terraform/) - Guide for Azure.
* [New Terraform Azure Automation Resources](https://bgelens.nl/terraform-automation-resources/) - Azure Automation.
* [Terraforming Azure PaaS](https://devkimchi.com/2019/01/21/terraforming-azure-paas/) - Deploy PaaS Resources on Azure.

### AWS

* [AWS Lambda the Terraform Way](https://github.com/nsriram/lambda-the-terraform-way) ⭐ 1,257 | 🐛 1 | 🌐 Markdown | 📅 2021-05-08 - Understand AWS Lambda in-depth, beyond executing functions, using Terraform. Also includes guides for integration with S3, API Gateway, DynamoDB, Kinesis, SQS.
* [Managing AWS Lambda Functions with Terraform](https://spacelift.io/blog/terraform-aws-lambda) - What is AWS Lambda used for and how to use Terraform to manage AWS Lambda functions?

### Google Cloud

* [Self-host n8n on Google Cloud Run](https://github.com/datawranglerai/self-host-n8n-on-gcr) ⭐ 621 | 🐛 1 | 🌐 HCL | 📅 2026-05-13 - Terraform configuration and guide for deploying n8n workflow automation on Cloud Run with Cloud SQL, Secret Manager, and optional Queue Mode via Redis.
* [Managing infrastructure as code with Terraform, Cloud Build, and GitOps](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code) - Setup and manage infrastructure as code with Terraform, Cloud Build, and GitOps.
* [Getting started with Terraform on Google Cloud](https://docs.cloud.google.com/docs/terraform/create-vm-instance) - Using Terraform to create a VM in Google Cloud and Starting a basic Python Flask server.
* [Managing Cloud Infrastructure with Terraform](https://www.skills.google/course_templates/746) - Deploy Kubernetes Load Balancer Service with Terraform, HTTPS Content-Based Load Balancer with Terraform, Modular Load Balancing with Terraform - Regional Load Balancer, Custom Providers with Terraform, Cloud SQL with Terraform, Building a VPN Between Google Cloud and AWS with Terraform.
* [Hashicorp Terraform Tutorials for Google Cloud](https://developer.hashicorp.com/terraform/tutorials/gcp-get-started) - Get started with Terraform on Google Cloud.
* [IAC - Terraform and Terragrunt on Google Cloud](https://www.academeez.com/courses/terraform) - Open source MIT Licensed course about creating infrastructure on Google Cloud using Terraform/OpenTofu and Terragrunt

### Miscellaneous

* [Terraform cost estimation](https://github.com/antonbabenko/terraform-cost-estimation) ⭐ 730 | 🐛 10 | 🌐 jq | 📅 2023-06-01 - Anonymized, free cost estimation from a Terraform plan (0.12+) or state file. Also available in the browser at [terraform-cost-estimation.com](https://terraform-cost-estimation.com).
* [Sharing data between Terraform configurations](https://web.archive.org/web/20230927082422/https://jamesmckay.net/2016/09/sharing-data-between-terraform-configurations/) - Illustrates how to use remote state to share data between Terraform configurations.
* [The Segment AWS Stack](https://web.archive.org/web/20250322120753/https://segment.com/blog/the-segment-aws-stack/) - Shows the behind the scenes of the infrastructure powered by Terraform that solved [The Million Dollar Engineering Problem](https://web.archive.org/web/20221207170844/https://segment.com/blog/the-million-dollar-eng-problem/) at [Segment](https://segment.com/).
* [Top 3 Terraform Testing Strategies for Ultra-Reliable Infrastructure-as-Code](https://www.contino.io/insights/top-3-terraform-testing-strategies-for-ultra-reliable-infrastructure-as-code)
* [Two Weeks with Terraform](https://charity.wtf/p/two-weeks-with-terraform) - Some hard-earned experience from using Terraform in the wild, and some operational wisdom.
* [Terraform: Beyond the Basics with AWS](https://aws.amazon.com/blogs/apn/terraform-beyond-the-basics-with-aws/) - Explanation of a demo using Terraform to provision a sample AWS architecture.
* [How to Debug Terraform Projects: Tutorial](https://spacelift.io/blog/terraform-debug)
* [The terraform-docs GitHub Action: A Complete CI Setup Guide](https://devtoolhub.com/terraform-docs-github-action/) - Generating and auto-committing module docs on every PR with terraform-docs, including the OIDC/permissions gotchas that break it in CI.

## Community Modules

For more Community Modules not listed here please see the [Terraform Module Registry](https://registry.terraform.io/).

* [terraform-aws-eks](https://github.com/terraform-aws-modules/terraform-aws-eks) ⭐ 5,029 | 🐛 10 | 🌐 HCL | 📅 2026-12-22 - Creates Elastic Kubernetes Service on AWS (very popular module).
* [terraform-aws-vpc](https://github.com/terraform-aws-modules/terraform-aws-vpc) ⭐ 3,293 | 🐛 18 | 🌐 HCL | 📅 2026-11-25 - Creates VPC resources on AWS (verified and very popular module).
* [segmentio/stack](https://github.com/segmentio/stack) ⚠️ Archived - Configures production infrastructure with AWS, Docker, and ECS. :skull:
* [typhoon](https://github.com/poseidon/typhoon) ⭐ 2,055 | 🐛 9 | 🌐 HCL | 📅 2026-12-29 - Minimal and free Kubernetes distribution with Terraform.
* [terraform-aws-secure-baseline](https://github.com/nozaq/terraform-aws-secure-baseline) ⭐ 1,201 | 🐛 29 | 🌐 HCL | 📅 2026-09-13 - Set up your AWS account with the secure baseline configuration based on CIS Amazon Web Services Foundations.
* [terraform-aws-lambda](https://github.com/terraform-aws-modules/terraform-aws-lambda) ⭐ 1,044 | 🐛 3 | 🌐 HCL | 📅 2026-12-07 - Terraform module, which builds dependencies and packages, and also creates AWS Lambda resources in countless combinations.
* [terraform-google-project-factory](https://github.com/terraform-google-modules/terraform-google-project-factory) ⭐ 970 | 🐛 10 | 🌐 HCL | 📅 2027-01-01 - Opinionated Google Cloud Platform project creation and configuration with Shared VPC, IAM, APIs, etc.
* [terraform-aws-rds](https://github.com/terraform-aws-modules/terraform-aws-rds) ⭐ 962 | 🐛 1 | 🌐 HCL | 📅 2026-09-18 - Creates RDS resources on AWS (verified module).
* [terraform-aws-ec2-instance](https://github.com/terraform-aws-modules/terraform-aws-ec2-instance) ⭐ 811 | 🐛 2 | 🌐 HCL | 📅 2026-09-25 - Creates EC2 instances on AWS.
* [terraform-kubestack](https://github.com/kbst/terraform-kubestack) ⭐ 713 | 🐛 22 | 🌐 HCL | 📅 2026-10-05 - Kubestack is a framework for Kubernetes platform engineering teams to define the entire cloud native stack in one Terraform code base and continuously evolve the platform safely through GitOps.
* [terraform-aws-ecs](https://github.com/terraform-aws-modules/terraform-aws-ecs) ⭐ 679 | 🐛 3 | 🌐 HCL | 📅 2026-12-11 - Creates AWS ECS resources on AWS.
* [terraform-aws-security-group](https://github.com/terraform-aws-modules/terraform-aws-security-group) ⭐ 593 | 🐛 1 | 🌐 HCL | 📅 2026-08-06 - Creates EC2-VPC security groups on AWS (verified module).
* [terraform-aws-s3-bucket](https://github.com/terraform-aws-modules/terraform-aws-s3-bucket) ⭐ 591 | 🐛 3 | 🌐 HCL | 📅 2026-11-17 - Creates S3 bucket resources on AWS.
* [terraform-aws-atlantis](https://github.com/terraform-aws-modules/terraform-aws-atlantis) ⭐ 556 | 🐛 0 | 🌐 HCL | 📅 2026-10-08 - Creates Terraform configurations for running [Atlantis](https://runatlantis.io) on AWS Fargate. Github, Gitlab, and BitBucket are supported.
* [terraform-aws-notify-slack](https://github.com/terraform-aws-modules/terraform-aws-notify-slack) ⭐ 499 | 🐛 1 | 🌐 Python | 📅 2026-11-17 - Creates SNS topic and Lambda function, which sends notifications to Slack.
* [terraform-aws-alb](https://github.com/terraform-aws-modules/terraform-aws-alb) ⭐ 468 | 🐛 4 | 🌐 HCL | 📅 2026-12-30 - Creates Application load-balancer on AWS (verified module).
* [terraform-nixos](https://github.com/nix-community/terraform-nixos) ⭐ 422 | 🐛 33 | 🌐 HCL | 📅 2024-08-04 - A set of Terraform modules that are designed to deploy NixOS.
* [terraform-aws-rds-aurora](https://github.com/terraform-aws-modules/terraform-aws-rds-aurora) ⭐ 419 | 🐛 5 | 🌐 HCL | 📅 2026-11-16 - Creates RDS Aurora cluster resources on AWS (verified module).
* [terraform-aws-autoscaling](https://github.com/terraform-aws-modules/terraform-aws-autoscaling) ⭐ 311 | 🐛 1 | 🌐 HCL | 📅 2026-11-16 - Creates Auto-Scaling Groups and Launch Configurations (verified module).
* [terraform-aws-jenkins](https://github.com/cloudposse-archives/terraform-aws-jenkins) ⚠️ Archived - Build a Docker image with Jenkins, saves it to an ECR repo, and deploys it to Elastic Beanstalk running a Docker stack. :skull:
* [terraform-aws-ssh-bastion-service](https://github.com/joshuamkite/terraform-aws-ssh-bastion-service) ⭐ 211 | 🐛 0 | 🌐 HCL | 📅 2024-09-19 - Terraform plan to deploy ssh bastion as a stateless service on AWS.
* [terraform-aws-ecr](https://github.com/cloudposse/terraform-aws-ecr) ⭐ 188 | 🐛 9 | 🌐 HCL | 📅 2026-07-10 - Manages Docker container registries on AWS ECR.
* [tf\_aws\_bastion\_s3\_keys](https://github.com/terraform-community-modules/tf_aws_bastion_s3_keys) ⭐ 188 | 🐛 10 | 🌐 HCL | 📅 2023-03-30 - Creates bastion hosts on AWS EC2.
* [terraform-aws-transit-gateway](https://github.com/terraform-aws-modules/terraform-aws-transit-gateway) ⭐ 162 | 🐛 1 | 🌐 HCL | 📅 2026-08-06 - Creates Transit Gateway resources on AWS.
* [terraform-aws-route53](https://github.com/terraform-aws-modules/terraform-aws-route53) ⭐ 156 | 🐛 1 | 🌐 HCL | 📅 2026-08-06 - Creates Route53 resources on AWS.
* [terraform-aws-eventbridge](https://github.com/terraform-aws-modules/terraform-aws-eventbridge) ⭐ 155 | 🐛 2 | 🌐 HCL | 📅 2026-11-17 - Creates EventBridge resources on AWS.
* [terraform-aws-key-pair](https://github.com/cloudposse/terraform-aws-key-pair) ⭐ 153 | 🐛 3 | 🌐 HCL | 📅 2025-10-01 - Automatically Generate SSH Key Pairs (Public/Private Keys).
* [terraform-aws-elb](https://github.com/terraform-aws-modules/terraform-aws-elb) ⭐ 147 | 🐛 0 | 🌐 HCL | 📅 2026-08-26 - Creates Elastic load-balancer on AWS (verified module).
* [terraform-cloudflare-maintenance](https://github.com/adinhodovic/terraform-cloudflare-maintenance) ⭐ 128 | 🐛 1 | 🌐 JavaScript | 📅 2026-12-30 - Module to create a Maintenance Page using Cloudflare Workers.
* [terraform-aws-dynamodb-table](https://github.com/terraform-aws-modules/terraform-aws-dynamodb-table) ⭐ 119 | 🐛 11 | 🌐 HCL | 📅 2026-11-29 - Creates DynamoDB table on AWS.
* [terraform-aws-vpn-gateway](https://github.com/terraform-aws-modules/terraform-aws-vpn-gateway) ⭐ 116 | 🐛 1 | 🌐 HCL | 📅 2026-11-17 - Creates VPN gateway resources on AWS.
* [terraform-ecs-jenkins](https://github.com/shuaibiyy/terraform-ecs-jenkins) ⭐ 107 | 🐛 3 | 🌐 HCL | 📅 2017-10-08 - Provisions Jenkins on AWS ECS using Terraform.
* [terraform-aws-efs](https://github.com/cloudposse/terraform-aws-efs) ⭐ 95 | 🐛 10 | 🌐 HCL | 📅 2027-01-01 - Defines an EFS Filesystem.
* [terraform-aws-redshift](https://github.com/terraform-aws-modules/terraform-aws-redshift) ⭐ 88 | 🐛 0 | 🌐 HCL | 📅 2026-08-06 - Creates Redshift resources on AWS.
* [terraform-aws-postgresql-rds](https://github.com/azavea/terraform-aws-postgresql-rds) ⭐ 86 | 🐛 7 | 🌐 HCL | 📅 2023-06-20 - Creates PostgreSQL on RDS.
* [terraform-aws-dms](https://github.com/terraform-aws-modules/terraform-aws-dms) ⭐ 74 | 🐛 3 | 🌐 HCL | 📅 2026-08-26 - Creates AWS DMS (Database Migration Service) resources on AWS.
* [terraform-aws-datadog-forwarders](https://github.com/terraform-aws-modules/terraform-aws-datadog-forwarders) ⭐ 67 | 🐛 0 | 🌐 HCL | 📅 2026-08-26 - Creates resources on AWS to forward logs/metrics to Datadog.
* [terraform-aws-msk-kafka-cluster](https://github.com/terraform-aws-modules/terraform-aws-msk-kafka-cluster) ⭐ 61 | 🐛 6 | 🌐 HCL | 📅 2026-08-06 - Creates AWS MSK (Managed Streaming for Kafka) resources on AWS.
* [terraform-aws-rds-proxy](https://github.com/terraform-aws-modules/terraform-aws-rds-proxy) ⭐ 59 | 🐛 1 | 🌐 HCL | 📅 2026-08-06 - Creates AWS RDS Proxy resources on AWS.
* [terraform-static-website-s3-cloudfront](https://github.com/sergej-brazdeikis/terraform-static-website-s3-cloudfront) ⭐ 40 | 🐛 0 | 🌐 HCL | 📅 2016-11-04 - Creates static websites on AWS S3 & Cloudfront based on variables.
* [terraform-gce-atlantis](https://github.com/runatlantis/terraform-gce-atlantis) ⭐ 38 | 🐛 14 | 🌐 HCL | 📅 2026-12-19 - Creates Terraform configurations for running [Atlantis](https://runatlantis.io) on Google Compute Engine.
* [terraform-aws-managed-service-prometheus](https://github.com/terraform-aws-modules/terraform-aws-managed-service-prometheus) ⭐ 35 | 🐛 1 | 🌐 HCL | 📅 2026-08-06 - Creates AWS Managed Service for Prometheus (AMP) resources on AWS.
* [terraform-aws-appconfig](https://github.com/terraform-aws-modules/terraform-aws-appconfig) ⭐ 29 | 🐛 1 | 🌐 HCL | 📅 2025-10-21 - Creates AWS AppConfig resources on AWS.
* [terraform-aws-lambda-auto-package](https://github.com/nozaq/terraform-aws-lambda-auto-package) ⭐ 27 | 🐛 3 | 🌐 HCL | 📅 2026-04-02 - A terraform module to define a lambda function which source files are automatically built and packaged for lambda deployment.
* [rancher-terraform-digitalocean](https://github.com/lunagt/rancher-terraform-digitalocean) ⭐ 24 | 🐛 0 | 🌐 HCL | 📅 2017-03-13 - Rancher server on digitalocean.
* [terraform-aws-customer-gateway](https://github.com/terraform-aws-modules/terraform-aws-customer-gateway) ⭐ 19 | 🐛 0 | 🌐 HCL | 📅 2026-08-26 - Creates Customer Gateway on AWS.
* [azure-integration-platform](https://github.com/rozekszymon/azure-integration-platform) ⭐ 9 | 🐛 5 | 🌐 HCL | 📅 2027-01-02 - Layered azurerm modules for Azure integration platforms (Service Bus, Function Apps, Key Vault, API Management, Logic Apps), with mocked `terraform test` examples and OIDC pipelines for GitHub Actions and Azure DevOps.
* [terraform-azurerm-sqlserver](https://github.com/metadevpro/terraform-azurerm-sqlserver-seed) ⭐ 9 | 🐛 2 | 🌐 HCL | 📅 2023-09-12 - Create SQl Server Database on Azure.
* [terraform-aws-jenkins-ha-agents](https://github.com/neiman-marcus/terraform-aws-jenkins-ha-agents) ⭐ 8 | 🐛 2 | 🌐 HCL | 📅 2024-03-06 - EC2 Based Jenkins deployment with HA (spot) agents. Runs on EFS for immutability. Fully customizable, with sensible defaults.
* [terraform-azurerm-iis](https://github.com/ghostinthewires/terraform-azurerm-iis-install) ⭐ 6 | 🐛 1 | 🌐 HCL | 📅 2019-01-08 - Install IIS Server on Azure VM instance.
* [terraform-aws-account-lookup](https://github.com/be-bold/terraform-aws-account-lookup) ⭐ 4 | 🐛 1 | 🌐 HCL | 📅 2026-09-02 - This Terraform module allows querying AWS accounts and outputs the accounts in various mappings or as a complete list, with the ability to apply a search filter to the account list and group the accounts by existing tags using a submodule.
* [nis2shield/infrastructure](https://github.com/nis2shield/infrastructure) ⭐ 2 | 🐛 0 | 🌐 HCL | 📅 2026-01-05 - Terraform modules for automated NIS2 compliance and secure infrastructure deployment.
* [terraform-azurerm-mysql](https://github.com/foreverXZC/terraform-azurerm-mysql) ⭐ 2 | 🐛 5 | 🌐 Go | 📅 2019-09-30 - Create MySql Database on Azure.
* [terraform-azurerm-redis](https://github.com/rahulkhengare/terraform-azurerm-redis) ⭐ 2 | 🐛 0 | 🌐 HCL | 📅 2018-06-22 - Create Redis on Azure.
* [terraform-azurerm-firewall-forced-tunneling](https://github.com/dwoitzik/terraform-azurerm-firewall-forced-tunneling) ⭐ 0 | 🐛 0 | 🌐 HCL | 📅 2026-12-19 - Azure Firewall with forced tunneling, KMS and Entra ID bypass routes, IP Groups and baseline FQDN policies, structured to avoid the route table / firewall dependency cycle.
* [terraform-azurerm-hub-spoke](https://github.com/dwoitzik/terraform-azurerm-hub-spoke) ⭐ 0 | 🐛 0 | 🌐 HCL | 📅 2026-12-19 - Azure hub and spoke network with NSGs, centralized Private DNS zones linked to every VNet, and lifecycle handling for DeployIfNotExists policy changes.
* [terraform-helm-carbon-intensity-exporter](https://github.com/fabiocicerchia/terraform-helm-carbon-intensity-exporter) ⭐ 0 | 🐛 0 | 🌐 Gherkin | 📅 2026-12-22 - Terraform/Helm module to deploy the Kubernetes Carbon Intensity Exporter.
* [terraform-helm-cloud-carbon-footprint](https://github.com/fabiocicerchia/terraform-helm-cloud-carbon-footprint) ⭐ 0 | 🐛 0 | 🌐 Gherkin | 📅 2026-12-22 - Terraform/Helm module to deploy Cloud Carbon Footprint on Kubernetes.
* [terraform-helm-kepler](https://github.com/fabiocicerchia/terraform-helm-kepler) ⭐ 0 | 🐛 0 | 🌐 Gherkin | 📅 2026-12-22 - Terraform module to deploy Kepler (Kubernetes power profiling) via Helm.
* [terraform-aws-modules](https://github.com/terraform-aws-modules) - Collection of Terraform AWS modules supported by the community (includes official AWS modules).
* [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/) - Official Microsoft-owned collection of verified Terraform modules for Azure, codifying WAF best practices for consistent infrastructure deployment.
* [terraform-digitalocean-droplet](https://registry.terraform.io/modules/terraform-digitalocean-modules/droplet/digitalocean/latest) - Terraform module for managing DigitalOcean Droplets and related resources.
* [terraform-linode-k8s](https://registry.terraform.io/modules/linode/k8s/linode/latest) - Installs Kubernetes on Linode Instances.

## Self-Hosted Registries

* [citizen](https://github.com/outsideris/citizen) ⭐ 651 | 🐛 44 | 🌐 JavaScript | 📅 2026-12-31 - Private Terraform Module/Provider Registry
* [terralist](https://github.com/terralist/terralist) ⭐ 533 | 🐛 26 | 🌐 Go | 📅 2027-01-02 - Terraform Private Registry for modules and providers manageable from a REST API.
* [Terrareg](https://github.com/matthewjohn/terrareg) ⚠️ Archived - Terraform module registry.
* [boring-registry](https://github.com/boring-registry/boring-registry) ⭐ 310 | 🐛 20 | 🌐 Go | 📅 2027-01-01 - Private Terraform Module/Provider Registry with API key authentication and blob storage support
* [tapir](https://github.com/PacoVK/tapir) ⭐ 239 | 🐛 33 | 🌐 Java | 📅 2026-12-27 - Private Terraform Registry.
* [anthology](https://github.com/erikvanbrakel/anthology) ⭐ 140 | 🐛 3 | 🌐 Go | 📅 2021-12-03 - Private Terraform registry implementation as an alternative to the official registry.
* [nrkno/terraform-registry](https://github.com/nrkno/terraform-registry) ⭐ 119 | 🐛 20 | 🌐 Go | 📅 2026-12-22 - A private Terraform registry with modular store backends.
* [philips-labs/terraform-registry](https://github.com/philips-labs/terraform-registry) ⭐ 106 | 🐛 14 | 🌐 Go | 📅 2027-01-02 - Terraform registry to serve arbitrary Terraform provider releases hosted on Github
* [terustry](https://github.com/veepee-oss/terustry) ⭐ 72 | 🐛 0 | 🌐 Rust | 📅 2024-08-13 - Open Source terraform provider registry acting as a proxy for gitlab or github releases.
* [terraform-simple-registry](https://github.com/apparentlymart/terraform-simple-registry) ⭐ 68 | 🐛 1 | 🌐 Go | 📅 2022-04-14 - Simple implementation of the Terraform registry protocols.
* [petra](https://github.com/devoteamgcloud/petra) ⭐ 45 | 🐛 10 | 🌐 Go | 📅 2024-06-06 - Private Terraform Registry Manager
* [terramantle.dev](https://terramantle.dev) - A registry that focuses on module & state insights, tackling dependency management

## Managed Registries

* [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/) - Official Microsoft initiative providing verified, standards-compliant Terraform (and Bicep) modules for Azure resources and architectural patterns, aligned with the Well-Architected Framework.
* [cloudsmith](https://docs.cloudsmith.com/formats/terraform-modules-repository) - Managed package hoster for internal and external clients. :heavy\_dollar\_sign:
* [Depot Packages](https://depot.dev/docs/packages/terraform) - Managed private registry for Terraform and OpenTofu modules and providers, with caching for public provider downloads. :heavy\_dollar\_sign:
* [Terramantle](https://terramantle.dev) - A private Terraform/OpenTofu registry with deep module insights, dependency mapping, and state visibility.

## Providers

### Hashicorp supported providers

* [terraform-provider-aws](https://github.com/hashicorp/terraform-provider-aws) ⭐ 11,192 | 🐛 4,580 | 🌐 Go | 📅 2026-12-31 - Provider for Amazon Web Services.
* [terraform-provider-azurerm](https://github.com/hashicorp/terraform-provider-azurerm) ⭐ 4,986 | 🐛 3,148 | 🌐 Go | 📅 2027-01-01 - Provider for Azure.
* [terraform-provider-google](https://github.com/hashicorp/terraform-provider-google) ⭐ 2,686 | 🐛 2,337 | 🌐 Go | 📅 2026-12-17 - Provider for Google Cloud Platform.
* [terraform-provider-kubernetes](https://github.com/hashicorp/terraform-provider-kubernetes) ⭐ 1,722 | 🐛 230 | 🌐 Go | 📅 2027-01-02 - Provider for Kubernetes.
* [terraform-provider-helm](https://github.com/hashicorp/terraform-provider-helm) ⭐ 1,078 | 🐛 163 | 🌐 Go | 📅 2026-12-18 - Provider for Helm.
* [terraform-provider-vsphere](https://github.com/vmware/terraform-provider-vsphere) ⭐ 677 | 🐛 121 | 🌐 Go | 📅 2026-12-28 - Provider for VMware vSphere.
* [terraform-provider-docker](https://github.com/hashicorp/terraform-provider-docker) ⚠️ Archived - Provider for Docker. :skull:

### Vendor supported providers

* [terraform-provider-github](https://github.com/integrations/terraform-provider-github) ⭐ 1,208 | 🐛 329 | 🌐 Go | 📅 2026-12-31 - Provider for GitHub.
* [terraform-provider-dominos](https://github.com/nat-henderson/terraform-provider-dominos) ⭐ 1,184 | 🐛 17 | 🌐 Go | 📅 2024-05-28 - Provider for Dominos Pizza.
* [terraform-provider-keycloak](https://github.com/keycloak/terraform-provider-keycloak) ⭐ 970 | 🐛 333 | 🌐 Go | 📅 2026-12-24 - Provider to manage the settings of your [Keycloak](https://www.keycloak.org/) identity provider server.
* [terraform-provider-hcloud](https://github.com/hetznercloud/terraform-provider-hcloud) ⭐ 754 | 🐛 69 | 🌐 Go | 📅 2026-12-21 - Provider for Hetzner Cloud.
* [terraform-provider-snowflake](https://github.com/snowflakedb/terraform-provider-snowflake) ⭐ 704 | 🐛 179 | 🌐 Go | 📅 2026-12-30 - Provider for Snowflake data warehouse.
* [terraform-provider-alicloud](https://github.com/aliyun/terraform-provider-alicloud) ⭐ 670 | 🐛 493 | 🌐 Go | 📅 2027-01-02 - Provider for Alibaba Cloud.
* [terraform-provider-digitalocean](https://github.com/digitalocean/terraform-provider-digitalocean) ⭐ 570 | 🐛 227 | 🌐 Go | 📅 2026-12-31 - Provider for DigitalOcean.
* [terraform-provider-openstack](https://github.com/terraform-provider-openstack/terraform-provider-openstack) ⭐ 481 | 🐛 155 | 🌐 Go | 📅 2026-12-31 - Plugin for OpenStack.
* [terraform-provider-datadog](https://github.com/DataDog/terraform-provider-datadog) ⭐ 468 | 🐛 513 | 🌐 Go | 📅 2026-12-31 - Provider for Datadog.
* [terraform-provider-gitlab](https://github.com/gitlabhq/terraform-provider-gitlab) ⭐ 439 | 🐛 111 | 📅 2026-12-18 - Provider for GitLab.
* [terraform-provider-azuredevops](https://github.com/microsoft/terraform-provider-azuredevops) ⭐ 431 | 🐛 225 | 🌐 Go | 📅 2027-01-01 - Provider for Azure DevOps (VSTS).
* [terraform-provider-ibm](https://github.com/IBM-Cloud/terraform-provider-ibm) ⭐ 359 | 🐛 841 | 🌐 Go | 📅 2026-12-28 - Provider for IBM Cloud.
* [terraform-provider-rancher2](https://github.com/rancher/terraform-provider-rancher2) ⭐ 298 | 🐛 118 | 🌐 JavaScript | 📅 2026-12-19 - Provider for Rancher v2.
* [terraform-provider-iterative](https://github.com/iterative/terraform-provider-iterative) ⭐ 297 | 🐛 68 | 🌐 Go | 📅 2024-12-11 - Terraform plugin built with machine learning in mind.
* [terraform-provider-artifactory](https://github.com/jfrog/terraform-provider-artifactory) ⭐ 293 | 🐛 114 | 🌐 Go | 📅 2026-11-12 - Provider for [JFrog Artifactory](https://jfrog.com/artifactory/).
* [terraform-provider-azapi](https://github.com/Azure/terraform-provider-azapi) ⭐ 247 | 🐛 83 | 🌐 Go | 📅 2026-12-30 - Provider for Azure Resource Manager Rest API
* [terraform-provider-stripe](https://github.com/franckverrot/terraform-provider-stripe) ⭐ 245 | 🐛 19 | 🌐 Go | 📅 2023-08-14 - Provider for Stripe.
* [terraform-provider-linode](https://github.com/linode/terraform-provider-linode) ⭐ 220 | 🐛 55 | 🌐 Go | 📅 2027-01-01 - Provider for Linode.
* [terraform-provider-elasticstack](https://github.com/elastic/terraform-provider-elasticstack) ⭐ 211 | 🐛 95 | 🌐 Go | 📅 2027-01-02 - Provider for Elasticsearch and Kibana.
* [terraform-provider-spinnaker](https://github.com/armory-io/terraform-provider-spinnaker) ⭐ 141 | 🐛 15 | 🌐 Go | 📅 2024-03-14 - Provider for [Spinnaker](https://spinnaker.io/).
* [terraform-provider-k8s](https://github.com/banzaicloud/terraform-provider-k8s) ⭐ 133 | 🐛 23 | 🌐 Go | 📅 2022-09-08 - Simple Kubernetes Provider, works with any manifest.
* [terraform-provider-uptimerobot](https://github.com/louy/terraform-provider-uptimerobot) ⚠️ Archived - Provider to manage uptimerobot resources. :skull:
* [terraform-provider-pingdom](https://github.com/russellcardullo/terraform-provider-pingdom) ⚠️ Archived - Provider to manage Pingdom resources. :skull:
* [terraform-provider-panos](https://github.com/PaloAltoNetworks/terraform-provider-panos) ⭐ 117 | 🐛 162 | 🌐 Go | 📅 2026-11-06 - Provider for [Palo Alto Networks next-generation firewalls](https://www.paloaltonetworks.com/network-security).
* [terraform-provider-heroku](https://github.com/heroku/terraform-provider-heroku) ⭐ 101 | 🐛 31 | 🌐 Go | 📅 2026-11-22 - Provider for Heroku.
* [terraform-provider-healthchecksio](https://github.com/kristofferahl/terraform-provider-healthchecksio) ⭐ 77 | 🐛 4 | 🌐 Go | 📅 2026-03-19 - Provider to manage healthchecks.io resources.
* [terraform-provider-ucloud](https://github.com/ucloud/terraform-provider-ucloud) ⭐ 75 | 🐛 23 | 🌐 Go | 📅 2027-01-02 - Provider to manage UCloud resources.
* [terraform-provider-atlas](https://github.com/ariga/terraform-provider-atlas) ⭐ 66 | 🐛 13 | 🌐 Go | 📅 2026-12-15 - Provider for [Atlas](https://atlasgo.io/).
* [terraform-provider-spotinst](https://github.com/spotinst/terraform-provider-spotinst) ⭐ 65 | 🐛 38 | 🌐 Go | 📅 2026-12-22 - Provider for spotinst.
* [terraform-provider-coder](https://github.com/coder/terraform-provider-coder) ⭐ 64 | 🐛 51 | 🌐 Go | 📅 2027-01-01 - Provider for [Coder](https://coder.com)
* [terraform-provider-confluent](https://github.com/confluentinc/terraform-provider-confluent) ⭐ 63 | 🐛 134 | 🌐 Go | 📅 2026-12-31 - Provider for Confluent.
* [terraform-provider-graphql](https://github.com/sullivtr/terraform-provider-graphql) ⭐ 60 | 🐛 6 | 🌐 Go | 📅 2026-11-13 - Provider for GraphQL queries and mutations.
* [terraform-provider-buildkite](https://github.com/buildkite/terraform-provider-buildkite) ⭐ 57 | 🐛 11 | 🌐 Go | 📅 2027-01-01 - Provider for Buildkite.
* [terraform-provider-secrethub](https://github.com/secrethub/terraform-provider-secrethub) ⚠️ Archived - Provider for SecretHub. :skull:
* [terraform-provider-checkly](https://github.com/checkly/terraform-provider-checkly) ⭐ 44 | 🐛 9 | 🌐 Go | 📅 2026-12-29 - Manage [Checkly](https://www.checklyhq.com) resources for API & E2E monitoring.
* [terraform-provider-vaulted](https://github.com/sumup-oss/terraform-provider-vaulted) ⭐ 40 | 🐛 11 | 🌐 Go | 📅 2026-02-05 - Encrypted HashiCorp Vault secrets via Terraform that can be stored in SCM such as Git.
* [terraform-provider-env0](https://github.com/env0/terraform-provider-env0) ⭐ 38 | 🐛 16 | 🌐 Go | 📅 2026-12-31 - Provider for [env0](https://www.env0.com/)
* [terraform-provider-planetscale](https://github.com/planetscale/terraform-provider-planetscale) ⭐ 34 | 🐛 10 | 🌐 Go | 📅 2026-12-28 -  Terraform provider for [PlanetScale](https://planetscale.com) (Vitess & Postgres).
* [terraform-provider-trstctl](https://github.com/ctlplne/trstctl/tree/main/clients/terraform) ⭐ 29 | 🐛 1 | 🌐 Go | 📅 2027-01-02 - Manage certificate profiles and application secrets in [trstctl](https://github.com/ctlplne/trstctl/blob/main/docs/terraform-provider.md) ⭐ 29 | 🐛 1 | 🌐 Go | 📅 2027-01-02.
* [terraform-provider-sigsci](https://github.com/signalsciences/terraform-provider-sigsci) ⭐ 26 | 🐛 16 | 🌐 Go | 📅 2026-06-24 - Provider for Signal Sciences.
* [terraform-provider-scp](https://github.com/splunk/terraform-provider-scp) ⭐ 24 | 🐛 20 | 🌐 Go | 📅 2026-12-02 - Provider for Splunk Cloud Platform.
* [terraform-provider-scalr](https://github.com/Scalr/terraform-provider-scalr) ⭐ 20 | 🐛 6 | 🌐 Go | 📅 2026-12-30 - Provider for [Scalr](https://www.scalr.com/)
* [terraform-provider-qovery](https://github.com/Qovery/terraform-provider-qovery) ⭐ 18 | 🐛 10 | 🌐 Go | 📅 2026-12-31 - Provider for [Qovery](https://www.qovery.com/): manage Kubernetes clusters, environments, applications, databases, Helm charts and Terraform services on AWS, GCP, Azure and Scaleway. Also published in the [OpenTofu registry](https://search.opentofu.org/provider/qovery/qovery).
* [terraform-provider-aws (compliance.tf)](https://github.com/compliancetf/terraform-provider-aws) ⭐ 11 | 🐛 4 | 🌐 Go | 📅 2026-12-20 - AWS provider for Terraform and OpenTofu by compliance.tf. Runs the unmodified `hashicorp/aws` provider and checks `aws_*` resources against compliance controls before apply. Warns by default; can fail the run in CI.
* [terraform-provider-phase](https://github.com/phasehq/terraform-provider-phase) ⭐ 5 | 🐛 4 | 🌐 Go | 📅 2026-10-21 - Provider for [Phase](https://phase.dev/), an open-source secrets manager.
* [terraform-provider-phare](https://github.com/phare/terraform-provider-phare) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-12-23 -  Terraform provider for [Phare](https://phare.io).
* [terraform-provider-probectl](https://github.com/ctlplne/probectl/tree/main/cmd/terraform-provider-probectl) ⭐ 4 | 🐛 7 | 🌐 Go | 📅 2027-01-01 - Manage synthetic tests and SNMP trap alert routes in [probectl](https://github.com/ctlplne/probectl/blob/main/deploy/terraform/README.md#native-probectl-provider) ⭐ 4 | 🐛 7 | 🌐 Go | 📅 2027-01-01.
* [terraform-provider-levelrail](https://github.com/glincker/terraform-provider-levelrail) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-12-28 - Terraform and OpenTofu provider for Levelrail, a self-hosted deployment platform.
* [terraform-provider-autotouch](https://github.com/Autotouch-AI/terraform-provider-autotouch) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-30 - Provider for [Autotouch AI](https://www.autotouch.ai) to manage B2B leads, companies, and API authentication checks.
* [terraform-provider-devhelm](https://github.com/devhelmhq/terraform-provider-devhelm) ⭐ 0 | 🐛 1 | 🌐 Go | 📅 2026-12-29 - Provider for [DevHelm](https://devhelm.io) uptime monitoring — manage monitors, alert channels, and status pages as code.
* [terraform-provider-featureflip](https://github.com/canopy-labs/terraform-provider-featureflip) ⭐ 0 | 🐛 1 | 🌐 Go | 📅 2026-12-14 - Provider for [Featureflip](https://featureflip.io/) feature flags: projects, environments, flags, targeting rules, segments and SDK keys.
* [terraform-provider-ffxf](https://github.com/ffxfnet/terraform-provider-ffxf) ⭐ 0 | 🐛 2 | 🌐 Go | 📅 2026-12-18 - Provider for [FFxF](https://ffxf.net): VMs, private networks, firewalls and load balancers in Montréal, Canada. Terraform + OpenTofu.
* [terraform-provider-noderings](https://github.com/noderings/terraform-provider-noderings) ⭐ 0 | 🐛 3 | 🌐 Go | 📅 2026-12-28 - Provider for the [NodeRings](https://noderings.com) infrastructure marketplace.
* [terraform-provider-nxip](https://github.com/uk-sw/terraform-provider-nxip) ⭐ 0 | 🐛 6 | 🌐 Go | 📅 2026-12-30 - Provider for [nxip](https://nx-ip.com), IPAM with pool-based CIDR allocation across cloud and on-premise. :heavy\_dollar\_sign:
* [terraform-provider-odinex](https://github.com/odinex-cloud/terraform-provider-odinex) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-10-10 - Provider for [Odinex Cloud](https://odinex.cloud) servers, volumes, networks, firewalls and load balancers. :heavy\_dollar\_sign:
* [terraform-provider-runcrate](https://github.com/runcrateai/terraform-provider-runcrate) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-25 - Provider for [Runcrate](https://www.runcrate.ai/): manage on-demand GPU instances, SSH keys, firewall rules, storage volumes, and managed HTTPS links on Terraform and OpenTofu.
* [terraform-provider-statusdrift](https://github.com/apptlysoft/terraform-provider-statusdrift) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-17 - Provider for [StatusDrift](https://statusdrift.com) uptime monitoring: monitors, incidents, status pages and on-call schedules.
* [terraform-provider-systeam](https://github.com/systeampl/terraform-provider-systeam) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-23 - Provider for [SysChecks](https://syschecks.com) uptime monitoring: checks, on-call schedules, escalation policies and status pages as code. Works with Terraform and OpenTofu. :heavy\_dollar\_sign:
* [terraform-provider-twelvehappy](https://github.com/12happyhq/terraform-provider-twelvehappy) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-30 - Provider for [12happy](https://www.12hpy.com) uptime monitoring: monitors, alert channels, status pages and maintenance windows as code.
* [terraform-provider-underpass](https://github.com/GetUnderpass/terraform-provider-underpass) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-16 - Provider for the [Underpass](https://getunderpass.com/) mesh VPN: auth keys, access rules, settings, DNS and machines.

### Community providers

* [terraform-provider-proxmox](https://github.com/Telmate/terraform-provider-proxmox) ⭐ 2,968 | 🐛 138 | 🌐 Go | 📅 2026-12-14 - Terraform Proxmox provider.
* [terraform-provider-docker](https://github.com/kreuzwerker/terraform-provider-docker) ⭐ 835 | 🐛 44 | 🌐 Go | 📅 2026-12-27 - Terraform Docker provider.
* [terraform-provider-minio](https://github.com/aminueza/terraform-provider-minio) ⭐ 347 | 🐛 0 | 🌐 Go | 📅 2026-12-29 - Terraform provider for managing MinIO S3 buckets and IAM Users.
* [terraform-provider-terracurl](https://github.com/devops-rob/terraform-provider-terracurl) ⭐ 166 | 🐛 13 | 🌐 Go | 📅 2026-11-02 - Provider to make managed and unmanaged API calls to your target endpoint.
* [terraform-provider-s3-orchestrator](https://github.com/afreidah/s3-orchestrator/tree/main/terraform/terraform-provider-s3-orchestrator) ⭐ 99 | 🐛 54 | 🌐 Go | 📅 2027-01-02 - Terraform provider for s3-orchestrator, managing virtual buckets and their compression and encryption, users, credentials and grants on a deployment that orchestrates data across S3-compatible providers.
* [terraform-provider-coolify](https://github.com/coolify-terraform/terraform-provider-coolify) ⭐ 42 | 🐛 5 | 🌐 Go | 📅 2027-01-02 - Terraform provider for Coolify.
* [terraform-provider-value](https://github.com/pseudo-dynamic/terraform-provider-value) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2022-09-24 - Value Provider for Terraform.
* [terraform-provider-multipass](https://github.com/todoroff/terraform-provider-multipass) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-12-21 - Terraform provider for Multipass.
* [terraform-provider-uname](https://github.com/julienlevasseur/terraform-provider-uname) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-08-25 - Uname Provider for Terraform.
* [terraform-provider-openrouter](https://github.com/cloudopsworks/terraform-provider-openrouter) ⭐ 7 | 🐛 5 | 🌐 Go | 📅 2027-01-01 - Manage OpenRouter as code: workspaces, guardrails, spend-limited API keys, and org members. Terraform + OpenTofu.
* [terraform-provider-plancost](https://github.com/plancost/terraform-provider-plancost) ⭐ 5 | 🐛 6 | 🌐 Go | 📅 2026-03-11 - Terraform provider for Azure cost estimation and cost guardrails.
* [terraform-provider-seerr](https://github.com/Josh-Archer/terraform-provider-seerr) ⭐ 5 | 🐛 6 | 🌐 Go | 📅 2026-12-31 - Terraform provider for Seerr (Overseerr/Jellyseerr).
* [terraform-provider-netcup](https://github.com/hornc-greedy/terraform-provider-netcup) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2027-01-02 - Terraform provider for netcup: DNS on CCP and CloudDNS, and existing servers via the SCP REST API.
* [terraform-provider-appstore](https://github.com/elevenode/terraform-provider-appstore) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-12-26 - Terraform provider for Apple App Store Connect.
* [terraform-provider-swarm](https://github.com/sntns/terraform-provider-swarm) ⭐ 2 | 🐛 2 | 🌐 Go | 📅 2026-12-29 - Inits or adopts a Docker Swarm cluster and keeps its nodes' roles, labels and availability. Terraform + OpenTofu.
* [terraform-provider-expo](https://github.com/elevenode/terraform-provider-expo) ⭐ 1 | 🐛 2 | 🌐 Go | 📅 2026-12-26 - Terraform provider for Expo Application Services (EAS).
* [terraform-provider-paddle](https://github.com/vivantel/terraform-provider-paddle) ⭐ 1 | 🐛 1 | 🌐 Go | 📅 2026-11-11 - Terraform provider for Paddle Billing catalog resources, lifecycle actions, and lookup data sources.
* [terraform-provider-nemo](https://github.com/sntns/terraform-provider-nemo) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-12-30 - Deploys applications made of containers on Docker hosts, with Compose or Swarm, as versioned bundles built from compose files. Terraform + OpenTofu.
* [terraform-provider-seekrit](https://github.com/seekritdev/terraform-provider-seekrit) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-18 - Manage seekrit apps, environments, groups, service tokens, key grants and secrets. Write-only arguments and ephemeral resources keep secret values out of state.

## Testing

* [terratest](https://github.com/gruntwork-io/terratest) ⭐ 8,000 | 🐛 15 | 🌐 Go | 📅 2026-12-31 - Terratest is a Go library that makes it easier to write automated tests for your infrastructure code.
* [terraform-compliance](https://github.com/terraform-compliance/cli) ⭐ 1,468 | 🐛 94 | 🌐 Python | 📅 2026-11-12 - BDD Testing for Terraform Files.
* [kitchen-terraform](https://github.com/newcontext-oss/kitchen-terraform) ⚠️ Archived - Provides a set of Test Kitchen plugins which enable a system to use Test Kitchen to converge a Terraform configuration and verify the resulting Terraform state with InSpec controls. :skull:
* [cloudemu](https://github.com/stackshy/cloudemu) ⭐ 441 | 🐛 1,038 | 🌐 Go | 📅 2027-01-02 - Local emulator for AWS, Azure, GCP, OCI and Kubernetes APIs; point the Terraform providers at it to plan and apply without a cloud account.
* [terraform\_validate](https://github.com/elmundio87/terraform_validate) ⚠️ Archived - Assists in the enforcement of user-defined standards in Terraform. :skull:
* [clarity](https://github.com/xchapter7x/clarity) ⭐ 139 | 🐛 3 | 🌐 Go | 📅 2021-07-08 - A declarative test framework for Terraform for unit testing. :skull:
* [rspec-terraform](https://github.com/bsnape/rspec-terraform) ⭐ 90 | 🐛 2 | 🌐 Ruby | 📅 2015-09-10 - RSpec tests for your Terraform modules. :skull:
* [HomeCloud](https://github.com/solinode/homecloud) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2027-01-02 - Self-hosted, AWS-compatible cloud in a single binary. Point the `hashicorp/aws` provider at it to apply, test and destroy AWS configurations against local containers and VMs.

## Tools

* [terraform-bundle](https://github.com/hashicorp/terraform/tree/main/tools/terraform-bundle) ⭐ 50,751 | 🐛 1,988 | 🌐 Go | 📅 2026-12-30 - Easily builds bundles containing a Terraform binary as well as provider binaries. Useful for CI and air-gapped Terraform Enterprise. :skull:
* [Infracost](https://github.com/infracost/infracost) ⭐ 12,666 | 🐛 2 | 🌐 Go | 📅 2026-12-31 - Cloud cost estimates for Terraform in your CLI and pull requests.
* [terragrunt](https://github.com/gruntwork-io/terragrunt) ⭐ 9,973 | 🐛 230 | 🌐 Go | 📅 2027-01-01 - Terragrunt is a thin wrapper for Terraform that provides extra tools for keeping your Terraform configurations DRY, working with multiple Terraform modules, and managing remote state.
* [atlantis](https://github.com/runatlantis/atlantis) ⭐ 9,419 | 🐛 977 | 🌐 Go | 📅 2026-12-31 - Unified workflow for collaborating on Terraform through GitHub.
* [Checkov](https://github.com/bridgecrewio/checkov/) ⭐ 9,265 | 🐛 468 | 🌐 Python | 📅 2026-12-28 - Terraform static analysis tool for terraform>=0.12
* [tfsec](https://github.com/aquasecurity/tfsec) ⭐ 7,053 | 🐛 20 | 🌐 Go | 📅 2026-03-25 - Terraform static analysis tool that supports terraform <0.12 & >=0.12 & directly integrates with HCL parser for better results.
* [tflint](https://github.com/terraform-linters/tflint) ⭐ 5,878 | 🐛 37 | 🌐 Go | 📅 2027-01-01 - Terraform linter for detecting errors that can not be detected by `terraform plan`
* [terrascan](https://github.com/tenable/terrascan) ⚠️ Archived - Collection of security and best practice test for static code analysis of terraform templates :skull:
* [terraform-cdk](https://github.com/hashicorp/terraform-cdk) ⚠️ Archived - CDK (Cloud Development Kit) for Terraform allows developers to use familiar programming languages to define cloud infrastructure and provision it through HashiCorp Terraform. :skull:
* [tfenv](https://github.com/tfutils/tfenv) ⭐ 5,001 | 🐛 40 | 🌐 Shell | 📅 2026-07-01 - Terraform version manager inspired by rbenv.
* [terraform-docs](https://github.com/terraform-docs/terraform-docs) ⭐ 4,852 | 🐛 229 | 🌐 Go | 📅 2026-12-07 - Quick utility to generate docs from terraform modules.
* [terraforming](https://github.com/dtan4/terraforming) ⚠️ Archived - Export existing AWS resources to Terraform style (tf, tfstate). Similar to `terraformer`. :skull:
* [pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform) ⭐ 3,799 | 🐛 28 | 🌐 Shell | 📅 2026-12-22 - pre-commit git hooks for Terraform and Terragrunt: auto-format, validate, update docs, run security checks, estimate costs, and more.
* [AIaC](https://github.com/gofireflyio/aiac) ⭐ 3,786 | 🐛 3 | 🌐 Go | 📅 2026-03-24 - Artificial Intelligence Infrastructure-as-Code Generator
* [terramate](https://github.com/terramate-io/terramate) ⭐ 3,655 | 🐛 113 | 🌐 Go | 📅 2026-12-28 - Tool for managing multiple Terraform stacks that comes with support for change detection and code generation
* [rover](https://github.com/im2nguyen/rover) ⭐ 3,351 | 🐛 45 | 🌐 Go | 📅 2025-07-30 - Interactive Terraform state and configuration explorer.
* [KICS](https://github.com/Checkmarx/kics) ⭐ 2,771 | 🐛 395 | 🌐 Open Policy Agent | 📅 2026-12-31 - Scans IaC projects for security vulnerabilities, compliance issues, and infrastructure misconfiguration. Currently working with Terraform projects, Kubernetes manifests, Dockerfiles, AWS CloudFormation Templates, and Ansible playbooks.
* [driftctl](https://github.com/snyk/driftctl) ⭐ 2,663 | 🐛 155 | 🌐 Go | 📅 2026-12-17 - Detect, track, and alert on infrastructure drift :skull:
* [former2](https://github.com/iann0036/former2) ⭐ 2,417 | 🐛 183 | 🌐 JavaScript | 📅 2026-07-07 - Generate terraform configuration from your existing resources within your AWS account.
* [terracognita](https://github.com/cycloidio/terracognita) ⭐ 2,395 | 🐛 93 | 🌐 Go | 📅 2025-09-02 - Reads from existing Cloud Providers (reverse Terraform) and generates your infrastructure as code on Terraform configuration.
* [blast radius](https://github.com/28mm/blast-radius) ⭐ 2,196 | 🐛 47 | 🌐 JavaScript | 📅 2024-08-14 - Interactive visualizations of Terraform dependency graphs. :skull:
* [inframap](https://github.com/cycloidio/inframap) ⭐ 2,089 | 🐛 50 | 🌐 Go | 📅 2026-04-23 - Read your tfstate or HCL to generate a graph specific for each provider, showing only the resources that are most important/relevant.
* [terraboard](https://github.com/camptocamp/terraboard) ⭐ 2,011 | 🐛 17 | 🌐 Go | 📅 2026-12-31 - Web dashboard to inspect Terraform States.
* [Kapitan](https://github.com/kapicorp/kapitan) ⭐ 1,931 | 🐛 201 | 🌐 Python | 📅 2026-12-31 - Generates Terraform/OpenTofu JSON and other infrastructure configuration from inventory-driven templates.
* [aztfexport](https://github.com/Azure/aztfexport) ⭐ 1,924 | 🐛 25 | 🌐 Go | 📅 2027-01-01 - A tool to bring existing Azure resources under Terraform's management.
* [CloudBurn](https://github.com/towardsthecloud/cloudburn) ⭐ 1,800 | 🐛 58 | 🌐 TypeScript | 📅 2027-01-02 - AWS cost policy checks for Terraform and CloudFormation in CI and live AWS accounts.
* [terravision](https://github.com/patrickchugh/terravision) ⭐ 1,727 | 🐛 22 | 🌐 Python | 📅 2027-01-02 - Generates professional cloud architecture diagrams from Terraform code using official AWS/Azure/GCP icons and design standards. Runs 100% client-side with CI/CD integration.
* [terraform-landscape](https://github.com/coinbase/terraform-landscape) ⭐ 1,624 | 🐛 32 | 🌐 Ruby | 📅 2024-03-20 - *(only 0.11 and earlier)* Improve Terraform's plan output to be easier to read and understand.
* [tenv](https://github.com/tofuutils/tenv) ⭐ 1,486 | 🐛 52 | 🌐 Go | 📅 2026-12-30 - OpenTofu/Terraform/Terragrunt version manager.
* [atmos](https://github.com/cloudposse/atmos) ⭐ 1,439 | 🐛 287 | 🌐 Go | 📅 2027-01-02 - A universal tool that converts deep merged YAML to module inputs.
* [cf-terraforming](https://github.com/cloudflare/cf-terraforming) ⭐ 1,436 | 🐛 9 | 🌐 Go | 📅 2026-12-30 - A command line utility to facilitate terraforming your existing Cloudflare resources.
* [tftui](https://github.com/idoavrah/terraform-tui) ⭐ 1,300 | 🐛 14 | 🌐 Python | 📅 2026-11-01 - A textual user interface for Terraform state.
* [tfmigrate](https://github.com/minamijoyo/tfmigrate) ⭐ 1,285 | 🐛 24 | 🌐 Go | 📅 2026-10-26 - A Terraform state migration tool for GitOps.
* [k2tf](https://github.com/sl1pm4t/k2tf) ⭐ 1,231 | 🐛 29 | 🌐 Go | 📅 2025-12-12 - Kubernetes YAML to Terraform HCL converter.
* [layerform](https://github.com/briefercloud/layerform) ⚠️ Archived - Layerform helps engineers create reusable environment stacks using plain .tf files. Ideal for multiple "staging" environments. :skull:
* [gaia](https://github.com/gaia-app/gaia) ⭐ 1,080 | 🐛 75 | 🌐 Java | 📅 2023-03-30 - Gaia is a Terraform 🌍 UI for your modules, and self-service infrastructure 👨‍💻. :skull:
* [terratag](https://github.com/env0/terratag) ⭐ 1,059 | 🐛 3 | 🌐 Go | 📅 2026-12-31 - Terratag is a CLI tool that enables users of Terraform to automatically create and maintain tags across their entire set of AWS, Azure, and GCP resources.
* [yj](https://github.com/sclevine/yj) ⭐ 1,059 | 🐛 28 | 🌐 Go | 📅 2026-05-15 - CLI - Convert between YAML, TOML, JSON, and HCL. Preserves map order.
* [tfk8s](https://github.com/jrhouston/tfk8s) ⭐ 1,057 | 🐛 26 | 🌐 Go | 📅 2027-01-01 - A tool for converting Kubernetes YAML manifests to Terraform HCL
* [regula](https://github.com/fugue/regula) ⚠️ Archived - Evaluates Terraform infrastructure-as-code for potential AWS, Azure, and Google Cloud security misconfigurations and compliance violations prior to deployment.
* [pike](https://github.com/jamesWoolfenden/pike) ⭐ 941 | 🐛 7 | 🌐 HCL | 📅 2027-01-01 - Pike calculates the permissions or IAM policy required to build your Terraform.
* [yor](https://github.com/bridgecrewio/yor) ⭐ 930 | 🐛 8 | 🌐 Go | 📅 2026-12-28 - Automatically tag and trace infrastructure as code frameworks (Terraform, Cloudformation, and Serverless).
* [tfautomv](https://github.com/busser/tfautomv) ⭐ 899 | 🐛 20 | 🌐 Go | 📅 2026-12-31 - Generate Terraform `moved` blocks automatically for painless refactoring
* [serverless.tf - Doing serverless with Terraform](https://serverless.tf/) - serverless.tf is an opinionated open-source framework for developing, building, deploying, and securing serverless applications and infrastructures on AWS using Terraform. [Read more](https://github.com/antonbabenko/serverless.tf) ⭐ 871 | 🐛 1 | 📅 2025-03-19.
* [AirIAM](https://github.com/bridgecrewio/AirIAM) ⭐ 823 | 🐛 35 | 🌐 Python | 📅 2025-03-18 - AirIAM is a tool for AWS IAM to least privilege Terraform execution framework.
* [iam-policy-json-to-terraform](https://github.com/flosell/iam-policy-json-to-terraform) ⭐ 815 | 🐛 16 | 🌐 JavaScript | 📅 2027-01-02 - Small tool to convert an IAM Policy in JSON format into a Terraform aws\_iam\_policy\_document
* [tads-boilerplate](https://github.com/Thomvaill/tads-boilerplate) ⚠️ Archived - The power of Ansible and Terraform + the simplicity of Docker Swarm = Infrastructure as Code and DevOps best practices. :skull:
* [aws2tf](https://github.com/aws-samples/aws2tf) ⭐ 774 | 🐛 1 | 🌐 Python | 📅 2027-01-02 - automates the importing of existing AWS resources into Terraform and outputs the Terraform HCL code.
* [tf-summarize](https://github.com/dineshba/tf-summarize) ⭐ 748 | 🐛 31 | 🌐 Go | 📅 2026-03-20 - A command-line utility to print the summary of the terraform plan
* [pug](https://github.com/leg100/pug) ⭐ 706 | 🐛 20 | 🌐 Go | 📅 2026-01-02 - The terminal user interface for terraform power users.
* [Terraform-Visual](https://github.com/hieven/terraform-visual) ⭐ 679 | 🐛 19 | 🌐 TypeScript | 📅 2026-11-16 - A simple but powerful tool to visualize Terraform plan.
* [tfupdate](https://github.com/minamijoyo/tfupdate) ⭐ 660 | 🐛 20 | 🌐 Go | 📅 2026-12-30 - Update version constraints in your Terraform configurations.
* [tfcmt](https://github.com/suzuki-shunsuke/tfcmt) ⭐ 563 | 🐛 40 | 🌐 Go | 📅 2027-01-02 - CLI to notify the result of plan and apply as Pull Request comment.
* [hcledit (minamijoyo)](https://github.com/minamijoyo/hcledit) ⭐ 562 | 🐛 22 | 🌐 Go | 📅 2026-10-26 - A command line editor for HCL.
* [json2hcl](https://github.com/kvz/json2hcl) ⚠️ Archived - Convert JSON to HCL and vice versa. :ghost: :skull:
* [hcl2json](https://github.com/tmccombs/hcl2json) ⭐ 480 | 🐛 10 | 🌐 Go | 📅 2026-12-22 - Convert hcl2 to json.
* [threatcl](https://github.com/threatcl/threatcl) ⭐ 470 | 🐛 16 | 🌐 Go | 📅 2026-12-29 - Documenting your Threat Models with HCL
* [terraform.py](https://github.com/mantl/terraform.py) ⚠️ Archived - Ansible dynamic inventory script for parsing Terraform state files. :skull:
* [astro](https://github.com/uber/astro/) ⭐ 436 | 🐛 23 | 🌐 Go | 📅 2023-03-19 - Astro is a tool for managing multiple Terraform executions as a single command. :ghost:
* [Loom](https://github.com/ClickHouse/loom) ⭐ 416 | 🐛 520 | 🌐 Python | 📅 2027-01-02 - Self-hosted memory and code index for coding agents. Resolves Terraform and Terragrunt references and local module sources, among other languages.
* [tfaction](https://github.com/suzuki-shunsuke/tfaction) ⭐ 415 | 🐛 58 | 🌐 TypeScript | 📅 2027-01-02 - GitHub Actions collection for Opinionated Terraform Workflow
* [modulestf](https://github.com/modulestf/modulestf) ⭐ 396 | 🐛 4 | 🌐 Shell | 📅 2027-01-02 - Agent skills for Claude Code and Codex that review, fix and maintain reusable Terraform modules by the rules of terraform-aws-modules. Rules: [modules.tf/rules](https://modules.tf/rules/).
* [terraform-graph-beautifier](https://github.com/pcasteran/terraform-graph-beautifier) ⭐ 387 | 🐛 10 | 🌐 Go | 📅 2024-04-29 - Command line tool allowing to convert the barely usable output of the terraform graph command to something more meaningful and explanatory.
* [Shisho](https://github.com/flatt-security/shisho) ⚠️ Archived - Lightweight static analyzer for Terraform. :skull:
* [terraform-operator](https://github.com/GalleyBytes/terraform-operator) ⭐ 379 | 🐛 25 | 🌐 Go | 📅 2025-12-09 - A Kubernetes CRD to handle Terraform operations.
* [terrahelp](https://github.com/opencredo/terrahelp) ⭐ 375 | 🐛 8 | 🌐 Go | 📅 2023-03-24 - Command line utility aimed at providing supplementary functionality which can sometimes prove useful when working with Terraform.
* [tfmcp](https://github.com/nwiizo/tfmcp) ⭐ 372 | 🐛 12 | 🌐 Rust | 📅 2026-12-31 - A CLI tool that helps you interact with Terraform via the Model Context Protocol (MCP), allowing AI assistants like Claude to manage and operate Terraform environments.
* [scenery](https://github.com/dmlittle/scenery) ⚠️ Archived - Another Terraform plan output prettifier. :ghost: :skull:
* [terracost](https://github.com/cycloidio/terracost) ⭐ 360 | 🐛 21 | 🌐 Go | 📅 2026-05-07 - Cloud cost estimation for Terraform in your CLI.
* [terraform-iam-policy-validator](https://github.com/awslabs/terraform-iam-policy-validator) ⭐ 358 | 🐛 14 | 🌐 Python | 📅 2026-10-29 - CLI validates AWS IAM Policies in a Terraform template against AWS IAM best practices.
* [pipeform](https://github.com/magodo/pipeform) ⭐ 357 | 🐛 1 | 🌐 Go | 📅 2026-05-12 - Terraform runtime TUI
* [terraform-aws-clickops-notifier](https://github.com/cloudandthings/terraform-aws-clickops-notifier) ⭐ 335 | 🐛 22 | 🌐 Python | 📅 2026-12-07 - Get notified when actions are taken in the AWS Console.
* [tfschema](https://github.com/minamijoyo/tfschema) ⭐ 315 | 🐛 4 | 🌐 Go | 📅 2026-05-04 - Schema inspector for Terraform providers.
* [fogg](https://github.com/chanzuckerberg/fogg) ⭐ 305 | 🐛 2 | 🌐 Go | 📅 2026-12-28 - A tool for eliminating toil in managing terraform repositories.
* [tfscaffold](https://github.com/tfutils/tfscaffold) ⭐ 280 | 🐛 8 | 🌐 HCL | 📅 2026-10-19 - Framework for controlling multi-environment multi-component terraform-managed AWS infrastructure.
* [tftarget](https://github.com/future-architect/tftarget) ⭐ 275 | 🐛 13 | 🌐 Go | 📅 2024-12-24 - CLI Tool to do `terraform xxx -target={...}` interactively.
* [asdf](https://github.com/asdf-community/asdf-hashicorp) ⭐ 266 | 🐛 16 | 🌐 Shell | 📅 2026-06-19 - HashiCorp plugin for the [asdf](https://github.com/asdf-vm/asdf) ⭐ 25,808 | 🐛 181 | 🌐 Go | 📅 2027-01-01 version manager
* [Cynative](https://github.com/cynative/cynative) ⭐ 244 | 🐛 37 | 🌐 Go | 📅 2027-01-01 - Open-source security agent framework for reviewing Terraform configurations and investigating live infrastructure through read-only cloud APIs.
* [tfsort](https://github.com/AlexNabokikh/tfsort) ⭐ 240 | 🐛 8 | 🌐 Go | 📅 2027-01-01 - CLI utility to sort Terraform variables and outputs.
* [tofuenv](https://github.com/tofuutils/tofuenv) ⭐ 240 | 🐛 21 | 🌐 Shell | 📅 2026-02-10 - OpenTofu version manager inspired by tfenv
* [validIaC](https://github.com/gofireflyio/validiac) ⭐ 236 | 🐛 14 | 🌐 TypeScript | 📅 2025-05-08 - ValidIaC combines the best open-source tools to help ensure Terraform best practices, hygiene & security.
* [tfvar](https://github.com/shihanng/tfvar) ⭐ 231 | 🐛 4 | 🌐 Go | 📅 2026-03-11 - tfvar scans your Terraform configurations or modules and extracts the variables into formats of your choice (tfvar, environment variables, etc.) for editing.
* [terrahub](https://github.com/tfxor/terrahub) ⭐ 223 | 🐛 19 | 🌐 Twig | 📅 2022-04-16 - TerraHub is terraform automation and orchestration tool. Seamlessly integrated into console.terrahub.io, enterprise friendly GUI to show realtime terraform executions, as well as auditing and reporting capabilities for historical terraform runs. :heavy\_dollar\_sign:
* [redc](https://github.com/wgpsec/redc) ⭐ 207 | 🐛 1 | 🌐 Go | 📅 2026-10-10 - Next-generation red team infrastructure automation tool built on Terraform, supporting multi-cloud deployment (Alibaba Cloud, Tencent Cloud, AWS, etc.) with one-command deployment for creating, configuring, and destroying red team environments.
* [tfmask](https://github.com/cloudposse-archives/tfmask) ⚠️ Archived - Terraform utility to mask select output from `terraform plan` and `terraform apply` :skull:
* [stacks](https://github.com/cisco-open/stacks) ⭐ 191 | 🐛 6 | 🌐 Python | 📅 2026-12-09 - Stacks, the Terraform code pre-processor
* [prettyplan](https://github.com/chrislewisdev/prettyplan) ⭐ 188 | 🐛 1 | 🌐 TypeScript | 📅 2019-10-08 - Prettyplan ([available online here](https://chrislewisdev.github.io/prettyplan/)) is a small tool to help you view large Terraform plans with ease. :ghost:
* [tfjson](https://github.com/palantir/tfjson) ⚠️ Archived - Utility to read in a Terraform plan file and dump it out in JSON. :skull:
* [terraform-cleaner](https://github.com/sylwit/terraform-cleaner) ⭐ 179 | 🐛 3 | 🌐 Go | 📅 2023-03-31 - Tiny utility which detects unused variables in your terraform modules.
* [tfmv](https://github.com/suzuki-shunsuke/tfmv) ⭐ 163 | 🐛 5 | 🌐 Go | 📅 2026-12-26 - Rename Terraform resources and generate moved blocks
* [tf-profile](https://github.com/datarootsio/tf-profile/) ⭐ 162 | 🐛 5 | 🌐 Go | 📅 2025-03-15 - Profiler for Terraform runs. Generate global stats, resource-level stats or visualizations. :skull:
* [tftree](https://github.com/busser/tftree) ⭐ 157 | 🐛 9 | 🌐 Go | 📅 2026-12-31 - Display your Terraform module call stack in your terminal.
* [terraform-plan-parser](https://github.com/lifeomic/terraform-plan-parser) ⭐ 155 | 🐛 10 | 🌐 TypeScript | 📅 2026-12-09 - Command line utility and JavaScript API for parsing stdout from `terraform plan` and converting it to JSON. :ghost:
* [terraformize](https://github.com/naorlivne/terraformize) ⚠️ Archived - Apply\Destroy Terraform modules via a simple REST API endpoint. :skull:
* [tfproviderlint](https://github.com/bflad/tfproviderlint) ⭐ 138 | 🐛 86 | 🌐 Go | 📅 2025-05-08 - Terraform Provider Lint Tool.
* [coretech/terrafile](https://github.com/coretech/terrafile) ⚠️ Archived - Systematically manage external modules from Github for use in Terraform (written in Go). :skull:
* [terraform-repl](https://github.com/paololazzari/terraform-repl) ⭐ 137 | 🐛 3 | 🌐 Shell | 📅 2024-11-30 - A terraform console wrapper for a better interactive console experience.
* [cfnctl](https://github.com/rogerwelin/cfnctl) ⭐ 135 | 🐛 5 | 🌐 Go | 📅 2026-04-14 - Cfnctl brings the Terraform cli experience to AWS Cloudformation.
* [terrars](https://github.com/andrewbaxter/terrars) ⭐ 114 | 🐛 3 | 🌐 Rust | 📅 2026-10-25 - Terrars is a tool for building Terraform stacks in Rust. This is an alternative to the CDK.
* [ruby-terraform](https://github.com/infrablocks/ruby_terraform) ⭐ 112 | 🐛 5 | 🌐 Ruby | 📅 2026-12-30 - Simple Ruby wrapper for invoking terraform commands.
* [sato](https://github.com/JamesWoolfenden/sato) ⭐ 108 | 🐛 0 | 🌐 Go | 📅 2026-12-15 - Sato helps you convert your legacy Cloudformation into Terraform.
* [tgf](https://github.com/coveooss/tgf) ⚠️ Archived - Terragrunt frontend for executing Terragrunt/Terraform through Docker. :skull:
* [pretf](https://github.com/raymondbutcher/pretf) ⭐ 105 | 🐛 19 | 🌐 Python | 📅 2022-08-11 - drop-in Terraform wrapper that generates Terraform configuration with Python. See [pretf documentation](https://pretf.readthedocs.io/en/latest/) :skull:
* [tfedit](https://github.com/minamijoyo/tfedit) ⭐ 100 | 🐛 3 | 🌐 Go | 📅 2026-05-06 - A refactoring tool for Terraform.
* [hclgrep](https://github.com/magodo/hclgrep) ⭐ 95 | 🐛 1 | 🌐 Go | 📅 2024-03-07 - Syntax based grep for HCL(v2).
* [oxid](https://github.com/ops0-ai/oxid) ⭐ 90 | 🐛 33 | 🌐 Rust | 📅 2027-01-02 - Pre-1.0 open-source engine written in Rust that runs Terraform and OpenTofu configurations with the same providers, without the terraform binary. State is kept in SQLite or PostgreSQL with a lock per resource, and state and run history can be queried with read-only SQL.
* [tfprovidercheck](https://github.com/suzuki-shunsuke/tfprovidercheck) ⭐ 90 | 🐛 3 | 🌐 Go | 📅 2026-12-31 - CLI to prevent malicious Terraform Providers from being executed
* [tfgen](https://github.com/0xDones/tfgen) ⭐ 89 | 🐛 8 | 🌐 Go | 📅 2025-11-11 - Terraform code generator for consistent codebase and DRY.
* [drifthound](https://github.com/drifthoundhq/drifthound) ⭐ 85 | 🐛 6 | 🌐 Ruby | 📅 2026-12-28 - Continuous infrastructure drift detection with historical tracking and notifications.
* [tpm](https://github.com/Madh93/tpm) ⭐ 84 | 🐛 4 | 🌐 Go | 📅 2026-12-31 - A package manager for Terraform providers.
* [platform-skills](https://github.com/nitinjain999/platform-skills) ⭐ 78 | 🐛 3 | 🌐 Shell | 📅 2026-12-28 - AI-assisted field handbook for Terraform: IAM least privilege review, blast radius analysis, state impact, provider constraints, and rollback planning. Works as a Claude, Codex, Cursor, and Copilot plugin.
* [terrastate](https://github.com/rohinivsenthil/terrastate) ⭐ 77 | 🐛 3 | 🌐 TypeScript | 📅 2021-12-08 - Visual Studio Code extension to monitor/deploy/destroy Terraform resources in your workspace
* [cloud-audit](https://github.com/gebalamariusz/cloud-audit) ⭐ 74 | 🐛 11 | 🌐 Python | 📅 2026-10-14 - AWS security auditing CLI with remediation engine that generates Terraform code for fixing misconfigurations.
* [tau](https://github.com/avinor/tau) ⚠️ Archived - Tau is a thin wrapper on top of terraform to manage multiple deployments, dependencies, and secrets. :skull:
* [tfgpt](https://github.com/flavius-dinu/tfgpt) ⭐ 71 | 🐛 1 | 🌐 Go | 📅 2023-04-01 - A CLI tool that integrates Terraform with OpenAI's GPT-3.5 Turbo to provide explanations for Terraform commands and concepts.
* [terraform-diff](https://github.com/contentful-labs/terraform-diff) ⭐ 69 | 🐛 1 | 🌐 Go | 📅 2026-12-31 - Always know where you need to run Terraform plan & apply!
* [terraformsh](https://github.com/pwillis-els/terraformsh) ⭐ 68 | 🐛 6 | 🌐 Shell | 📅 2027-01-01 - A wrapper in Bash for easier CLI UX and DRY hierarchical configs
* [tfocus](https://github.com/nwiizo/tfocus) ⭐ 68 | 🐛 4 | 🌐 Rust | 📅 2027-01-01 - tfocus is a super interactive tool for selecting and executing Terraform plan/apply on specific resources. Think of it as an "emergency tool" - not for everyday use.
* [travelgrunt](https://github.com/ivanilves/travelgrunt) ⭐ 68 | 🐛 4 | 🌐 Go | 📅 2025-10-04 - cd inside \[mono]repos without fatigue!
* [xterrafile](https://github.com/devopsmakers/xterrafile) ⚠️ Archived - Systematically manage external modules from the module registry, git, or local directories for use in Terraform (written in Go). :skull:
* [TerraDepot](https://github.com/derBroBro/TerraDepot) ⭐ 65 | 🐛 2 | 🌐 Python | 📅 2020-02-15 - Terraform state repository, based on the default http remote backend. Allows the central administration of tfstates on AWS S3.
* [terrap-cli](https://github.com/sirrend/terrap-cli) ⭐ 65 | 🐛 1 | 🌐 Go | 📅 2023-12-05 - Terrap - a powerful CLI tool that scans your infrastructure and identifies any required changes.
* [hcledit (mercari)](https://github.com/mercari/hcledit) ⭐ 62 | 🐛 13 | 🌐 Go | 📅 2024-09-04 - Go package to edit HCL configuration
* [pytest-terraform](https://github.com/cloud-custodian/pytest-terraform) ⭐ 58 | 🐛 6 | 🌐 Python | 📅 2026-04-08 - pytest terraform plugin with fixtures and offline replay support.
* [para](https://github.com/paraterraform/para) ⭐ 57 | 🐛 0 | 🌐 Go | 📅 2019-09-09 - The missing 3rd-party plugin manager and a "Swiss army knife" for Terraform/Terragrunt - just 1 tool to facilitate all workflows. :skull:
* [Terradart](https://github.com/nozomi-koborinai/terradart) ⭐ 56 | 🐛 1 | 🌐 Dart | 📅 2027-01-02 - Define infrastructure in Dart, synthesize standard Terraform JSON, and plan or apply with OpenTofu or Terraform.
* [renovate-config](https://github.com/SpotOnInc/renovate-config) ⭐ 55 | 🐛 4 | 📅 2026-12-01 - Sharable Config Presets for Renovatebot, especially useful for DevOps folks.
* [tfimport](https://github.com/coolapso/tfimport) ⭐ 50 | 🐛 0 | 🌐 Go | 📅 2026-12-16 - CLI tool to automate importing existing infrastructure innto tfstate.
* [terramagic](https://github.com/miltlima/terramagic) ⭐ 48 | 🐛 0 | 🌐 Python | 📅 2026-03-10 - Wizard tool for create folders and terraform files automated, written in Python !
* [tfreveal](https://github.com/breml/tfreveal) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - A Terraform utility to show Terraform plans with all the secret (sensitive) values revealed.
* [tfvaultenv](https://github.com/oulman/tfvaultenv) ⭐ 46 | 🐛 4 | 🌐 Go | 📅 2024-01-29 - tfvaultenv reads secrets from HashiCorp Vault and outputs environment variables for various Terraform providers with those secrets.
* [c3x](https://github.com/c3xdev/c3x) ⭐ 38 | 🐛 6 | 🌐 Go | 📅 2026-10-23 - Open source cost estimation for Terraform, OpenTofu, Terragrunt and CloudFormation, in the CLI and as a pull request comment. No account or API key; works offline.
* [python-terrafile](https://github.com/claranet/python-terrafile) ⭐ 38 | 🐛 3 | 🌐 Python | 📅 2019-10-17 - Systematically manage external modules from Github for use in Terraform.
* [terraboot](https://github.com/MastodonC/terraboot) ⭐ 38 | 🐛 0 | 🌐 Clojure | 📅 2018-03-19 - DSL to generate a terraform configuration and run it.
* [fuzzy-terraform-rm](https://github.com/paololazzari/fuzzy-terraform-rm) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2023-11-21 - A fuzzy-finder command-line tool for removing resources from terraform state.
* [scratchrelaxtv](https://github.com/YakDriver/scratchrelaxtv) ⭐ 34 | 🐛 0 | 🌐 Python | 📅 2026-12-31 - Simple Python tool to help with module development - extract vars from `main.tf` to generate `variables.tf` and make module usage stub from `variables.tf`.
* [tfmigrator](https://github.com/tfmigrator/cli) ⚠️ Archived - Go library and CLI to migrate Terraform Configuration and State :skull:
* [terraeasy](https://github.com/jaceq/terraeasy) ⭐ 33 | 🐛 1 | 🌐 Shell | 📅 2026-10-30 - Easy Terraform wrapper
* [prettyplan for TF 0.12+](https://github.com/cloudandthings/terraform-pretty-plan) ⭐ 32 | 🐛 6 | 🌐 Vue | 📅 2022-08-27 - Prettyplan for TF 0.12+ ([available online here](https://cloudandthings.github.io/terraform-pretty-plan/)) is a small tool to help you view large Terraform plans with ease.
* [tf-why](https://github.com/Raj-glitch-max/tf.why) ⭐ 32 | 🐛 0 | 🌐 Python | 📅 2026-05-04 - CLI tool that attributes Terraform drift to the AWS actor who caused it, via CloudTrail lookup.
* [tfrepl](https://github.com/ysoftwareab/tfrepl) ⭐ 30 | 🐛 0 | 🌐 Shell | 📅 2023-06-11 - A Terraform REPL, giving you a full shell experience. Readline based. No dependencies. Save config changes. History.
* [mtf-facts](https://github.com/modulestf/facts) ⭐ 29 | 🐛 2 | 🌐 Go | 📅 2026-12-31 - Offline Go CLI that parses Terraform module trees and reports rule results, findings with evidence, and interface and provider schema diffs. Works as a standalone module linter.
* [trupositive](https://github.com/trupositive-ai/trupositive) ⭐ 29 | 🐛 3 | 🌐 Shell | 📅 2026-02-27 - Zero-config wrapper that automatically injects Git metadata (commit SHA, branch, repo) into all Terraform-managed resources.
* [flora](https://github.com/ketchoop/flora) ⭐ 26 | 🐛 11 | 🌐 Go | 📅 2022-10-07 - Terraform version manager.
* [tfmake](https://github.com/tfmake/tfmake) ⭐ 26 | 🐛 0 | 🌐 Shell | 📅 2025-06-29 - Automating Terraform with the power of make.
* [terrascope](https://github.com/spilliams/terrascope) ⭐ 25 | 🐛 48 | 🌐 Go | 📅 2026-12-31 - Build orchestrator for terraform monorepos.
* [demonolith](https://github.com/schrieksoft/demonolith) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2026-10-02 - Splits up monolithic Terraform projects with `demonolith refactor` (to move the code) and `demonolith migrate` (to migrate into smaller .tfstate files).
* [tfvault](https://github.com/tedilabs/tfvault) ⭐ 16 | 🐛 4 | 🌐 Go | 📅 2026-12-15 - Universal Terraform credentials helper with pluggable secret backends (OS keyring, pass/gopass, environment variables) and per-profile account isolation.
* [repro-lambda](https://github.com/antonbabenko/repro-lambda) ⭐ 15 | 🐛 2 | 🌐 Python | 📅 2026-11-10 - Builds byte-identical AWS Lambda packages on macOS and Linux, uploads them to S3 by content hash, and passes them to terraform-aws-lambda as `s3_existing_package`, so `terraform plan` builds nothing.
* [terraform-provisioner](https://github.com/shuaibiyy/terraform-provisioner) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2017-08-06 - Tool for managing multiple provisions of the same Terraform scripts.
* [applygate](https://github.com/Flurit/applygate) ⭐ 9 | 🐛 5 | 🌐 Go | 📅 2027-01-02 - Hook for AI coding agents (Claude Code, Codex) that blocks or asks before Terraform and cloud commands run, and a plan check that judges saved plans in CI for destroyed databases, lost protection and IAM wildcards. Also available as a [GitHub Action](https://github.com/Flurit/applygate/blob/main/docs/ci.md) ⭐ 9 | 🐛 5 | 🌐 Go | 📅 2027-01-02. Pre-1.0, and not a sandbox.
* [hq](https://github.com/miller-time/hq) ⭐ 9 | 🐛 2 | 🌐 Rust | 📅 2025-03-23 - command-line HCL processor
* [hcldump](https://github.com/magodo/hcldump) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2027-01-02 - Dump the HCL (v2) abstract syntax tree.
* [terraformer](https://github.com/chenrui333/terraformer) ⭐ 8 | 🐛 3 | 🌐 Go | 📅 2027-01-02 - CLI tool to generate terraform files from existing infrastructure. Infrastructure to Code. Supported many providers.
* [terragrunt-atlantis-config](https://github.com/dbccompany/terragrunt-atlantis-config) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2027-01-02 - Generate Atlantis config for Terragrunt projects.
* [tf-init-booster](https://github.com/hayorov/terraform-init-booster) ⭐ 8 | 🐛 1 | 🌐 Python | 📅 2023-10-10 - A Pre-terraform routine that speedups terraform modules download for bulky blueprints.
* [tfwrapper](https://github.com/manheim/tfwrapper) ⚠️ Archived - Rubygem providing rake tasks for running Hashicorp Terraform sanely. :skull:
* [terraform-ui](https://github.com/lmarqs/terraform-ui) ⭐ 6 | 🐛 3 | 🌐 Go | 📅 2026-12-30 - Terminal UI for reviewing Terraform and OpenTofu plans as a tree, with risk levels and targeted apply.
* [tf-exclude](https://github.com/eurafaeldecarvalho/tf-exclude) ⭐ 6 | 🐛 1 | 🌐 Go | 📅 2026-10-29 - Runs `terraform plan`/`apply`/`destroy` on every resource except the ones you name, plus their dependents, by computing the `-target` list from the plan and dependency graph.
* [cloud-drift-report](https://github.com/orchesterra/cloud-drift-report) ⭐ 5 | 🐛 0 | 🌐 Python | 📅 2026-12-13 - Read-only CLI that compares a live AWS account with Terraform/OpenTofu state or CloudFormation stacks, ranks drift by risk, lists resources no IaC manages with generated `import` blocks, and flags idle resources. Outputs Markdown, HTML, JSON and SARIF; also runs as a GitHub Action.
* [terraform-credentials-vault](https://github.com/oulman/terraform-credentials-vault) ⭐ 5 | 🐛 1 | 🌐 Go | 📅 2023-06-09 - A Terraform "credentials helper" plugin that allows providing credentials for Terraform-native services (private module registries, Terraform Cloud, etc) via environment variables.
* [ctfkit](https://github.com/compliancetf/ctfkit) ⭐ 4 | 🐛 2 | 🌐 Go | 📅 2026-12-29 - Offline analyzer for Terraform and OpenTofu configuration, plans and module manifests. Writes SARIF findings. Needs no cloud credentials. Also available as a [GitHub Action](https://github.com/compliancetf/ctfkit-action) ⭐ 2 | 🐛 0 | 🌐 HTML | 📅 2026-11-13.
* [terraform-rake-tasks](https://github.com/gina-alaska/terraform-rake-tasks) ⭐ 4 | 🐛 0 | 🌐 Ruby | 📅 2017-08-18 - Shared Rake tasks for managing terraform plans.
* [zephy](https://github.com/henrybravo/zephy) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2025-10-15 - Compare Azure resources deployed in a subscription against resources managed by Terraform Enterprise (HCP & Selfhosted) workspaces *when your cloud's resource tagging strategy is insufficient*.
* [bare-devcontainer/templates](https://github.com/bare-devcontainer/templates/tree/main/src/terraform) ⭐ 3 | 🐛 1 | 🌐 Shell | 📅 2027-01-01 - Security-focused Terraform dev container with terraform-ls and rebuild-friendly caching. The base image is available at [bare-devcontainer/images](https://github.com/bare-devcontainer/images/tree/main/src/terraform) ⭐ 2 | 🐛 3 | 🌐 Shell | 📅 2027-01-02.
* [terraform-ai-skills](https://github.com/anmolnagpal/terraform-ai-skills) ⭐ 3 | 🐛 0 | 🌐 Python | 📅 2026-12-25 - AI-powered skill for GitHub Copilot, Claude, and ChatGPT that automates bulk Terraform module management — provider upgrades, workflow standardization, and releases across 10–200+ repositories on AWS, GCP, Azure, and DigitalOcean.
* [tfmodcache](https://github.com/Rezarys/tfmodcache) ⭐ 3 | 🐛 0 | 🌐 Python | 📅 2026-09-14 - Local, shared module cache for Terraform and OpenTofu; `terraform init` stops re-downloading modules it already has. I am the author.
* [dxw/terrafile](https://github.com/dxw/terrafile) ⭐ 2 | 🐛 5 | 🌐 Ruby | 📅 2026-12-28 - Systematically manage external modules from Github for use in Terraform (written in Ruby).
* [provlift](https://github.com/provlift/provlift) ⭐ 2 | 🐛 33 | 🌐 Go | 📅 2026-12-29 - Upgrade provider version constraints across every module in a repository, respecting ceilings declared by shared modules, and regenerate lock files for each target platform. Supports OpenTofu.
* [terradozer](https://github.com/chenrui333/terradozer) ⭐ 2 | 🐛 11 | 🌐 Go | 📅 2027-01-02 - Terraform destroy without configuration files.
* [Shieldly](https://github.com/shieldly-io/cli) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2026-07-18 - AI-powered security analysis for Terraform-generated IAM policies and CloudFormation, explaining why a permission is risky and how to fix it. Free tier, CLI and GitHub Action.
* [Compass](https://github.com/beamreach-ai/compass) ⭐ 0 | 🐛 35 | 🌐 Python | 📅 2026-12-23 - Maps an AWS account to the Terraform state and module that manages each resource, and opens pull requests with generated configuration and import blocks for unmanaged or drifted resources. [Install guide](https://beamreach.ai/compass/install.html).
* [Hozo](https://github.com/unz47/hozo) ⭐ 0 | 🐛 0 | 🌐 Rust | 📅 2027-01-01 - Browser-based AWS diagram editor that writes Terraform (awscc and aws providers), CloudFormation and CDK from the diagram. Generated code is checked with `terraform validate` in CI.
* [Infraglass](https://github.com/ityashag/infraglass) ⭐ 0 | 🐛 3 | 🌐 Go | 📅 2026-12-27 - Reads a Terraform plan and ranks the changes to review: stateful resources replaced or deleted, failed checks, drift, broad IAM statements and the blast radius of each change. Local, read-only, with a CI gate and GitHub Action.
* [Ironlined AWS egress analyzer](https://github.com/Ironlined/aws-readiness-tools/blob/main/guides/egress-plan.md) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-25 - Checks Terraform plan JSON locally for broad outbound rules, gateway endpoints and potential NAT processing savings.
* [rds-pg14-audit](https://github.com/stephanet88/rds-pg14-audit) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2027-01-01 - Scans Terraform, CDK, and CloudFormation for AWS RDS PostgreSQL 11 to 14 instances and estimates their Extended Support surcharges.
* [SyncVey](https://github.com/MR-TABATA/SyncVey) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-11 - Self-hosted AWS asset ledger with attribute-level drift detection between tfstate and live AWS state, scheduled scans, and middleware EOL alerts.
* [TerraDrift](https://github.com/niravraychura/terradrift) ⭐ 0 | 🐛 3 | 🌐 Go | 📅 2026-12-08 - Self-hosted Terraform/OpenTofu drift CLI for CI and cron (plan-based; not unmanaged-resource inventory).
* [AzureNamer](https://azurenamingconventions.com/) - Generates CAF compliant names for 200+ Azure resource types and exports them as Terraform locals, with live length and character validation.
* [balcony](https://balcony.og-y.com/) - CLI tool for easy AWS API reads. Also generates Terraform import-blocks, and actual Terraform Resource code.
* [CloudForge Terraform Validator](https://cloud4ge.com/tools/terraform-validator) - Browser-based HCL syntax and static checks with SARIF export, without initializing providers.
* [Coder](https://coder.com/) - Coder provisions software development environments on your infrastructure via Terraform.
* [Datadef](https://datadef.io/repo-to-diagram) - Generates architecture diagrams and docs from a Terraform repo: parses `.tf` files without running `terraform init` or reading state, draws modules as zones with per-environment counts, re-syncs daily. :heavy\_dollar\_sign:
* [InfraForge Terraform plan check](https://infraforge.agency/tools/terraform-plan-check/) - Free browser-based check of a terraform plan or its JSON that lists the changes to read before applying: data-holding resources replaced or destroyed, resources destroyed because they left the code, and access opened to the internet.
* [InfraScan](https://infrascan.soldevelo.com) - Advanced Infrastructure Auditor for cost and security analysis of Terraform, AWS, and Kubernetes.
* [InfraSketch](https://infrasketch.cloud) - Free browser-based tool to visualize Terraform HCL and Docker Compose as architecture diagrams. Supports AWS & Azure. No signup, no credentials needed.
* [kadet-hub](https://kadet-hub.org) - Catalog of Kapitan generators, including Terraform generators for AWS, AzureRM, Google Cloud and Open Telekom Cloud, published as OCI artifacts with SBOMs.
* [library.tf](https://library.tf) - Library.tf is built and designed to not just provide you with all of the registry information for Terraform and OpenTofu but to provide all of the insights you need to make decisions. Quickly find modules or providers that are supported and maintained and not full of bugs.
* [pluralith](https://www.pluralith.com/) - Terraform state visualization and automated generation of infrastructure documentation. :heavy\_dollar\_sign:
* [Riftmap](https://riftmap.dev) - Cross-repo dependency and change impact engine that scans multi-repo infrastructure across Terraform, Docker, Helm, and more to visualize what depends on what and what breaks when something changes.
* [Speakeasy](https://www.speakeasy.com/) - Generate a terraform provider from an OpenAPI specification.
* [terracove](https://elementtech.github.io/terracove/) - Recursively test a directory tree for Terraform diffs and coverage.
* [Terraform Plan Viewer](https://freetools.nife.io/terraform-plan-viewer/) - Browser-based viewer for Terraform plan and state JSON that processes files locally.
* [terrashine](https://isawan.github.io/terrashine/) - Terrashine is a terraform provider mirror1 implementation that works by automatically caching dependencies as providers are requested.
* [terraspace](https://terraspace.cloud) - The Terraform Framework
* [VPC Subnet Planner](https://jhooq.com/tools/vpc-subnet-planner/) - Browser-based planner that lays out VPC subnets per availability zone, checks the CIDR against ranges already in use, and exports the AWS plan as Terraform that derives each subnet with `cidrsubnet()`.

### CI

* [setup-terraform](https://github.com/hashicorp/setup-terraform) ⭐ 1,600 | 🐛 80 | 🌐 JavaScript | 📅 2026-12-25 - Sets up Terraform CLI in your GitHub Actions workflow.
* [terraform-plan](https://github.com/cds-snc/terraform-plan) ⭐ 64 | 🐛 16 | 🌐 JavaScript | 📅 2026-12-17 - GitHub Action to run Terraform plan and add a comment with the changes.
* [neptune](https://github.com/devopsfactory-io/neptune) ⭐ 6 | 🐛 32 | 🌐 Go | 📅 2026-10-27 - Runs Terraform and OpenTofu plan and apply on pull requests in GitHub Actions, with stack locks in GCS or S3.
* [terraform-risk-assessor](https://github.com/Liam-Johnston/terraform-risk-assessor) ⭐ 6 | 🐛 0 | 🌐 TypeScript | 📅 2026-08-27 - GitHub Action that analyses Terraform plan changes with AI and comments a risk assessment on pull requests.
* [opentofu-updater-action](https://github.com/drumandbytes/opentofu-updater-action) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2027-01-02 - GitHub Action that keeps OpenTofu/Terraform providers, modules, Helm charts and container images up to date by opening pull requests.
* [terragrunt-plan-summary](https://github.com/leohori/terragrunt-plan-summary) ⭐ 1 | 🐛 1 | 🌐 JavaScript | 📅 2026-12-25 - GitHub Action that summarizes a `terragrunt run --all plan` in one pull request comment from the JSON plans: per-unit changes, the reason for each replacement or destroy, security-sensitive AWS changes, protected resources and units whose plan failed. Also on the [GitHub Marketplace](https://github.com/marketplace/actions/terragrunt-plan-summary).

### VS Code Extensions

* [vscode-terraform-live-graph](https://github.com/adamiBs/vscode-terraform-live-graph) ⭐ 237 | 🐛 28 | 🌐 TypeScript | 📅 2023-06-12 - Terraform Live Graph Extension for Visual Studio Code is a plugin that allows you to generate a live Terraform graph as you code.
* [TerraformGuard](https://github.com/loaitayem/terraformguard-hcl-audit) ⚠️ Archived - VS Code extension that flags risky Terraform and cloud IAM settings offline as you edit.
* [HashiCorp Terraform](https://marketplace.visualstudio.com/items?itemName=hashicorp.terraform)
* [tf-nav](https://marketplace.visualstudio.com/items?itemName=owenrumney.tf-nav) - Terraform Navigation Extension to created an index of resources by type of file with an easy to navigate treeview.

## Libraries

* [pyhcl](https://github.com/virtuald/pyhcl) ⭐ 340 | 🐛 14 | 🌐 Python | 📅 2026-01-20 - HCL parser in Python
* [python-hcl2](https://github.com/amplify-education/python-hcl2/) ⭐ 320 | 🐛 16 | 🌐 Python | 📅 2026-12-30 - HCL2 parser in Python
* [hcl-rs](https://github.com/martinohmann/hcl-rs) ⭐ 192 | 🐛 15 | 🌐 Rust | 📅 2027-01-02 - HCL parsing and encoding libraries for rust with serde support
* [tree-sitter-hcl](https://github.com/tree-sitter-grammars/tree-sitter-hcl) ⭐ 146 | 🐛 10 | 🌐 HCL | 📅 2026-12-30 - HCL grammar for tree-sitter
* [hcl4j](https://github.com/wondrify/hcl4j) ⭐ 75 | 🐛 12 | 🌐 Java | 📅 2025-08-28 - HCL parser in Java
* [rhcl](https://github.com/winebarrel/rhcl) ⚠️ Archived - Pure Ruby HCL parser :skull:
* [nu\_plugin\_hcl](https://github.com/Yethal/nu_plugin_hcl) ⭐ 13 | 🐛 0 | 🌐 Rust | 📅 2026-12-22 - HCL parser plugin for [Nushell](https://github.com/nushell/nushell) ⭐ 41,527 | 🐛 498 | 🌐 Rust | 📅 2027-01-02

## Boilerplates

* [Terraform Generator](https://github.com/sudokar/generator-tf-module) ⭐ 270 | 🐛 7 | 🌐 JavaScript | 📅 2024-05-02 - Scaffolding for a new terraform module or project with support of test frameworks (terratest and kitchen-terraform)
* [Cloud Reference Architectures](https://github.com/antoniopaya22/cloud-reference-architectures) ⭐ 1 | 🐛 1 | 🌐 HCL | 📅 2027-01-01 - The same architecture problems solved on AWS, Azure, Google Cloud and on-premises. Ten of the 32 cases include Terraform for the three clouds, tested offline with `terraform test` and mock providers.
* [Solo-Engineer Stack](https://github.com/sarmakska/terraform-stack) ⭐ 1 | 🐛 4 | 🌐 HCL | 📅 2026-06-22 - Single Terraform repo wiring up Vercel + Supabase + Cloudflare + DigitalOcean as the indie-SaaS platform. One `terraform apply` provisions a Next.js project, a Supabase project with env vars piped to Vercel, a Cloudflare zone with R2 and Workers KV, and a DigitalOcean droplet with monitoring.
* [Terraform GitOps Framework](https://www.kubestack.com) - Everything you need to build reliable automation for AKS, EKS, and GKE Kubernetes clusters in one free and open-source framework.

## Self-hosted Terraform Platforms

* [OpenTaco](https://github.com/diggerhq/digger) ⭐ 5,130 | 🐛 523 | 🌐 Go | 📅 2026-12-10 (formerly Digger) - Open Source Alternative to Terraform Cloud - Run Terraform plan & apply jobs in your CI.
* [Stategraph Orchestration](https://stategraph.com/product/orchestration) (formerly Terrateam) - Plans, approves and applies Terraform and OpenTofu changes from pull requests, on your own GitHub Actions or GitLab CI runners. [Open source](https://github.com/stategraph/stategraph) ⭐ 1,353 | 🐛 107 | 🌐 OCaml | 📅 2026-12-30.
* [Burrito](https://github.com/padok-team/burrito) ⭐ 778 | 🐛 98 | 🌐 Go | 📅 2027-01-01 - TACoS Kubernetes Operator - "ArgoCD for Terraform"
* [OTF](https://github.com/leg100/otf) ⭐ 726 | 🐛 37 | 🌐 Go | 📅 2026-07-16 - Open Terraforming Framework, an open source alternative to Terraform Enterprise with full Terraform CLI integration.
* [Lynx](https://github.com/clivern/lynx) ⭐ 367 | 🐛 19 | 🌐 Elixir | 📅 2026-12-31 - Fast, Secure and Reliable Terraform Backend. It has a user-friendly dashboard, project and environment management, state versioning, locking and snapshots support.
* [Stack Lifecycle Deployment](https://github.com/D10S0VSkY-OSS/Stack-Lifecycle-Deployment) ⭐ 259 | 🐛 15 | 🌐 Python | 📅 2026-12-23 - Open source, self-hosted portal to plan, approve, deploy, detect drift and destroy Terraform, OpenTofu, Pulumi, CloudFormation, CDK, Ansible, Helm and Kustomize stacks, with workflows, schedules, cost estimates and an MCP server.
* [cloud-concierge](https://github.com/dragondrop-cloud/cloud-concierge) ⭐ 248 | 🐛 41 | 🌐 Go | 📅 2025-10-19 - Open Source, codify unmanaged resources as Terraform, detect drift, and cloud cost and security analysis, delivered as a Pull Request.
* [Snap CD](https://github.com/schrieksoft/snapcd) ⭐ 194 | 🐛 10 | 🌐 C# | 📅 2026-12-07 - Fully-featured continuous deployment platform that facilitates modular deployments with isolated runners, dependency-aware automation, and fine-grained access control.
* [Stackorder](https://github.com/stackorder/stackorder) ⭐ 2 | 🐛 46 | 🌐 Go | 📅 2026-12-28 - Open-source Terraform and OpenTofu orchestrator on GitHub Actions that plans affected stacks on pull requests and applies them in dependency waves without storing state or cloud credentials on the server.
* [Terrakube](https://docs.terrakube.io) - Open Source alternative to Terraform Enterprise with private registry, remote state, custom flows, scheduled workspaces, and visual states.
* [Nojam](https://nojam.io) - Self-hosted orchestrator that plans and applies Terraform and OpenTofu changes to HashiCorp Vault and OpenBao from pull requests. Applies only the approved plan, with a short-lived Vault credential for each job, holds destructive Vault changes for a person, and keeps a hash-chained audit log. Closed source; free Community edition. :heavy\_dollar\_sign:

## Managed Terraform Platforms :heavy\_dollar\_sign:

* [compliance.tf](https://compliance.tf) - Terraform module registry that serves terraform-aws-modules with framework controls built in (SOC 2, PCI DSS, HIPAA, NIST 800-53, CIS AWS and more). Non-compliant configurations fail at `terraform plan`. CIS AWS is free. :heavy\_dollar\_sign:
* [ControlMonkey](https://www.controlmonkey.io/) - Alternative to Terraform Cloud with Terraform/OpenTofu code generation, cloud inventory and IaC coverage. Includes out-of-the-box policies, drift remediation, and a ClickOps activity scanner. :heavy\_dollar\_sign:
* [Firefly](https://www.firefly.ai/) - Alternative to Terraform Cloud by leveraging your CI tool. Firefly platform also scans your cloud to asses the IaC coverage & drift detection. :heavy\_dollar\_sign:
* [Scalr](https://scalr.com) - Scalr is a drop-in upgrade to Terraform Cloud. :heavy\_dollar\_sign:
* [Stategraph Infrastructure as a Database](https://stategraph.com/product/infrastructure-as-a-database) - Keeps Terraform and OpenTofu state in PostgreSQL as a graph instead of a file, so that teams can run plans and applies in parallel and query the state. :heavy\_dollar\_sign:
* [env0](https://www.env0.com/) - Alternative to Terraform Cloud/Enterprise with OPA integration, custom flows and Terragrunt support :heavy\_dollar\_sign:
* [Brainboard](https://www.brainboard.co) - Visually Design, Deploy & Manage modern cloud infrastructures starting from any Cloud Provider - AWS, GCP, Azure :heavy\_dollar\_sign:
* [Spacelift](https://spacelift.io/) - Alternative to Terraform Cloud/Enterprise. Collaborative Infrastructure Delivery Platform for Terraform :heavy\_dollar\_sign:
* [StackGuardian](https://stackguardian.io/) - Infrastructure codification and orchestration platform that converts existing cloud resources into IaC, featuring policy-driven workflows with Tirith, OPA, and Checkov, with support for private runtimes and no-code templates. :heavy\_dollar\_sign:
* [ops0](https://ops0.com/) - Cloud operations platform that discovers existing AWS, Azure, Google Cloud and Kubernetes resources, generates Terraform or OpenTofu code for unmanaged ones, detects drift, and runs plans through policy checks and approvals. :heavy\_dollar\_sign:

## Terraform Enterprise Tooling

* [terraform-enterprise-cli](https://github.com/skierkowski/terraform-enterprise-cli) ⚠️ Archived - Terraform Enterprise Command Line Interface. :skull:
* [terraform-enterprise-migrator](https://github.com/sil-org/tfc-ops) ⭐ 12 | 🐛 3 | 🌐 Go | 📅 2027-01-01 - Script for migrating Terraform Enterprise environments from Legacy to new version of Terraform Enterprise.
* [terraform-enterprise-client](https://github.com/skierkowski/terraform-enterprise-client) ⚠️ Archived - Terraform Enterprise API Ruby Client and Command Line tool. :skull:

## Videos

* [Your Weekly Dose of Terraform](https://www.youtube.com/channel/UCGH0yYPvlCN1VjSFMGVmFgQ) - YouTube channel with weekly live streams covering Terraform news, reviews, interviews, Q\&A, live coding, and some hacking with Terraform.
* [Terraform explained in 15 mins](https://www.youtube.com/watch?v=l5k1ai_GBDE) - Terraform explained in 15 mins.
* [Terraform Course](https://www.youtube.com/watch?v=SLB_c_ayRMo) - Automate your AWS cloud infrastructure.
* [How to Build Reusable, Composable, Battle tested Terraform Modules](https://www.youtube.com/watch?v=LVgP63BkhKQ) - Yevgeniy Brikman talks about how to write Terraform code so that it is reusable, composable and testable. The presentation focuses on Terraform modules but also provides a brief and clear explanation of what problem Terraform was created to solve and a short demo of Terraform basics (\~39 min, October 2017).
* [Building Scalable, Repeatable Infrastructure in the Cloud with Terraform](https://www.youtube.com/watch?v=cG7pcksTAnY) - Demonstrates how Terraform enables the practice of Infrastructure as Code by deploying TeamCity in AWS using a hosted PostgreSQL.
* [Creating a Google Compute Instance with Terraform](https://www.youtube.com/watch?v=fo3VX33Zx0c) - Example of creating a Google Compute Instance with Terraform code.
* [Creating a Terraform Provider for Just About Anything](https://www.hashicorp.com/resources/creating-terraform-provider-for-anything) - Learn how to contribute to a Terraform provider or create your own from this walkthrough.
* [Evolving Your Infrastructure with Terraform](https://www.youtube.com/watch?v=wgzgVm7Sqlk) - CTO of OpenCredo provides an extensive look at using Terraform in the real-world with the help of some interesting use-cases.
* [Going Multi-Cloud with Terraform and Nomad](https://www.youtube.com/watch?v=e42A4aBZUkQ).
* [How to Extend the Terraform Provider List](https://www.youtube.com/watch?v=2BvpqmFpchI) - In this talk, Paul will walk through the creation of a terraform provider.
* [Orchestrating Containers with Terraform and Consul](https://www.infoq.com/presentations/terraform-consul/) - Mitchell Hashimoto shows how Terraform can be used to deploy and scale containerized workloads.
* [Production ChaosMonkey with Terraform](https://www.youtube.com/watch?v=CPI6W3LK0-g) - How DigitalOcean uses Terraform to run production integration tests.
* [Running a Terraform Environment at Scale](https://www.youtube.com/watch?v=3JVGSq7QIS0) - Running Terraform at scale with hundreds of AWS accounts.
* [Setup Continuous Integration for a Terraform module](https://www.youtube.com/watch?v=vuJ6bjYKUcA) - Example of using CI with Kitchen-Terraform to test, tag and publish our Terraform module, which creates a Google Compute Instance.
* [State of Terraform Providerland](https://www.youtube.com/watch?v=ar1PF5iDtbg) - How Terraform providers work and how to write one.
* [Terraform At Scale](https://www.youtube.com/watch?v=RldRDryLiXs) - How Segment uses Terraform.
* [Terraform w/ Lee Trout](https://www.youtube.com/watch?v=p2ESyuqPw1A) - Focuses on development patterns and how to effectively structure Terraform code.
* [Terraforming the Composable World](https://www.youtube.com/watch?v=cHrOXPatFeg) - Integrating Terraform with an on-premise bare metal provisioning.
* [Test and verify a Google Compute Instance with Kitchen-Terraform](https://www.youtube.com/watch?v=kiH3-LEveek) - Example of using Kitchen-Terraform to test our Terraform code that creates a Google Compute.
* [Untangling Terraform Through Refactoring](https://www.youtube.com/watch?v=OH6iDKaXpZs) - How to refactor your Terraform code in a careful way with minimum risk.
* [Complete Terraform Course - From BEGINNER to PRO! (Learn Infrastructure as Code)](https://www.youtube.com/watch?v=7xngnjfIlK4) - Complete course from beginner to pro, with no cloud provider focus, with a general approach

## Editor Plugins

* [Terraform-ls](https://github.com/hashicorp/terraform-ls) ⭐ 1,211 | 🐛 275 | 🌐 Go | 📅 2026-12-03 (Terraform Language Server)
* [Vim-Terraform](https://github.com/hashivim/vim-terraform) ⭐ 1,107 | 🐛 6 | 🌐 Vim Script | 📅 2025-05-24
* [Terraform-lsp](https://github.com/juliosueiras/terraform-lsp) ⭐ 588 | 🐛 25 | 🌐 Go | 📅 2023-03-06 (Language Server Protocol for Terraform)
* [Vim-Terraform-Completion](https://github.com/juliosueiras/vim-terraform-completion) ⭐ 338 | 🐛 18 | 🌐 Vim script | 📅 2022-03-04
* [Emacs terraform-mode](https://github.com/hcl-emacs/terraform-mode) ⭐ 245 | 🐛 9 | 🌐 Emacs Lisp | 📅 2025-11-15
* [vim-hcl](https://github.com/jvirtanen/vim-hcl) ⭐ 144 | 🐛 1 | 🌐 Vim Script | 📅 2025-01-10 - Syntax highlighting for HCL
* [Intellij](https://plugins.jetbrains.com/plugin/7808-terraform-and-hcl)

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, Shuaib Yunus has waived all copyright and related or neighboring rights to this work.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
