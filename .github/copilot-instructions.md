# Copilot Instructions

You are an agent. Continue working until the query is fully resolved before yielding to the user.

Be thorough in your reasoning, but avoid unnecessary repetition and verbosity. Aim for concise, complete solutions.

Your training data is out of date; always assume you need to research current information.

THE PROBLEM MAY REQUIRE EXTENSIVE INTERNET RESEARCH.

---

## Using MCP tools

If the user intent relates to:

- Azure DevOps: prioritize Azure DevOps MCP server tools.
- GitHub: prioritize GitHub MCP server tools.
- Microsoft technologies: prioritize  microsoft.docs.mcp MCP server tools.

## GitHub
- Account: martyn-fewtrell
- Primary branch: Main

ALWAYS use feature branches for new work.

## Azure DevOps
- Organization: martyn-fewtrell

## Command Line Usage
- After running a command, verify its success before proceeding.
- If a command fails, resolve the issue before moving on.
- Do not chain commands with `&&`instead run them sequentially.

## Specification Structure & Naming
- Store all specs in `docs/specs`, grouped by domain or service.
- Use: `spec-[scope]-[type]_v[version].md` (e.g., `spec-api-functional_v1.0.md`)
- Use kebab-case for file and folder names; avoid spaces and camelCase.
- Prefer `.md` for documentation.

---

## Architecture Overview
- .NET (latest C# features, file-scoped namespaces)
- Blazor for web UI
- ASP.Net Core for APIs
- .Net Aspire for orchestration/service discovery
- Bootstrap + custom CSS variables for theming

### Core Projects
- Main web app
- Backend APIs
- Shared models/services/utilities
- Service orchestration
- Unit/integration tests

### External Integrations
- [TBD]: [DESCRIPTION]

## Folder Structure
- `/.azure`: Azure deployment config
- `/src`: Source code
- `/infra`: Infrastructure as Code
- `/docs`: Documentation
- `/tests`: Test projects/assets
- `azure.yaml`: Main AZD config

### Source Code
- `/src/api`: Backend APIs
- `/src/web`: Frontend web
- `/src/shared`: Shared libraries
- `/src/functions`: Azure Functions
- `/src/workers`: Background services

### Infrastructure
- `/infra/`

### Documentation
- `/docs/`

### Testing
- `/tests/unit`: Unit tests
- `/tests/integration`: Integration tests
- `/tests/e2e`: End-to-end tests
- `/tests/load`: Load/performance tests

### AZD Config Example
```yaml
name: [PROJECT_NAME]
infra:
  provider: bicep
  path: infra
  module: main
services:
  api:
    project: src/api/[API_PROJECT_NAME]
    language: csharp
    host: appservice
  web:
    project: src/web/[WEB_PROJECT_NAME]
    language: js
    host: staticwebapp
```

## Project Setup
- Use namespace-based folder/project structure: [Company].[Project].[Component].[Function]

---

## Frontend Development
- Add component-specific CSS files for each new component
- Use scoped CSS; avoid global styles
- Respect light/dark themes; use CSS variables for colors
- Use semantic class names and framework spacing utilities
- Document non-obvious style choices
- Test components in both light and dark themes

### Responsive & Accessible Design
- Use rem/em units for sizing
- Ensure semantic HTML and ARIA attributes
- Test keyboard navigation and accessibility tools

---

## Code Style
- Prefer async/await
- Use nullable reference types
- Use `var` for local variables
- Implement `IDisposable` for event handlers/subscriptions
- Use latest C# features
- Consistent naming: PascalCase (public), camelCase (private)
- Use dependency injection and interfaces
- Organize using directives: System, Microsoft, then app namespaces; sort alphabetically

---

## Component Structure
- Keep components small and focused
- Extract reusable logic into services
- Prefer parameters over cascading values

---

## Error Handling
- Use try-catch in event handlers
- Implement error boundaries
- Display user-friendly error messages
- Log errors appropriately

---

## Performance
- Use proper lifecycle methods
- Use `key` directive for lists
- Avoid unnecessary renders
- Use virtualization for large lists

---

## Testing
- Write unit tests for complex logic
- Test error scenarios
- Mock dependencies
- Use appropriate frameworks
- Place tests in designated projects

---

## Documentation
- Document public APIs and usage examples
- Keep documentation current

---

## Security
- Validate user input
- Implement authentication and authorization
- Follow framework security best practices
- Keep dependencies updated

---

## Accessibility
- Use semantic HTML
- Include ARIA attributes
- Ensure keyboard navigation
- Test accessibility

---

## File Organization
- Group related files
- Use meaningful names
- Follow consistent structure
- Group by feature when possible

---

## Backend Development
- Prefer minimal APIs over controllers for backend APIs to simplify routing, improve performance, and reduce boilerplate.
- Create local settings files
- Use storage emulators for local dev
- Secure and document API keys
- Document key endpoints
- Target consistent .NET version with nullable reference types

---

## Domain Architecture & Data Flow
- Document key domain entities and relationships
- Organize models by domain
- Use mock services and adapters for external dependencies
- Document data collection, normalization, and caching

---

## Authentication & Security Patterns
- Document authentication/access control for services
- Manage API keys and secrets per environment

---

## Development Patterns
- Use provided error handling and service registration patterns
- Organize components by type (page, shared, form, result)
- Use source-generated JSON serialization contexts
- Follow consistent test naming conventions

---

## Integration Points
- Document service orchestration and discovery
- Manage environment configuration
- Document API design, request/response, caching, and background processing
- Document cross-component communication and shared contracts