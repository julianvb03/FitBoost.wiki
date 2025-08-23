# Programming Conventions and Rules

## Overview

This section defines the programming conventions and rules that must be followed throughout the project development. These guidelines ensure a smooth development process for all team members involved. The conventions are organized into different sections covering Controllers, Models, Views, and Routes.

> **⚠️ Important Notice**: Failure to follow these programming rules without acceptable justification will result in commit rejection and redirection to this page for review.

---

## Controllers

- **Type Parameters and Return Types**: Always properly type function parameters and return types
- **Avoid Reusable Logic**: Move shared functionality to utilities/services, use `app/Http/Requests` for validations
- **Remove Debug Helpers**: Remove all debugging aids like `dd()`, `dump()`, `echo` before committing
- **ViewData Convention**: Pass all view information in an associative array called `viewData`
- **Single Responsibility Principle**: Each controller handles operations for one specific entity only
- **Exception Handling**: Implement proper try-catch blocks and provide detailed error feedback

---

## Models

- **Attributes Documentation**: Define class attributes using proper PHPDoc documentation
- **Primary Key Management**: Avoid using setters for primary keys like `id`, let Eloquent handle them
- **Timestamp Getters**: Always create getters for `created_at` and `updated_at` timestamps
- **Eloquent Relationships**: Use built-in methods like `belongsTo`, `hasMany`, `hasOne`, `belongsToMany`

### Example Documentation
```php
/**
 * $this->attributes['id'] - int - contains the primary key
 * $this->attributes['name'] - string - contains the name
 * $this->supplements - Supplement[] - contains associated supplements
 */
```

---

## Views

- **Blade Templating Structure**: Create a folder for each entity, follow naming convention `controllerMethod.blade.php`
- **Attribute Access**: Access object attributes via getters like `$pet->getId()` instead of direct property access
- **Layout Inheritance**: All views extend `layouts.app`, admin views extend `layouts.admin`
- **CSS Organization**: Admin styles in `admin.css`, app-wide in `app.css`, create dedicated CSS files like `public/css/supplement/index.css`
- **Internationalization**: Use `lang()` function for static content, except when content comes from variables
- **Dynamic Form Options**: Never hard-code form options, send them from the controller

---

## Routes

- **Route Naming**: Each route must be associated with a name using format `'controllerName.controllerMethod'`
- **Controller Association**: Each route must be associated with a controller method, avoid anonymous functions
- **No Application Logic**: Routes must not contain business logic, keep them clean and focused
- **String-Based References**: Use controller class references like `[UserController::class, 'method']`