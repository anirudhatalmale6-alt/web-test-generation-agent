# Web Test Generation Agent

This project contains a Claude Code custom agent for automated test script generation.

## Agent

- web-test-generation-agent.md - Generates test scripts from user-provided test steps across 4 frameworks: Playwright (primary), k6, Selenium, LoadRunner

## Usage

Select "Web Test Generation Agent" from the agent picker in Claude Code, then:
- Provide detailed test steps (numbered list of actions)
- Reference the sample testdata.csv in tests/test-data/ for test case definitions
- Ask for specific framework output: Playwright, k6, Selenium, or LoadRunner

## Test Data

Sample test cases are in tests/test-data/testdata.csv (20 test cases for a mini e-commerce portal - 10 positive, 10 negative)

## Output Structure

Generated tests follow this organization:
- tests/pages/ - Page Object Model classes
- tests/data/ - Test data files
- tests/specs/ - Test specifications
- k6/ - k6 load test scripts
- selenium/ - Selenium test classes
- loadrunner/ - LoadRunner C scripts
