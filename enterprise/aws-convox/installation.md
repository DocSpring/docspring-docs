---
title: Install DocSpring on AWS with Convox
description: Set up DocSpring Enterprise in your AWS account with Convox, including EKS, Postgres, Redis and an S3 bucket.
sidebar:
  label: Installation
  order: 1
---

:::note[Time required]
About 45 minutes: 10 minutes of setup, then about 35 minutes for the install script to run.
:::

The install script sets up DocSpring Enterprise in your AWS account with the free and open source
[Convox Rack](https://github.com/convox/convox): a highly available, autoscaling EKS (Kubernetes) cluster, a PostgreSQL
database (RDS), Redis (ElastiCache with TLS) and an S3 bucket for files. Convox keeps the Terraform config for all of
them, so once the install has finished you can manage your infrastructure with `terraform` and keep the config in a git
repository.

Convox also offers a hosted Console at [convox.com](https://convox.com/). Your installation doesn't need it: see
[Convox Console](/docs/enterprise/aws-convox/convox-console/).

## What you need

- An AWS account, and permission to create VPCs, EKS clusters, IAM roles, RDS, ElastiCache and S3 resources in it.
- Your DocSpring license key and the access key ID and secret for DocSpring's Docker registry, which we email you.
- macOS or Linux, with:
  - [Ruby](https://www.ruby-lang.org/en/documentation/installation/) 3.2 or later
  - the [Convox CLI](https://docs.convox.com/installation/cli) 3.24.10 or later
  - the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) v2.9 or later
  - [Terraform](https://developer.hashicorp.com/terraform/install) 1.6 or later, or
    [OpenTofu](https://opentofu.org/docs/intro/install/)

On macOS: `brew install ruby awscli hashicorp/tap/terraform`, then install the Convox CLI from the link above. The
script checks these tools before it starts, and says how to install anything that's missing.

## Sign in to AWS

The script uses the AWS CLI's credentials. Sign in with IAM Identity Center (SSO) or a role, rather than creating an
access key:

```bash
aws configure sso --profile docspring-admin   # once
aws sso login --profile docspring-admin
export AWS_PROFILE=docspring-admin
```

Before it changes anything, the script shows the AWS account and the user or role it will use, and the region.

## Download the install script

The script and DocSpring's Convox configuration are in the `convox` folder of
[DocSpring/docspring-enterprise](https://github.com/DocSpring/docspring-enterprise/tree/main/convox):

```bash
git clone https://github.com/DocSpring/docspring-enterprise.git
cd docspring-enterprise/convox
```

Keep this folder: you deploy upgrades from it, and it holds your settings.

## Run the install script

```bash
./install.rb
```

It asks for your AWS region (default `us-east-1`), a name for your Convox rack, the Docker registry credentials, your
license key and an email address for the first DocSpring admin user. It generates everything else, including the admin
password, then shows a summary with the secrets hidden and asks you to confirm.

The script then creates the EKS cluster (about 15 minutes), the database, Redis and the S3 bucket (another 15
minutes), and deploys DocSpring. Before it starts the services, it runs the release command, which creates the database
schema and your admin user. Last, it checks the database, Redis, S3 and background jobs, and generates a test PDF.

To see what the script would do without changing anything, run `./install.rb plan`. `./install.rb status` shows what
exists.

:::tip
If the script stops with an error, fix what it describes and run it again. Each step checks what already exists and is
skipped when it's done, so it carries on where it stopped.
:::

### Your settings file

The script saves every setting to `.installer_config.json` as soon as it knows it, so a second run uses the same names
and passwords. The file holds the generated secrets: keep it out of git and somewhere safe. Copy
`data_encryption_key` from it to your password manager or another place outside AWS: without it, the data DocSpring
stores can't be read.

### Running it without prompts

To run the install from CI or a coding agent, pass every setting and add `--yes`, which never prompts, and `--json`,
which prints one JSON event per line:

```bash
CONVOX_INSTALLER_DOCKER_REGISTRY_PASSWORD="$REGISTRY_SECRET" \
CONVOX_INSTALLER_DOCSPRING_LICENSE="$DOCSPRING_LICENSE" \
./install.rb --yes --json --stack-name docspring-enterprise --aws-region us-east-1 \
  --docker-registry-username "$REGISTRY_ACCESS_KEY_ID" --admin-email admin@example.com
```

`./install.rb --help` lists every setting. A run with a missing setting exits with code 2 and names it.

## Sign in

When the script has finished, it prints your installation's address, a `convox.cloud` host name. Sign in with the admin
email address and the `admin_password` from `.installer_config.json`, then change the password.

## Pin the Docker image version

`convox.yml` starts with the latest DocSpring image. Pin a version so that you decide when to upgrade: add its tag to
the end of every `image:` line (`web`, `worker`, `worker-gj` and `command`):

```yaml
image: 691950705664.dkr.ecr.us-east-1.amazonaws.com/docspring/enterprise:c648191044
```

The [DocSpring Enterprise releases](https://docspring.com/enterprise-releases) page lists every version. Deploy the
change with `./update.sh` ([Upgrade DocSpring](/docs/enterprise/aws-convox/upgrade-docspring/)).

## Set up your domain and email

- [Custom domain and SSL certificate](/docs/enterprise/aws-convox/custom-domain/)
- [Email notifications](/docs/enterprise/configuration/email-notifications/): the install turns emails off
  (`DOCSPRING_DISABLE_EMAILS=true`) until you set up a provider. Set it to `false` with your provider's settings.

## Back up your Terraform state

Convox keeps your rack's Terraform config and state in a directory on your computer:
`~/Library/Preferences/convox/racks/<rack name>` on macOS, `~/.config/convox/racks/<rack name>` on Linux. The install
script adds its database, Redis and S3 config there too.

You can `cd` to this directory to inspect the config and state, make changes, and run `terraform plan` and
`terraform apply`. See [Convox CLI and Terraform](/docs/enterprise/aws-convox/convox-cli-and-terraform/).

Back up this directory, for example in a private git repository. The files contain API tokens and passwords, so if you
store them on GitHub, encrypt `terraform.tfstate` with [git-crypt](https://github.com/AGWA/git-crypt) or a similar tool.

:::caution
Make sure you back up `terraform.tfstate`. If you lose it, you won't be able to manage your Convox rack. It's possible
to recreate it by hand, but that takes hours of work.
:::

## Configuration

The [environment variables](/docs/enterprise/configuration/environment-variables/) page lists every way to configure
DocSpring. The `/admin/system` page on your installation shows the current values.

Set environment variables with `convox env set`, then deploy them with `./update.sh`. For example:

```bash
convox env set DOCSPRING_POSTMARK_API_TOKEN=<your Postmark server token>
```

[Services](/docs/enterprise/services/) describes the health check endpoints, which uptime monitors can check.

## Further resources

- [Upgrade DocSpring](/docs/enterprise/aws-convox/upgrade-docspring/)
- [Upgrade Convox and Kubernetes](/docs/enterprise/aws-convox/upgrade-convox-rack/)
  ([latest Convox release](https://github.com/convox/convox/releases))
- [Work with the Convox CLI and your Terraform config](/docs/enterprise/aws-convox/convox-cli-and-terraform/)
- [Convox documentation](https://docs.convox.com/)

Contact [support@docspring.com](mailto:support@docspring.com) if you need any help.
