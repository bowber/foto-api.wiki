## Table of content
- [Project structure](#project-structure)
- [Workflow](#workflow)
## Project structure
- `__test__`: all test files.
- `.github/workflows`: GitHub Action workflows.
- `src/handlers`: AWS Lambda function handlers.
- `src/types`: Typescript shared interfaces.
- `openapi.yaml`: OpenAPI document, used to generate some Typescript interface, create documentation automatically, and write tests quickly.
- `template.yaml`: AWS CloudFormation template file, used to create AWS resources conventionally and isolated from other projects.

## Workflow

### Local Debug
_Install dependencies:_
- Python 3.10
- Docker
- NodeJS v16.16.0
- SAM CLI v1.57.0
- AWS CLI 2.7.34
- NoSQL Workbench
- `npm install`
- `pip install cfn-flip`

_One-time Setup local environment:_
- `npm run setup`
- Open NoSQL Workbench > Amazon DynamoDB > Import data model > Import Cloudformation template JSON > Choose `cloudformation.json` file inside `build` folder, which is created in the previous step and can be updated by running `npm run setup-local:dynamodb:flip-template`

_Start local environment (dynamodb):_
- `npm run local`

_Invoke a function:_
- Run `npm run build` to build your project
- Run `npm run invoke` to invoke a sample function. Find more information in `package.json` > `"scripts"` > `"invoke"` section

_Testing_
- `npm run test`

### Deploy
- Code pushed to the **main** branch is automatically doing **unit testing** first, then being deployed to **Staging** environment for **integrated testing** before deploying to **Production** environment. More information can find in `.github/workflows` folder.
- You can create and push to a branch with its name starting with _"feature"_ to automatically deploy to a cloud environment separated from the Production and Staging environment and any other _"feature"_ branches, but using [Local Debugging](#local-debug) is recommended because it's faster if your local machine is not too old.