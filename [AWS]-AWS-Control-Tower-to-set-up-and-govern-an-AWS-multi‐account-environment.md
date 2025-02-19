Refs: 
- [*DevSecOps with AWS - Multi Environment deployments ](https://dev.to/aws-builders/devsecops-with-aws-multi-environment-deployments-part-1-16i6)
- [AWS Organizations and the dedicated account structure](https://docs.aws.amazon.com/prescriptive-guidance/latest/privacy-reference-architecture/organization-account-structure.html)
- [What is Control Tower?](https://blog.kyobodts.co.kr/2022/08/19/aws-control-tower%EB%9E%80/)

# Introduction
This post will coverage some steps, architecture patterns, setups, bests practices and demonstrations to create a **multi-environment setup using AWS for deploying applications at enterprise scale**.

# Getting Started
Let’s begin, the first step is setup the bases for manage multiples application environments, a common practice is to use a sandbox, development, preproduction and production environments. But in AWS, which is the bests practice for this setup? According to [AWS Security Reference Architecture (AWS SRA)](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) and [AWS Well Architect Framework](https://docs.aws.amazon.com/en_us/wellarchitected/latest/framework/welcome.html) the bests practice is to split in multiple AWS accounts these environments implementing services such as AWS Control Tower, IAM identity Center (before SSO), AWS Organizations of course there are other services that will be addressedin future publications. For example, the Figure 1 shows a fragment of this setup.

