# Web Test Generation Agent

A Claude Code custom agent that generates production-ready test automation scripts from user-provided test steps. Supports Playwright (primary), k6, Selenium, and LoadRunner.

## What It Does

- Generates Page Object Model (POM) based Playwright TypeScript tests
- Creates k6 load test scripts from UI flows
- Produces Selenium WebDriver Java test classes
- Generates LoadRunner C scripts with transactions
- Reads existing workspace patterns and follows your conventions
- Uses testdata.csv for test case definitions

## Setup

### For Copilot Team (GitHub Copilot with Claude)

1. Copy the `.github/agents/web-test-generation-agent.md` file into your project's `.github/agents/` directory
2. Optionally copy `tests/test-data/testdata.csv` as a sample reference
3. Open the project in VS Code with Claude Code extension installed
4. In Claude Code chat, select "Web Test Generation Agent" from the agent picker at the bottom
5. The agent uses `Claude Sonnet 4.6 (copilot)` model through your Copilot subscription

### For Bedrock Team (Claude through AWS Bedrock)

1. Copy the `.github/agents/web-test-generation-agent-bedrock.md` file into your project's `.github/agents/` directory
2. Rename it to `web-test-generation-agent.md` (remove the -bedrock suffix)
3. Configure Claude Code to use Bedrock as provider:
   - Open Claude Code settings
   - Set API provider to AWS Bedrock
   - Configure your AWS region and credentials
4. The agent uses `us.anthropic.claude-sonnet-4-6-20250514-v1:0` model through your Bedrock access

### Alternative: Claude Code CLI

```bash
cd your-project
claude
# Select the agent from the picker
```

## How to Use

Once the agent is selected in Claude Code:

```
# Generate Playwright tests from steps
"Generate Playwright tests for:
1. Navigate to homepage
2. Click Login
3. Enter email and password
4. Verify dashboard loads"

# Generate k6 load test
"Create a k6 load test for the checkout flow"

# Generate from CSV
"Read testdata.csv and generate Playwright tests for all test cases"

# Generate all frameworks
"Generate Playwright, k6, Selenium, and LoadRunner scripts for the login flow"
```

## Sample Test Data

The `tests/test-data/testdata.csv` file contains 20 sample test cases for a mini e-commerce portal:
- 10 positive cases (registration, login, browse, cart, checkout, search)
- 10 negative cases (duplicate email, wrong password, invalid IDs, empty cart)

Replace this with your project's test cases to generate scripts tailored to your application.

## Integrating Into Your Project

```bash
# From your project root
mkdir -p .github/agents
cp web-test-generation-agent.md .github/agents/

# Optionally add sample test data
mkdir -p tests/test-data
cp testdata.csv tests/test-data/
```

The agent reads your existing test patterns (page objects, helpers, config) and generates tests matching your conventions.
