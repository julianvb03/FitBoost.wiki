## What is a Style Guide?

A programming style guide is a comprehensive document that establishes conventions, rules, and best practices for writing code in a specific programming language. The primary objectives of implementing a style guide are to:

- **Improve code readability**: Making code easier to understand for all team members
- **Enhance collaboration**: Ensuring consistent code format across different developers
- **Increase maintainability**: Simplifying long-term code maintenance and updates

For PHP development, we follow the **[PSR-12 Extended Coding Style](https://www.php-fig.org/psr/psr-12/)** standard, which provides detailed guidelines for consistent PHP code formatting.

## PSR-12 Key Standards

### File Formatting

- **Line endings**: Always use LF (Unix) line endings
- **File termination**: End files with a non-empty line followed by a single LF
- **PHP closing tags**: Never use `?>` in files containing only PHP code

### Line Structure

- **Length limits**: 
  - No strict maximum line length
  - Soft limit: 120 characters
  - Recommended: Maximum 80 characters per line
- **Trailing whitespace**: No trailing spaces allowed at the end of lines
- **Blank lines**: Permitted to improve code readability and organization
- **Statement structure**: One statement per line only

### Indentation Rules

- **Indentation method**: Use exactly 4 spaces for indentation
- **Tab prohibition**: Tabs are strictly forbidden for indentation
- **Consistency**: Maintain uniform indentation throughout the entire codebase

### Keywords and Data Types

- **Case sensitivity**: All PHP reserved keywords and data types must be in lowercase
- **Type declarations**: Always use short forms of type declarations:
  - `bool` instead of `boolean`
  - `int` instead of `integer`
  - `string` (already short form)
  - `float` instead of `double`

## Laravel Pint: Automated Code Formatting

[Laravel Pint](https://laravel.com/docs/12.x/pint) is an opinionated PHP code style fixer built on top of PHP-CS-Fixer. It automatically formats your code to comply with PSR-12 standards, eliminating manual formatting work and ensuring consistency across your entire project.

### Installation and Setup

```bash
# Install Laravel Pint as a development dependency
composer require laravel/pint --dev

# Configure Pint to use PSR-12 preset
./vendor/bin/pint --preset psr12

# Format the current project
./vendor/bin/pint

# If you user the helper repository and run the project with docker use
docker exec laravel_app /var/www/html/vendor/bin/pint
```
