# Arm64 python wheels tester
This is a simple project to run wheels in a docker environment on 4k and 64k page-size systems to detect possible incompatibilities
in upstream wheels on Arm64 systems.  A GitHub Actions workflow runs the tests nightly as an AWS Batch job on a Graviton instance.

A report of the test status is generated daily and posted [here](https://geoffreyblake.github.io/arm64-python-wheel-tester/).

This project could also be repurposed for other interpreted languages that contain native bindings, such as Ruby Gems.

# Running the tests on AWS Batch

The workflow runs on GitHub-hosted runners. Its first job gets AWS credentials from GitHub's
OIDC provider, submits an AWS Batch job for the commit and waits for it. Its second job, which
has no AWS credentials and a read-only token, builds the report. The third job, the only one that
can push, publishes it to gh-pages.

The Batch job runs on one m9g.4xlarge instance with the ECS-optimized Amazon Linux 2023 AMI,
or on an m8g.4xlarge or m7g.4xlarge, in that order, when the region has no capacity for it.
It checks out the commit, builds the test containers and runs `test/test-packages.py`, then uploads the results file to S3, where the workflow picks it up.
Batch starts the instance for the job and terminates it when no job is waiting.

The CDK app in this repository (AWS CDK v2, Python) creates everything the job needs in one
stack, `arm64-wheel-tester-batch`: the VPC, the compute environment, the job queue and job
definition, the results bucket, and the IAM role the workflow assumes. Only workflow runs on
the `master` branch of the repository named in the stack's `GitHubOwner` parameter can assume
that role. Once a week the stack asks Batch to move the compute environment to the latest ECS
AMI.

Prerequisites:
- Python 3.10+
- [Node.js](https://nodejs.org/) (required for the AWS CDK CLI)

To deploy:

```
$ python3 -m venv .env
$ source .env/bin/activate
$ pip install -r requirements.txt
$ npm install -g aws-cdk

# Bootstrap CDK in your account/region (only needed once per account/region)
$ cdk bootstrap aws://<account-id>/<region> --profile=<profile>

$ cdk deploy --profile=<profile> --parameters GitHubOwner=<owner>
```

The stack deploys to the profile's region, or to the region in the `AWS_REGION` or
`AWS_DEFAULT_REGION` environment variable if one is set. Use the owner of the repository the
workflow runs in, for example `geoffreyblake`. An account can have only one OIDC provider for
GitHub. If yours already has one, add `-c create_github_oidc_provider=false` to the deploy
command and the stack uses it.

The region must offer at least one of m9g.4xlarge, m8g.4xlarge and m7g.4xlarge, and the account
needs an EC2 On-Demand Standard instances quota of at least 16 vCPUs there.

Then, in the repository's settings, add two Actions variables: `AWS_ROLE_ARN`, whose value is
the stack's `GitHubRoleArn` output, and `AWS_REGION`, the region you deployed to.

The stack's tests need no AWS account:

```
$ pip install -r requirements-dev.txt
$ pytest tests
```

## Useful commands

 * `cdk ls`          list all stacks in the app
 * `cdk synth`       emits the synthesized CloudFormation template
 * `cdk deploy`      deploy this stack to the profile's region (needs `--parameters GitHubOwner=<owner>` the first time)
 * `cdk diff`        compare deployed stack with current state
 * `cdk docs`        open CDK documentation
