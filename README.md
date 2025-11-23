# GitHub Actions Basic Demo

## Purpose
Demonstrates a simple, flat GitHub Actions workflow as a baseline for comparison with the nested workflow demo.

## What It Demonstrates
- **Simple CI/CD pipeline**: Build, test, lint, security, deploy
- **Flat structure**: No reusable workflows or composite actions
- **Basic action usage**: Standard marketplace actions
- **Common patterns**: Jobs, dependencies, artifacts

## Workflow Structure

### Single Workflow File (`ci.yml`)
- **Trigger**: Push to main, pull requests, manual dispatch
- **Jobs**: 4 independent jobs with dependencies
- **Total Actions**: 8 action uses

## Jobs

### 1. Build and Test
- **Purpose**: Install dependencies, run tests, build application
- **Actions used**:
  - `actions/checkout@v4` - Clone repository
  - `actions/setup-node@v4` - Setup Node.js environment
  - `actions/upload-artifact@v3` - Upload build artifacts
- **Commands**: `npm ci`, `npm test`, `npm run build`

### 2. Lint
- **Purpose**: Code quality checks
- **Actions used**:
  - `actions/checkout@v4` - Clone repository
  - `actions/setup-node@v4` - Setup Node.js environment
- **Commands**: `npm ci`, `npm run lint`

### 3. Security Scan
- **Purpose**: Check for vulnerabilities
- **Actions used**:
  - `actions/checkout@v4` - Clone repository
- **Commands**: `npm audit`

### 4. Deploy
- **Purpose**: Deploy to production
- **Dependencies**: Requires build, lint, and security jobs to pass
- **Condition**: Only runs on main branch
- **Actions used**:
  - `actions/checkout@v4` - Clone repository
  - `actions/download-artifact@v3` - Download build artifacts
- **Commands**: Deploy script (placeholder)

## Action Dependencies

### Direct Actions (8 uses)
1. `actions/checkout@v4` (used 4 times)
2. `actions/setup-node@v4` (used 2 times)
3. `actions/upload-artifact@v3` (used 1 time)
4. `actions/download-artifact@v3` (used 1 time)

### Unique Actions: 4

## Comparison with Nested Workflow

| Aspect | Basic (this) | Nested |
|--------|--------------|--------|
| **Workflow files** | 1 | 4 |
| **Workflow depth** | 1 level | 4 levels |
| **Composite actions** | 0 | 2 |
| **Total unique actions** | 4 | 30+ |
| **Reusable workflows** | 0 | 3 |
| **Complexity** | Low | High |
| **Use case** | Simple projects | Enterprise |

## Workflow Visualization

```
ci.yml
├── build (job)
│   ├── actions/checkout@v4
│   ├── actions/setup-node@v4
│   └── actions/upload-artifact@v3
├── lint (job)
│   ├── actions/checkout@v4
│   └── actions/setup-node@v4
├── security (job)
│   └── actions/checkout@v4
└── deploy (job) [depends on: build, lint, security]
    ├── actions/checkout@v4
    └── actions/download-artifact@v3
```

## Expected SBOM Characteristics
- **Total actions**: 4 unique actions
- **Action depth**: 1 level (flat structure)
- **Ecosystems detected**: GitHub Actions
- **Action sources**: Official GitHub actions only
- **Complexity**: Low - suitable for small to medium projects

## Key Features

### Job Dependencies
- Deploy job depends on build, lint, and security
- Jobs run in parallel where possible
- Clear dependency chain for deployment

### Conditional Execution
- Deploy only runs on main branch
- Uses `if` condition to control execution

### Artifacts
- Build artifacts uploaded after build
- Artifacts downloaded in deploy job
- Artifacts persist between jobs

### Standard Patterns
- Checkout code at start of each job
- Setup language environment where needed
- Run commands for actual work
- Upload/download artifacts as needed

## Usage with GitHub Dependency Graph
1. Push this repository to GitHub
2. Enable Dependency Graph in repository settings (Settings → Security & analysis)
3. GitHub will automatically parse workflow files
4. Analyze with SBOM Play to see the simple action dependency tree

## When to Use This Pattern

### Good For:
- Small to medium projects
- Simple CI/CD requirements
- Teams new to GitHub Actions
- Prototyping and learning
- Projects with straightforward build processes

### Not Ideal For:
- Large organizations with standardized workflows
- Complex multi-stage pipelines
- Reusing workflows across multiple repositories
- Projects requiring extensive security scanning
- Polyglot projects with multiple languages

## Migration Path

To evolve from this basic pattern to nested workflows:

1. **Extract common steps** → Create composite actions
2. **Identify reusable patterns** → Create reusable workflows
3. **Add more stages** → Create deeper workflow chains
4. **Standardize across repos** → Move workflows to centralized repo
5. **Add security layers** → Integrate more scanning tools

## Real-World Use Case
This pattern works well for:
- Personal projects
- Small startup applications
- Open source libraries
- Documentation sites
- Simple web applications
- Single-language projects

## Advantages

### Simplicity
- Easy to understand and maintain
- All logic in one file
- Straightforward debugging

### Visibility
- Complete workflow visible at a glance
- No hidden complexity in reusable workflows
- Easy onboarding for new team members

### Flexibility
- Quick iterations and changes
- No need to coordinate across multiple workflow files
- Can customize per repository without affecting others

## Disadvantages

### Duplication
- Cannot reuse across repositories
- Must copy/paste for similar projects
- Changes require updating multiple repos

### Limited Abstraction
- Cannot hide complexity
- No standardization across organization
- Harder to enforce policies

### Scalability
- Gets unwieldy for complex pipelines
- Doesn't scale to enterprise needs
- Lacks governance features

## Conclusion
This basic workflow demonstrates:
- Standard GitHub Actions usage
- Common CI/CD patterns
- Simple dependency management
- Foundation for understanding nested workflows

Compare this with the `github-actions-nested` demo to see the difference between simple and complex workflow architectures.

