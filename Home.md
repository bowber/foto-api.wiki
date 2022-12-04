## Table of content
- [Project structure](#project-structure)
- [[Workflow](https://github.com/bowber/foto-api/wiki#workflow)
## Project structure
- `__test__`: all test files.
- `.github/workflows`: GitHub Action workflows.
- `src/handlers`: AWS Lambda function handlers.
- `src/types`: Typescript shared interfaces.
- `openapi.yaml`: OpenAPI document, used to generate some Typescript interface, create documentation automatically, and write tests quickly.
- `template.yaml`: AWS CloudFormation template file, used to create AWS resources conventionally and isolated from other projects.

## Workflow

### Local debug
Install dependencies:
- Python 3.10
- Docker
- NodeJS v16.16.0
- SAM CLI v1.57.0
- AWS CLI 2.7.34
- NoSQL Workbench
- `npm install`
- `pip install cfn-flip`

One-time Setup local environment:
- `npm run setup`
- Open NoSQL Workbench > Amazon DynamoDB > Import data model > Import Cloudformation template JSON > Choose `cloudformation.json` file inside `build` folder, which is created on previous step and can be updated by running `npm run setup-local:dynamodb:create-table`

Start local environment
- `npm run local`

### Deploy
