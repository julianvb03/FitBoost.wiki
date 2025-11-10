## What is a Style Guide?

A programming style guide is a comprehensive document that establishes conventions, rules, and best practices for writing code in a specific programming language. The primary objectives of implementing a style guide are to:

- **Improve code readability**: Making code easier to understand for all team members
- **Enhance collaboration**: Ensuring consistent code format across different developers
- **Increase maintainability**: Simplifying long-term code maintenance and updates

For PHP development, we follow the **[PSR-12 Extended Coding Style](https://www.php-fig.org/psr/psr-12/)** standard, which provides detailed guidelines for consistent PHP code formatting.

## Laravel Pint: Automated Code Formatting

[Laravel Pint](https://laravel.com/docs/12.x/pint) is an opinionated PHP code style fixer built on top of PHP-CS-Fixer. It automatically formats your code to comply with PSR-12 standards, eliminating manual formatting work and ensuring consistency across your entire project.

### Usage
Run pint before eacho PR to development (this command is for use with the developer tools of the team)

```bash
docker exec laravel_app /var/www/html/vendor/bin/pint
```
