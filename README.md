# QA Test Scenarios Repository

This repository contains baseline test scenarios for all microservices in the Pulse application platform.

## Purpose

This repository serves as the **source of truth** for QA-defined test scenarios. It enables:

1. **Clear Documentation** - What needs to be tested for each API endpoint
2. **Traceability** - Map business requirements to unit tests
3. **Gap Analysis** - Identify missing test coverage
4. **Quality Standards** - Maintain consistent testing standards

## Repository Structure

```
qa-test-scenarios/
├── baseline/
│   ├── identity-service-baseline.yml
│   ├── customer-service-baseline.yml
│   └── ...
├── ai_cases/
│   ├── identity-service-ai.yml
│   ├── customer-service-ai.yml
│   └── ...
├── docs/
│   └── scenario-guidelines.md
└── README.md
```

### Directory Overview

- **baseline/** - QA-approved baseline scenarios (source of truth)
- **ai_cases/** - AI-generated scenario suggestions for review
- **docs/** - Documentation and guidelines

## Baseline Scenario Format

Scenarios are defined in YAML format with this structure:

```yaml
service: identity-service

# API Mapping (unique keys for each endpoint)
api_mapping:
  POST_Login: "POST /identity/login"
  POST_Register: "POST /identity/register"
  POST_VerifyOTP: "POST /identity/verify-otp"

# Scenarios organized by endpoint and category
POST_Login:
  happy_case:
    - "User login with valid username and password returns 200 OK with JWT token"
    - "User login with valid email and password returns access token and refresh token"
  
  error_case:
    - "User login with invalid credentials returns 401 Unauthorized"
    - "User login with empty password returns 400 Bad Request"
    - "User login with non-existent username returns 401 Unauthorized"
  
  security:
    - "User login attempt with SQL injection payload is rejected"
    - "User login enforces rate limiting after 5 failed attempts"

POST_Register:
  happy_case:
    - "User registration with valid data returns 201 Created with user ID"
  
  error_case:
    - "User registration with existing email returns 409 Conflict"
    - "User registration with invalid email format returns 400 Bad Request"
```

## Scenario Categories

### 1. **happy_case** (Priority: P2)
- Normal flow with valid inputs
- Expected successful outcomes
- Common use cases

### 2. **edge_case** (Priority: P2)
- Boundary conditions
- Special input values
- Less common but valid scenarios

### 3. **error_case** (Priority: P1)
- Invalid inputs
- Error handling
- Exceptional conditions

### 4. **security** (Priority: P0)
- Authentication/Authorization
- Input validation (SQL injection, XSS)
- Rate limiting
- Data protection

## How To: Add New Scenarios

### Step 1: Identify the API Endpoint

```yaml
api_mapping:
  POST_UpdateProfile: "POST /customer/profile"
```

### Step 2: Define Scenarios by Category

```yaml
POST_UpdateProfile:
  happy_case:
    - "Update customer profile with valid data returns 200 OK"
  
  error_case:
    - "Update profile with invalid phone format returns 400 Bad Request"
    - "Update profile without authentication returns 401 Unauthorized"
```

### Step 3: Assign Priorities

- **P0 (Critical)** - Security, Authentication
- **P1 (High)** - Error handling, Data validation
- **P2 (Normal)** - Happy paths, Common flows
- **P3 (Low)** - Edge cases, Nice-to-have

### Step 4: Commit and Push

```bash
git add baseline/customer-service-baseline.yml
git commit -m "Add profile update scenarios"
git push origin main
```

## Integration with Traceability System

### Workflow

1. **QA defines scenarios** in this repository
2. **Dev implements unit tests** in services repository
3. **Traceability engine** analyzes coverage automatically
4. **Reports show** which scenarios are covered/missing

### Running Analysis

The traceability system automatically:
- Loads scenarios from this repository
- Scans unit tests in services repository
- Matches tests to scenarios using AI
- Generates coverage reports

### Example Output

```
📊 Analyzing: identity-service
✓ Baseline: 15 scenarios
✓ Unit tests: 12 found

POST /identity/login:
  ✅ Covered: 4/5
  ⚠️  Gaps: 1 not covered

📈 Coverage: 80.0%
✅ Covered: 12/15
⚠️  Gaps: P0=0, P1=2, P2=1
```

## AI-Generated Scenarios

The system can generate scenario suggestions based on API specifications:

```bash
# In traceability-matrix-system
node bin/ai-generate identity-service
```

Generated scenarios are saved in `ai_cases/` for QA review:
- ✅ Approved scenarios → Move to `baseline/`
- ❌ Rejected scenarios → Delete or modify
- 📝 Modified scenarios → Edit then move to `baseline/`

## Best Practices

### Writing Good Scenarios

✅ **DO:**
- Be specific and clear
- Focus on one behavior per scenario
- Include expected outcomes
- Use consistent naming
- Group related scenarios

❌ **DON'T:**
- Write vague scenarios
- Combine multiple behaviors
- Omit error cases
- Duplicate scenarios
- Skip security tests

### Example: Good vs Bad

**Bad:**
```yaml
happy_case:
  - "Test login"
  - "Check if it works"
```

**Good:**
```yaml
happy_case:
  - "User login with valid credentials returns 200 OK with JWT token containing user ID and email"
```

### Naming Conventions

- **Endpoints:** Use HTTP method + action (e.g., `POST_Login`, `GET_UserProfile`)
- **Scenarios:** Start with subject, use present tense (e.g., "User logs in...")
- **Files:** Use `{service-name}-baseline.yml`

## CI/CD Integration

Scenarios are validated on every commit:

```yaml
# .github/workflows/validate.yml
name: Validate Scenarios

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Validate YAML
        run: |
          for file in baseline/*.yml; do
            echo "Validating $file"
            python -c "import yaml; yaml.safe_load(open('$file'))"
          done
```

## Contributing

### For QA Team

1. Review API specifications
2. Define test scenarios by category
3. Assign priorities
4. Create pull request
5. Wait for peer review
6. Merge to main

### For Dev Team

Developers can:
- Suggest missing scenarios
- Report unclear scenarios
- Request scenario clarification
- View coverage reports

## Related Repositories

- **pulse-services** - Service implementations and unit tests
- **traceability-matrix-system** - Automated coverage analysis

## Documentation

- [Scenario Writing Guidelines](docs/scenario-guidelines.md)
- [Priority Assignment Guide](docs/priorities.md)
- [Traceability System Guide](https://github.com/your-org/traceability-matrix-system/blob/main/docs/QA_GUIDE.md)

## Support

For questions or issues:
- Create an issue in this repository
- Contact QA team lead
- Check traceability documentation
