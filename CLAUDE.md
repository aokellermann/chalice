# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

AWS Chalice is a Python microframework for writing serverless applications that deploy to AWS Lambda and API Gateway. It provides decorator-based APIs for REST/WebSocket endpoints, scheduled tasks, S3/SNS/SQS/DynamoDB event handlers, and automatic IAM policy generation via static code analysis.

## Common Commands

### Testing

```bash
# Run all tests (unit + functional + integration)
make test

# Run unit tests only (fastest feedback loop)
uv run py.test tests/unit/

# Run functional tests only
uv run py.test tests/functional/

# Run a specific test file
uv run py.test tests/unit/test_app.py

# Run a specific test
uv run py.test tests/unit/test_app.py::TestChaliceClass::test_method_name

# Skip slow tests
uv run py.test --skip-slow tests/unit/

# Run with coverage
make coverage
```

### Linting & Type Checking

```bash
# Run all checks (flake8, pydocstyle, pylint, mypy, doc checks)
make check

# Run full PR gate (check + test)
make prcheck

# Individual tools
make pylint
make typecheck       # mypy
make doccheck        # sphinx + doc8
```

### Setup

```bash
# Install all dev/test dependencies
uv sync
```

## Architecture

### Core Application (`chalice/app.py`)

The `Chalice` class and `Blueprint` class define the decorator-based API (`@app.route()`, `@app.schedule()`, `@app.on_s3_event()`, etc.). This file also contains error classes, authorization handlers, CORS config, middleware support, and the `Response` class.

### Deployment Pipeline (`chalice/deploy/`)

Follows a **plan-execute pattern**:
1. `appgraph.py` builds a dependency graph of the application's resources
2. `planner.py` converts the graph into a sequence of deployment instructions (`APICall`, `StoreValue`, `RecordResource`)
3. `packager.py` creates Lambda deployment ZIPs/layers/images
4. `executor.py` executes the plan against AWS via `deployer.py`
5. `swagger.py` generates OpenAPI specs for API Gateway
6. `sweeper.py` handles cleanup of unused CloudFormation resources

### Static Code Analysis (`chalice/analyzer.py`)

Walks the Python AST to find boto3 client calls, performs type inference across assignments and function calls, and feeds results to `policy.py` to generate least-privilege IAM policies automatically.

### AWS Client Layer (`chalice/awsclient.py`)

`TypedAWSClient` wraps boto3 with type-safe methods for all AWS service interactions (Lambda, API Gateway, IAM, S3, CloudFormation, etc.), including error handling and retry logic.

### CLI (`chalice/cli/`)

Click-based CLI. `factory.py` uses the factory pattern to wire up dependencies. Entry point is `chalice.cli:main`.

### Configuration (`chalice/config.py`)

`Config` merges multiple sources with precedence: CLI flags > `.chalice/config.json` > defaults. Supports per-stage configuration (dev, prod, etc.).

### Local Development (`chalice/local.py`)

`LocalDevServer` simulates API Gateway locally, translating HTTP requests into Lambda events.

## Test Infrastructure

- **Unit tests** (`tests/unit/`): Isolated, no IO, fast
- **Functional tests** (`tests/functional/`): Full workflows with stubbed AWS calls
- **Integration tests** (`tests/integration/`): Real AWS resources, requires credentials
- `tests/conftest.py` provides `StubbedSession` and `StubBuilder` for mocking boto3

Uses `hypothesis` for property-based testing (CI sets `HYPOTHESIS_PROFILE=ci`).

## Code Standards

- Python 3.9+ (tested through 3.13)
- Type annotations required; mypy must pass in strict mode
- Uses type comments (not inline annotations) for historical Python 2/3 compat
- All PRs must pass `make prcheck`
- `chalice/vendored/` contains vendored botocore code — avoid modifying
