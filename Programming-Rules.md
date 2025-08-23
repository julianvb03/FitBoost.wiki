# Programming Conventions and Rules

## Overview

This section defines the programming conventions and rules that must be followed throughout the project development. These guidelines ensure a smooth development process for all team members involved. The conventions are organized into different sections covering Controllers, Models, Views, and Routes.

> **⚠️ Important Notice**: Failure to follow these programming rules without acceptable justification will result in commit rejection and redirection to this page for review.

---

## Controllers

### Type Parameters and Return Types
- **Always properly type function parameters and return types**
- Use strict typing to improve code reliability and IDE support
- Example: `public function show(int $id): JsonResponse`

### Avoid Reusable Logic
- **Controllers are not the place for reusable logic**
- Move shared functionality to external utilities, services, or helper classes
- **Validations must be handled through `app/Http/Requests`** directory
- Keep controllers thin and focused on HTTP request/response handling

### Remove Debug Helpers
- **Remove all debugging aids before committing**
- This includes: `dd()`, `dump()`, `echo`, `var_dump()`, `print_r()`, etc.
- Use proper logging mechanisms instead of debug statements in production code

### ViewData Convention
- **All information passed from controllers to views must be sent in an associative array called `viewData`**
- This standardizes data passing and improves code consistency
- Example: `return view('users.show', compact('viewData'));`

### Single Responsibility Principle
- **Each controller must have well-defined and isolated logic**
- A controller like `UserController` should only be responsible for operations on that specific entity
- Avoid mixing concerns or handling multiple unrelated entities in one controller

### Exception Handling
- **Guarantee application stability and provide detailed error feedback**
- Implement proper try-catch blocks where necessary
- Use appropriate HTTP status codes and error messages
- Log errors appropriately for debugging purposes

---

## Models

### Attributes Documentation
Define class attributes using proper PHPDoc documentation:

```php
/**
 * $this->attributes['id'] - int - contains the primary key
 * $this->attributes['name'] - string - contains the name
 * $this->supplements - Supplement[] - contains associated supplements
 */
```

### Primary Key Management
- **Avoid using setters for primary keys like `id`**
- Let Eloquent handle primary key assignment automatically
- Primary keys should be immutable after creation

### Timestamp Getters
- **Always create getters for `created_at` and `updated_at` timestamps**
- Implement custom formatting methods when needed
- Example: `getCreatedAtFormattedAttribute()`

### Eloquent Relationships
- **Implement relationships using Eloquent's built-in methods**
- Use `belongsTo`, `hasMany`, `hasOne`, `belongsToMany`, etc.
- Define inverse relationships for better query optimization

### Mass Assignment Protection
- **Protect against mass assignment vulnerabilities**
- Use `$fillable` to specify allowed attributes, or `$guarded` to specify protected ones
- Never leave models completely unguarded

---

## Views

### Blade Templating Structure
- **Create a folder for each entity represented by a controller**
- Follow the naming convention: `controllerMethod.blade.php`
- Example: `users/show.blade.php`, `products/create.blade.php`

### Attribute Access
- **Access object attributes via getters**
- Example: `$pet->getId()` instead of direct property access
- This ensures proper encapsulation and data formatting

### Layout Inheritance
- **All views should extend `layouts.app`**
- **Exception**: Admin views must extend `layouts.admin`
- This maintains consistent styling and structure across the application

### CSS Organization
- **Admin-specific styles belong in `admin.css`**
- **Application-wide styles belong in `app.css`**
- Keep styles organized and avoid mixing admin and public styles

### Internationalization
- **Display text using the `lang()` function for all static content**
- **Exception**: When content is extracted from a variable or database
- Example: `{{ __('welcome.message') }}` instead of hard-coded strings

### Dynamic Form Options
- **Never hard-code form options in Blade files**
- All form options with multiple choices must be sent from the controller
- This allows for better maintainability and dynamic content management

---

## Routes

### Route Naming
- **Each route must be associated with a name**
- Always use named routes to refer to them within views or controllers.

### Controller Association
- **Each route must be associated with a controller method**
- Avoid anonymous functions in route definitions
- Use proper controller references for better organization

### No Application Logic
- **Routes must not contain application logic**
- Keep routes clean and focused on directing requests to appropriate controllers
- Business logic belongs in controllers, services, or models

### String-Based References
- **Each route must be defined with string-based reference exclusively**