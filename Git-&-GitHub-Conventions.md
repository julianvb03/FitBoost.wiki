## Commit Message Conventions

### Format Structure
Follow the Conventional Commits specification with this format:
```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Commit Types
- **feat**: New feature implementation
- **fix**: Bug fixes and error corrections
- **docs**: Documentation changes only
- **style**: Code formatting, missing semicolons, no logic changes
- **refactor**: Code restructuring without changing functionality
- **test**: Adding or updating tests
- **chore**: Maintenance tasks, dependency updates, build changes
- **other**: For changes beyond the scope of the previus
- **automatization**: For CI/CD and DevOps features

### Scope Examples
- **controller**: Changes to controller files
- **model**: Changes to model files
- **view**: Changes to view/template files
- **route**: Changes to routing configuration
- **database**: Database migrations, seeders
- **config**: Configuration file changes
- **api**: API-related changes
- **global**: For general changes on the structure of the repository

### Message Guidelines
- **Use imperative mood**: "Add feature" not "Added feature" or "Adding feature"
- **Capitalize first letter**: Start description with uppercase letter
- **No period at the end**: Keep descriptions concise without trailing punctuation
- **Limit subject line**: Maximum 50 characters for the subject line

---

## Pull Request Conventions

### Branch Naming
- **Feature branches**: `feature/brief-description` or `feat/brief-description`
- **Bug fixes**: `fix/brief-description` or `bugfix/brief-description`
- **Hotfixes**: `hotfix/brief-description`
- **Documentation**: `docs/brief-description`

### Pull Request Title
Follow the same format as commit messages:
```
<type>(<scope>): <brief description>
```

### Pull Request Description Template
```markdown
## Description
Brief description of changes made

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that causes existing functionality to change)
- [ ] Documentation update

## Testing
- [ ] Tests pass locally
- [ ] New tests added for new functionality
- [ ] Manual testing completed

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Code is commented where necessary
- [ ] Documentation updated if needed
- [ ] No debugging code left in files
```

### Review Requirements
- **Minimum reviewers**: Required the review of the Architecht 
- **Review scope**: Check code quality, functionality, and adherence to conventions
- **Merge restrictions**: No direct pushes to main branch
- **Status checks**: All CI/CD checks must pass before merge

### Protected Branches
- **main**: Ready code only
- **develop**: Integration branch for features

### Workflow Rules
- **Feature development**: Create feature branches from `develop`
- **Pull request target**: Feature branches merge into `develop`
- **Release process**: `develop` merges into `main`
- **Hotfixes**: Create from `main`, merge into both `main` and `develop`

### Branch Cleanup
- **Delete merged branches**: Remove feature branches after successful merge
- **Stale branch cleanup**: Review and remove inactive branches monthly
- **Local cleanup**: Regularly prune local branches with `git branch -d <branch-name>`

---

## Best Practices

### Commit Frequency
- **Atomic commits**: Each commit should represent a single logical change
- **Regular commits**: Commit frequently to avoid large, complex changesets
- **Meaningful commits**: Each commit should be potentially deployable

### Pull Request Size
- **Small PRs**: Keep pull requests focused and reviewable (ideally < 400 lines)
- **Single purpose**: One feature or fix per pull request
- **Clear scope**: Avoid mixing unrelated changes in a single PR

### Documentation Updates
- **README updates**: Update documentation for new features
- **Code comments**: Add comments for complex logic
- **API documentation**: Update API docs for endpoint changes
- **Wiki updates**: Update project wiki for significant changes
