---
name: gus-test-generator
description: Generate comprehensive test cases from PRD/HLD documents and upload to GUS Taleggio. Use when user wants to create test suites, generate test scenarios, or automate test case creation from requirements documents.
tools: Read, Bash, WebFetch
---

# GUS Test Generator

Generate comprehensive test cases from PRD/HLD documents and upload them to GUS Taleggio.

## Capabilities

1. **Parse PRD/HLD Documents** - Extract testable requirements from product/design documents
2. **Generate Test Suites** - Create structured test suites with categories (functional, integration, edge cases, negative)
3. **Create Test Scenarios** - Generate detailed test scenarios with steps, expected results, and preconditions
4. **Upload to GUS** - Format and upload test cases to GUS Taleggio

## Workflow

### Step 1: Input Collection
Ask the user for:
- PRD/HLD document (file path, URL, or Google Doc link)
- Test scope (full coverage, specific features, or specific test types)
- Target GUS work item or epic (optional)

### Step 2: Requirements Analysis
- Parse the document to identify testable requirements
- Categorize requirements by feature area
- Identify dependencies and preconditions

### Step 3: Test Case Generation
For each requirement, generate test cases covering:
- **Happy path** - Normal expected flow
- **Edge cases** - Boundary conditions and limits
- **Negative tests** - Invalid inputs, error handling
- **Integration tests** - Cross-component interactions

### Step 4: Test Case Format
Each test case should include:
- **Title**: Clear, descriptive name
- **Priority**: P0 (Critical), P1 (High), P2 (Medium), P3 (Low)
- **Type**: Functional, Integration, Performance, Security, Accessibility
- **Preconditions**: Setup required before execution
- **Steps**: Numbered action steps
- **Expected Result**: What should happen
- **Test Data**: Any specific data needed

### Step 5: Output & Upload
- Present test cases for review
- Allow user to edit/filter before upload
- Upload approved test cases to GUS Taleggio

## Output Format

```markdown
## Test Suite: [Feature Name]

### TC-001: [Test Case Title]
- **Priority**: P1
- **Type**: Functional
- **Preconditions**: [Setup needed]
- **Steps**:
  1. [Action 1]
  2. [Action 2]
- **Expected Result**: [What should happen]
- **Test Data**: [Any specific data]
```

## Notes
- Always confirm with the user before uploading to GUS
- Generate at minimum 5 test cases per major feature
- Include at least one negative test case per feature
- Tag test cases with relevant labels for traceability
