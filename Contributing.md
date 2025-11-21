# Contributing

Thank you for your interest in contributing to HealthWeave! This guide will help you get started.

## Development Setup

### Prerequisites

1. **Node.js 18+** and npm
2. **Docker** and Docker Compose
3. **Git**
4. **Code Editor** (VS Code recommended)

### Getting Started

1. **Fork the Repository**

   ```bash
   git clone <your-fork-url>
   cd healthweave
   ```

2. **Set Up Development Environment**

   ```bash
   # Start LocalStack
   docker-compose up -d

   # Install dependencies
   cd backend && npm install
   cd ../frontend && npm install
   ```

3. **Start Development Servers**

   ```bash
   # Terminal 1 - Backend
   cd backend && npm run dev

   # Terminal 2 - Frontend
   cd frontend && npm run dev
   ```

## Development Workflow

### Branch Strategy

- `main`: Production-ready code
- `feature/*`: New features
- `fix/*`: Bug fixes
- `docs/*`: Documentation updates

### Making Changes

1. **Create a Branch**

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**

   - Write code following style guidelines
   - Add tests
   - Update documentation

3. **Test Your Changes**

   ```bash
   # Backend tests
   cd backend && npm test

   # Frontend tests
   cd frontend && npm test
   ```

4. **Commit Changes**

   ```bash
   git add .
   git commit -m "feat: add new feature"
   ```

5. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   # Create PR on GitHub
   ```

## Code Style

### TypeScript

- Use strict mode
- Avoid `any` types
- Use interfaces for data structures
- Follow existing code patterns

### Naming Conventions

- **Files**: `kebab-case.ts`
- **Classes**: `PascalCase`
- **Functions/Variables**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`

### Formatting

- Use 2 spaces for indentation
- Use semicolons
- Max line length: 100 characters
- Use trailing commas in objects/arrays

## Testing

### Writing Tests

**Backend:**

```typescript
// backend/src/services/__tests__/storage.test.ts
describe("StorageService", () => {
  it("should upload file to S3", async () => {
    // Test implementation
  });
});
```

**Frontend:**

```typescript
// frontend/src/components/__tests__/FileUpload.test.tsx
describe("FileUpload", () => {
  it("should handle file selection", () => {
    // Test implementation
  });
});
```

### Running Tests

```bash
# Backend
cd backend && npm test

# Frontend
cd frontend && npm test

# All tests
npm run test:all
```

## Documentation

### Code Documentation

**Functions:**

```typescript
/**
 * Upload and analyze health documents
 * @param files - Array of medical document files
 * @param patientContext - Optional patient context
 * @returns Analysis result with insights
 */
async analyzeDocuments(
  files: File[],
  patientContext?: string
): Promise<AnalyzeResponse> {
  // Implementation
}
```

**Classes:**

```typescript
/**
 * Service for managing health document storage in S3
 * Handles upload, download, and text extraction
 */
class StorageService {
  // Implementation
}
```

### Wiki Documentation

When adding features:

- Update relevant wiki pages
- Add examples
- Update architecture diagrams if needed
- Document configuration changes

## Pull Request Process

### PR Checklist

- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No console.logs or debug code
- [ ] Error handling is appropriate
- [ ] Security considerations addressed
- [ ] Performance implications considered

### PR Description

Include:

- **What**: What changes were made
- **Why**: Why these changes were needed
- **How**: How the changes work
- **Testing**: How to test the changes

### Review Process

1. **Automated Checks**

   - Linting
   - Tests
   - Build verification

2. **Code Review**

   - At least one approval required
   - Address all review comments
   - Update PR as needed

3. **Merge**
   - Squash and merge
   - Delete branch after merge

## Areas for Contribution

### High Priority

- **Authentication**: Cognito integration
- **Testing**: Increase test coverage
- **Documentation**: Improve wiki pages
- **Performance**: Optimization opportunities

### Medium Priority

- **Features**: New analysis capabilities
- **UI/UX**: Frontend improvements
- **Monitoring**: Enhanced observability
- **Security**: Security enhancements

### Low Priority

- **Refactoring**: Code cleanup
- **Documentation**: Examples and tutorials
- **Tooling**: Development tools
- **Examples**: Sample integrations

## Security Considerations

### Reporting Security Issues

**DO NOT** create public issues for security vulnerabilities.

Instead:

1. Email security@healthweave.com (or maintainer)
2. Include detailed description
3. Include steps to reproduce
4. Wait for response before disclosure

### Security Best Practices

- Never commit secrets
- Validate all inputs
- Use parameterized queries
- Follow principle of least privilege
- Keep dependencies updated

## Code of Conduct

### Our Standards

- Be respectful and inclusive
- Welcome newcomers
- Accept constructive criticism
- Focus on what's best for the project

### Unacceptable Behavior

- Harassment or discrimination
- Trolling or insulting comments
- Personal attacks
- Publishing others' private information

## Getting Help

### Resources

- **Documentation**: Check wiki pages
- **Issues**: Search existing issues
- **Discussions**: GitHub Discussions
- **Code**: Review existing code

### Asking Questions

When asking for help:

- Search existing issues first
- Provide context and code examples
- Include error messages
- Show what you've tried

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

## Thank You!

Your contributions make HealthWeave better for everyone. We appreciate your time and effort!

---

**Questions?** Open an issue or start a discussion on GitHub.
