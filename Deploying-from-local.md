# Deploying the Sudoku API from a local development environment

You may want to deploy the app from your local environment **ONLY** if you are working on changes to the deployment configuration or services integrated within the app. Otherwise, the app will deploy automatically when a PR is merged into `main`.

## Pre-requisites

- You need [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) installed on your computer
- You need AWS [configured](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html) with an AWS account with enough privileges
- You need AWS [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html) installed on your computer
- You need [Docker](https://docs.docker.com/get-docker/) installed in your computer

## Steps

- Build your app
- (Optional) Test your app (if the build finished without errors)
- Deploy your app (if the build and tests finished without errors

## Build

```
$ sam build --use-container
```

This should build the app artifacts in a folder `.aws-sam`. This is the folder SAM will use to deploy to AWS.

## Deploy

```
$ sam deploy --no-confirm-changeset --no-fail-on-empty-changeset --stack-name sudoku-api --s3-bucket sudoku-api-production --capabilities CAPABILITY_IAM --region us-east-1
```

This will deploy the app to AWS. SAM will only perform the tasks needed. For example if the domain name is already configured correctly and did not change, it will not recreate.
