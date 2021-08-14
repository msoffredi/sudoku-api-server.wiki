# Local Environment

Local environment means any environment a developer sets up for development purposes. This page contains documentation on how to manage this API through a local environment, but only for development purposes.

## Start the API in a local environment

If you want to try the API locally, or connect a Sudoku app to this API locally, you will need to start the API in development more. To do so you can so:

```
$ sam local start-api
```

## Working on AWS services locally

When making changes to AWS services or configurations, deployment will happen automatically for production when a PR gets merged into `main` branch. However, that may not be ideal if you are not sure the changes will work. You can deploy changes to production from your local environment without creating a PR or merging to main by following the instructions on [this page](https://github.com/msoffredi/sudoku-api-server/wiki/Deploying-from-local).