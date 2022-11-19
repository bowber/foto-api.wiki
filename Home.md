## Table of content
- [Project structure](#project-structure)

## Project structure
- `__test__`: all test files.
- `.github/workflows`: GitHub Action workflows.
- `src/handlers`: AWS Lambda function handlers.
- `src/types`: Typescript shared interfaces.
- `openapi.yaml`: OpenAPI document, used to generate some Typescript interface, create documentation automatically, and write tests quickly.
- `template.yaml`: AWS CloudFormation template file, used to create AWS resources conventionally and isolated from other projects.
