Hello World Service
================================================================================

- [Hello World Service](#hello-world-service)
  - [New Here? Start Here](#new-here-start-here)
  - [Using This Template](#using-this-template)
    - [Option A: with an AI assistant (recommended)](#option-a-with-an-ai-assistant-recommended)
    - [Option B: by hand](#option-b-by-hand)
      - [1. Rename the service](#1-rename-the-service)
      - [2. Wire up the stateless pipeline](#2-wire-up-the-stateless-pipeline)
      - [3. Decide on stateful infrastructure](#3-decide-on-stateful-infrastructure)
      - [4. Replace the Lambda logic](#4-replace-the-lambda-logic)
      - [5. Update tests](#5-update-tests)
      - [6. Update this README](#6-update-this-readme)
  - [Working With AI Assistants](#working-with-ai-assistants)
  - [Service Description](#service-description)
    - [Name \& responsibility](#name--responsibility)
    - [Description](#description)
    - [API Endpoints](#api-endpoints)
    - [Consumed Events](#consumed-events)
    - [Published Events](#published-events)
    - [(Internal) Data states \& persistence model](#internal-data-states--persistence-model)
    - [Major Business Rules](#major-business-rules)
    - [Permissions \& Access Control](#permissions--access-control)
    - [Change Management](#change-management)
      - [Versioning strategy](#versioning-strategy)
      - [Release management](#release-management)
  - [Infrastructure \& Deployment](#infrastructure--deployment)
    - [Stateful](#stateful)
    - [Stateless](#stateless)
    - [CDK Commands](#cdk-commands)
    - [Stacks](#stacks)
    - [Event Archive](#event-archive)
  - [Development](#development)
    - [Project Structure](#project-structure)
    - [Setup](#setup)
      - [Requirements](#requirements)
      - [Install Dependencies](#install-dependencies)
      - [First Steps](#first-steps)
    - [Linting \& Formatting](#linting--formatting)
    - [Testing](#testing)
  - [Glossary \& References](#glossary--references)


New Here? Start Here
--------------------------------------------------------------------------------

If you are not familiar with AWS, Lambda, EventBridge, or CDK, read the beginner guide first:

- [`docs/beginner-guide.md`](docs/beginner-guide.md)

That guide explains:

- what this service does in plain language
- what "stack" means in this repository
- how Lambda, EventBridge, IAM, and CDK fit together
- how deployment works across toolchain and environment stacks
- which files to read first


Using This Template
--------------------------------------------------------------------------------

This repository is a working "Hello World" example. To build a real service from it, do the
following **in this order**:

1. Create your new repository from this template (GitHub: **Use this template**), clone it, and
   create a branch. Pre-commit blocks commits to `main`.
2. Follow Option A or Option B below.
3. Search the code for `TODO:` and fill each one in. These mark the app logic that only you can write.
4. Run `make install`, `make check-all`, `cd app && make test`, and `pnpm test` (Docker must be running).

Renaming only changes the deployment side (stack, pipeline and repo names). The example events,
Lambda and EventBridge rule stay as Hello World until you replace them (steps 4 and 5 of Option B).

### Option A: with an AI assistant (recommended)

The repo ships a `use-template` skill that asks a few questions, renames everything, removes the
stateful stack if you do not need one, runs the checks, and lists the `TODO:` items left for you.

1. Open the repository in [Claude Code](https://claude.com/claude-code) or Kiro.
2. Ask: `use the use-template skill` (or just "turn this template into a new service").
3. Answer the questions, then review the table of names it shows and reply "yes".
4. Review the diff (`git diff`), then commit on your branch.

The skill never commits, pushes, creates the GitHub repository or deploys. See
[Working With AI Assistants](#working-with-ai-assistants) for more.

### Option B: by hand

Do the same work yourself with this checklist.

#### 1. Rename the service

| What | Where |
| ---- | ----- |
| Module directory name | Rename `app/hello_world/` to your service name in `snake_case`, and update the imports and the Lambda handler path in `infrastructure/stage/deployment-stack.ts` |
| Outgoing event source (CDK side) | `infrastructure/stage/constants.ts` → `OUTGOING_EVENT_SOURCE` |
| Outgoing event source and detail type (app side) | `app/<module>/lambdas/handler.py` → `EVENT_SOURCE`, `EVENT_DETAIL_TYPE`. Keep in sync with the constant above |
| Incoming event filter | `infrastructure/stage/constants.ts` → `INCOMING_EVENT_SOURCE`, `INCOMING_DETAIL_TYPE`, `INCOMING_WORKFLOW_NAME` |
| CDK stack name | `bin/deploy.ts` → `'OrcaBusStatelessHelloWorldStack'` |

#### 2. Wire up the stateless pipeline

In `infrastructure/toolchain/stateless-stack.ts`, update:

- `githubRepo` — your new GitHub repository name
- `stackName` — your CloudFormation stack name
- `pipelineName` — your CodePipeline name (convention: `OrcaBus-Stateless{ServiceName}`)

#### 3. Decide on stateful infrastructure

A _stateful_ resource is one that must be kept and not redeployed casually: a database, an S3
bucket or a queue. Lambda functions and EventBridge rules are _stateless_ and are not affected.

If your service needs a stateful resource: fill in the TODOs in `infrastructure/toolchain/stateful-stack.ts` and `bin/deploy.ts`.

If not (the usual case): delete `infrastructure/toolchain/stateful-stack.ts`, remove the
`StatefulStack` import and the `stateful` branch from `bin/deploy.ts`, remove the `cdk-stateful`
script from `package.json`, and remove the trailing TODO comment in `test/toolchain.test.ts`.

#### 4. Replace the Lambda logic

- `app/<module>/lambdas/handler.py` — replace the hello-world business logic
- `app/<module>/models.py` — replace the Pydantic models with your event shapes
- `infrastructure/stage/deployment-stack.ts` — adjust the Lambda and the EventBridge rule to match

Before inventing event names or shapes, check the platform rules (see
[`.ai/context/platform-rules.md`](.ai/context/platform-rules.md)).

#### 5. Update tests

- `app/tests/conftest.py` — update the sample event fixture
- `app/tests/test_handler.py` — rewrite tests for your handler
- `test/stage.test.ts` — update CDK assertions to match your stack resources

#### 6. Update this README

- Service name, description
- Consumed and published events tables
- Stateless resources list under [Stateless](#stateless)
- Remove the [Using This Template](#using-this-template) section
- In `AGENTS.md`, replace the "Template status" section with a short "Service" section (what it is, events consumed and emitted)


Working With AI Assistants
--------------------------------------------------------------------------------

This repo is set up so an AI coding assistant (Claude Code or Kiro) can work in it safely.
Everything is written once under [`.ai/`](.ai/README.md) and each tool only points there.

| File or folder | What it is for |
| -------------- | -------------- |
| `AGENTS.md` | Short rules every assistant reads first. `CLAUDE.md` imports it for Claude Code |
| `.ai/context/` | Facts about this repo (layout, commands, `app/` contract) and how to read the platform rules |
| `.ai/skills/` | Step-by-step procedures the assistant follows (the real instructions) |
| `.claude/skills/`, `.kiro/skills/` | Small stubs so each tool can find the skills |
| `.ai/logs/` | Output written by skills, such as dependency update logs |

**Skills available**

| Skill | Say something like | What it does |
| ----- | ------------------ | ------------ |
| `use-template` | "use the template", "rename hello-world to my service" | Converts this template into a new service. Removes itself when done |
| `update-dependencies` | "update dependencies" | Applies minor and patch updates, upgrades majors one step at a time after reading the release notes, and reverts and logs anything it is unsure about |

**Good practice**

- Work on a branch and review `git diff` before committing. Assistants do not commit or push unless you ask.
- Never paste secrets, tokens, or real patient or participant data into a prompt.
- Platform rules (event naming and design) live in the private `OrcaBus/ai-context` repository.
  The assistant reads them with the GitHub CLI, so run `gh auth login` first.
- AI output is not authoritative. You are responsible for the code you commit, so read it and run
  `make check-all` and the tests.
- After adding or changing a skill, run `python3 .ai/scripts/check_skills.py`.


Service Description
--------------------------------------------------------------------------------

### Name & responsibility

**Hello World** — a minimal Lambda service template for the OrcaBus platform.

### Description

This service demonstrates the canonical pattern for an event-driven Lambda microservice on OrcaBus:

1. An EventBridge rule filters `WorkflowRunStateChange` events from `orcabus.workflowmanager` for the `hello-world` workflow.
2. The matching events trigger a Python Lambda function.
3. The Lambda parses the incoming event using Pydantic models, extracts key fields, and emits a `HelloWorldEvent` back onto the `OrcaBusMain` event bus.

Use this repository as a starting point when building a new auxiliary service that reacts to OrcaBus events.

### API Endpoints

This service does not expose any API endpoints. It is purely event-driven.

### Consumed Events

| Name / DetailType            | Source                    | Schema Link | Description                                                                                   |
|------------------------------|---------------------------|-------------|-----------------------------------------------------------------------------------------------|
| `WorkflowRunStateChange`     | `orcabus.workflowmanager` |             | Fired on every state transition of a workflow run. Filtered to `workflow.name = hello-world`. |

### Published Events

| Name / DetailType   | Source                | Schema Link | Description                                         |
|---------------------|-----------------------|-------------|-----------------------------------------------------|
| `HelloWorldEvent`   | `orcabus.helloworld`  |             | Emitted after successfully processing a WRSC event. |

### (Internal) Data states & persistence model

This service is stateless. No data is persisted.

### Major Business Rules

- The Lambda only processes events for the `hello-world` workflow (enforced at the EventBridge rule level).
- A failed `put_events` call (non-zero `FailedEntryCount`) raises a `RuntimeError`, causing the Lambda to fail and triggering the standard retry/DLQ behaviour.

### Permissions & Access Control

No authentication or authorisation controls apply. The service is triggered exclusively via EventBridge rules and does not expose any user-facing interface.

### Change Management

#### Versioning strategy

Manual tagging of git commits following Semantic Versioning (semver) guidelines.

#### Release management

The service employs a fully automated CI/CD pipeline that automatically builds and releases all changes to the `main` branch across `beta`, `gamma`, and `prod` environments.


Infrastructure & Deployment
--------------------------------------------------------------------------------

Infrastructure is managed via CDK. This template provides two types of CDK entry points: `cdk-stateless` and `cdk-stateful`.

### Stateful

This service has no stateful resources. The `StatefulStack` is kept as a placeholder — if a future version of this service requires databases, buckets, or queues, fill in the TODOs in `infrastructure/toolchain/stateful-stack.ts`.

### Stateless

- **`HelloWorldFunction`** — Python 3.12 ARM64 Lambda, bundled via `PythonLayerVersion` from `app/requirements.txt`.
- **`WorkflowRunStateChangeRule`** — EventBridge rule on `OrcaBusMain` that matches `WorkflowRunStateChange` events where `detail.workflow.name = hello-world`.

### CDK Commands

#### What is `npx` and why do we use it?

`npx` runs a Node.js CLI tool that is installed locally in `node_modules/.bin/` without needing to install it globally. When you see `npx cdk`, it runs the CDK CLI bundled with this project rather than whatever version might be installed on your machine — ensuring everyone uses the same version.

This project also wraps common CDK commands behind `pnpm` scripts (e.g. `pnpm cdk-stateless`) so you rarely need to call `npx cdk` directly. Use `pnpm` scripts when available; fall back to `npx cdk` for one-off or advanced commands.

#### Deploy modes

The `deployMode` context variable controls which stacks are synthesised:

| `deployMode` | Description |
|---|---|
| `stateless` | Lambda functions, EventBridge rules, and other resources that can be redeployed safely |
| `stateful` | Databases, S3 buckets, queues — resources where redeployment may cause data loss |
| `direct` | Synthesises and deploys a specific stack directly to your current AWS credentials without going through CodePipeline — useful for fast iteration in dev |

#### `--require-approval never`

By default CDK will pause and ask for confirmation before creating or modifying IAM roles and security group rules. Passing `--require-approval never` skips that prompt. It is safe to use in development workflows where you own the account, but avoid it in production pipelines.

#### Common commands

```sh
# List all stacks in the project
pnpm cdk-stateless ls

# Deploy the toolchain pipeline (sets up CodePipeline in the bastion account)
pnpm cdk-stateless deploy OrcaBusStatelessHelloWorldStack

# Manually push a stack directly to dev (bypasses CodePipeline, useful for quick iteration)
npx cdk deploy -c deployMode=direct HelloWorldStack --require-approval never

# Manually deploy via the pipeline sub-stack path (beta / dev environment)
pnpm cdk-stateless deploy OrcaBusStatelessHelloWorldStack/DeploymentPipeline/OrcaBusBeta/HelloWorldStack

# Synthesise CloudFormation templates without deploying (good for reviewing changes)
pnpm cdk-stateless synth
```

> **Note:** `direct` mode deploys using your current AWS CLI credentials and region. Make sure you are logged into the correct account (`aws sts get-caller-identity`) before running a direct deploy.

All deployments go through the `DeploymentStackPipeline` construct, which handles cross-account role assumptions and applies the correct per-environment configuration from `config.ts`.

### Stacks

This CDK project manages multiple stacks. The root stack (the only one that does not include `DeploymentPipeline` in its stack ID) is deployed in the toolchain account and sets up a CodePipeline for cross-environment deployments to `beta`, `gamma`, and `prod`.

To list all available stacks, run:

```sh
pnpm cdk-stateless ls
```

Example output:

```sh
OrcaBusStatelessHelloWorldStack
OrcaBusStatelessHelloWorldStack/DeploymentPipeline/OrcaBusBeta/HelloWorldStack  (OrcaBusBeta-HelloWorldStack)
OrcaBusStatelessHelloWorldStack/DeploymentPipeline/OrcaBusGamma/HelloWorldStack (OrcaBusGamma-HelloWorldStack)
OrcaBusStatelessHelloWorldStack/DeploymentPipeline/OrcaBusProd/HelloWorldStack  (OrcaBusProd-HelloWorldStack)
```


### Event Archive

All OrcaBus events are recorded in a universal event archive, partitioned by date:

| Environment | S3 Path |
|-------------|---------|
| Dev | `s3://orcabus-universal-events-archive-843407916570/events/` |
| Prod | `s3://orcabus-universal-events-archive-472057503814/events/` |

Use the archive to replay or inspect past events when debugging or onboarding a new service.
You need AWS access to the relevant account to read these buckets.


Development
--------------------------------------------------------------------------------

### Project Structure

The root of the project is an AWS CDK project where the main application logic lives inside the `./app` folder.

The project is organized into the following key directories:

- **`./app`**: Contains the main application logic. You can open the code editor directly in this folder, and the application should run independently.

- **`./bin/deploy.ts`**: Serves as the entry point of the application. It initializes two root stacks: `stateless` and `stateful`. You can remove one of these if your service does not require it.

- **`./infrastructure`**: Contains the infrastructure code for the project:
  - **`./infrastructure/toolchain`**: Includes stacks for the stateless and stateful resources deployed in the toolchain account. These stacks primarily set up the CodePipeline for cross-environment deployments.
  - **`./infrastructure/stage`**: Defines the stage stacks for different environments:
    - **`./infrastructure/stage/config.ts`**: Contains environment-specific configuration files (e.g., `beta`, `gamma`, `prod`).
    - **`./infrastructure/stage/deployment-stack.ts`**: The CDK stack entry point for provisioning resources required by the application in `./app`.

- **`.github/workflows/pr-tests.yml`**: Configures GitHub Actions to run tests for `make check` (linting and code style), tests defined in `./test`, and `make test` for the `./app` directory. Modify this file as needed to ensure the tests are properly configured for your environment.

- **`./test`**: Contains tests for CDK code compliance against `cdk-nag`. You should modify these test files to match the resources defined in the `./infrastructure` folder.

### Setup

#### Requirements

```sh
node --version
v22.9.0

# Update Corepack (if necessary, as per pnpm documentation)
npm install --global corepack@latest

# Enable Corepack to use pnpm
corepack enable pnpm
```

#### Install Dependencies

To install all required dependencies, run:

```sh
make install
```

#### First Steps

Search for all instances of `TODO:` in the codebase and update them for your service. This
includes replacing placeholder values (such as stack names, GitHub repo, and pipeline names). See
[Using This Template](#using-this-template) for the full order of work.

### Linting & Formatting

Automated checks are enforced via pre-commit hooks, ensuring only checked code is committed. For details consult the `.pre-commit-config.yaml` file.

Manual, on-demand checking is also available via `make` targets. For details consult the `Makefile` in the root of the project.

To run linting and formatting checks on the root project, use:

```sh
make check
```

`make check` also verifies the AI skill stubs (`python3 .ai/scripts/check_skills.py`).
To also lint the app (Python), use `check-all` — this is what CI runs:

```sh
make check-all
```

To automatically fix issues with ESLint and Prettier, run:

```sh
make fix
```

### Testing

Unit tests are available for the Lambda handler and Pydantic models. Test code is hosted alongside business logic in `./app/tests/`.

```sh
# Python unit tests (no Docker required)
cd app && make test

# CDK infrastructure tests (requires Docker Desktop to be running)
pnpm test
```

> **Note:** The CDK tests synthesize the Lambda layer using Docker. If Docker is not running, `pnpm test` will fail with `Cannot connect to the Docker daemon`. Start Docker Desktop before running CDK tests locally.


Glossary & References
--------------------------------------------------------------------------------

For general terms and expressions used across OrcaBus services, please see the platform [documentation](https://github.com/OrcaBus/wiki/blob/main/orcabus-platform/README.md#glossary--references).

Service specific terms:

| Term           | Description                                                                                        |
|----------------|----------------------------------------------------------------------------------------------------|
| WRSC           | `WorkflowRunStateChange` — OrcaBus event emitted by the Workflow Manager on every state transition |
| `portalRunId`  | Unique identifier for a workflow run, used to correlate events across services                     |
| `OrcaBusMain`  | The shared AWS EventBridge event bus used by all OrcaBus services                                  |
