
## Overview
This document outlines the coding standards and best practices for our project. Following these guidelines ensures we write clean, readable, and maintainable code.

## General Principles

- Write clean, readable, and maintainable code
- Keep functions and components small and focused
- Keep styles at the bottom of component files
- Group related styles together
- Use meaningful style names

## Naming Conventions

### Meaningful Names
Choose names that clearly convey the purpose of variables, functions, and components.

```javascript
// Good
const customerName = "Prithvi";
const customerFullName = "Omi Rahman";

// Avoid
const cn = "Prithvi";
const u = "Omi Rahman";
```

### Case Standards

| Element | Convention | Examples |
|---------|------------|----------|
| Variables | camelCase | `userName`, `totalAmount` |
| Functions | verbNoun (camelCase) | `calculateTotal()`, `getUserById()` |
| Classes | PascalCase | `UserProfile`, `HomeScreen` |
| Constants | UPPER_SNAKE_CASE | `PRIMARY_COLOR`, `MAX_USERS` |
| Files - Components | PascalCase | `UserProfile.js`, `HomeScreen.js` |
| Files - Utilities | camelCase | `apiHelper.js`, `dateUtils.js` |
| Folders | lowercase or kebab-case | `components/`, `user-profile/` |

### Avoid Single-Letter Variables
Only use single-letter variables in loops (e.g., `i`, `j`, `k`).

```javascript
// Good
for (let index = 0; index < users.length; index++) {
    console.log(users[index]);
}

// Acceptable in loops
for (let i = 0; i < users.length; i++) {
    console.log(users[i]);
}
```

### Avoid Variable Shadowing
Don't reuse variable names in nested scopes.

```javascript
// Bad
function outerFunction() {
    let count = 10;
    function innerFunction() {
        const count = 20; // Shadows outer variable
        console.log(count);
    }
    innerFunction();
    console.log(count); // Prints 10, not 20
}

// Good
function outerFunction() {
    let outerCount = 10;
    function innerFunction() {
        const innerCount = 20;
        console.log(innerCount);
    }
    innerFunction();
    console.log(outerCount);
}
```

## Syntax and Formatting

### Quotes
Use single quotes unless writing JSON or the string contains single quotes.

```javascript
// Good
const message = 'Hello world';
const html = '<div id="my-div"></div>';

// When single quotes are in the string
const quote = "It's a beautiful day";
```

### Object Properties
Object properties need not be quoted unless required.

```javascript
const object = {
    name: 'bill',
    'class': 'user-name', // 'class' is reserved, so quoted
    age: 25
};
```

### Indentation & Spacing
- Use 2 spaces for indentation
- No trailing spaces or mixed tabs
- Space after commas and operators
- Space after keywords
- No spaces inside parentheses

```javascript
// Good
if (condition) {
    console.log('hi', name);
}

const result = a + b;
const list = [1, 2, 3, 4];
const obj = { 'key': 'value' };

getName(name);
```

### Curly Braces - K&R Style
Opening brace on the same line.

```javascript
// Functions
function addNumbers(a, b) {
    return a + b;
}

// Conditionals
if (x > 0) {
    console.log("Positive");
} else {
    console.log("Negative or zero");
}

// Loops
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

## Functions

### Function Naming
Use descriptive verb-noun combinations.

```javascript
// Good
function calculateTotal() { }
function getUserById() { }
function validateForm() { }

// Avoid
function calc() { }
function get() { }
function check() { }
```

### Function Parameters
- Limit parameters (prefer ≤ 4)
- Use objects for multiple parameters
- Parameter names should be meaningful

```javascript
// Good - few parameters
function calculateArea(width, height) {
    return width * height;
}

// Good - many parameters use object
function createUser(userData) {
    const { username, email, age, isActive } = userData;
    // Implementation
}

// Call with object
createUser({
    username: 'john_doe',
    email: 'john@example.com',
    age: 30,
    isActive: true
});
```

### Function Definition Formatting

```javascript
// Single line (short function)
function add(a, b) { return a + b; }

// Multi-line (long function)
function createUser(
    username,
    email,
    age,
    isActive
) {
    // Function body
}
```

### Return Statements
Document return values with comments/docstrings.

```javascript
/**
 * Returns user data as a dictionary
 * @param {number} id - User ID
 * @returns {object} User object
 */
function getUser(id) {
    return { id: id, name: "Alice" };
}
```

## Commenting

### When to Comment
- Explain complex logic
- Document functions, classes, and modules
- Clarify non-obvious code

```javascript
// Calculate GPA weighted by credit hours for all courses
const calculateGPA = (courses) => {
    if (!courses || courses.length === 0) {
        return 0;
    }

    const totalWeightedPoints = courses.reduce((sum, course) => {
        return sum + course.gradePoint * course.creditHours;
    }, 0);

    const totalCredits = courses.reduce((sum, course) => {
        return sum + course.creditHours;
    }, 0);

    return totalCredits ? totalWeightedPoints / totalCredits : 0;
};

// Don't comment obvious code
const count = 0; // Set count to zero - UNNECESSARY
```

### Comment Styles
```javascript
// Single line comment
const active = true; // User is active

/* Multi-line comment
   for longer explanations */

/**
 * JSDoc style for functions
 * @param {string} name - User's name
 * @returns {string} Greeting message
 */
function createGreeting(name) {
    return `Hello, ${name}!`;
}
```

## Styling Standards

### Style Organization
```javascript
// Styles at the bottom of component files
const styles = {
    container: {
        flex: 1,
        backgroundColor: '#fff',
    },
    title: {
        fontSize: 18,
        fontWeight: 'bold',
    },
    button: {
        padding: 10,
        borderRadius: 5,
    }
};

// Inline styling is allowed for dynamic values
<View style={[styles.box, { width: dynamicWidth }]} />
```

### No Plain Objects
Always use styled components or style objects.

```javascript
// Good
const styles = {
    container: {
        flex: 1,
    },
};

// Avoid
<div style={{ flex: 1 }}></div>
```

## Best Practices

### Avoid Hardcoding
```javascript
// Good
const MAX_RETRY_ATTEMPTS = 3;
const API_BASE_URL = 'https://api.example.com';

// Avoid
function fetchData() {
    return fetch('https://api.example.com/data', {
        retries: 3 // Hardcoded value
    });
}
```

### String Concatenation
```javascript
// Good - use template literals
const greeting = `Hello, ${userName}!`;

// Avoid string concatenation
const greeting = 'Hello, ' + userName + '!';
```

### Security Practices
- Always validate input
- Sanitize user data
- Use parameterized queries
- Follow principle of least privilege

### Version Control
Use meaningful commit messages:
```
feat: add user authentication
fix: resolve login page crash
docs: update API documentation
refactor: simplify data processing
```

## File Structure Example
```
src/
├── components/
│   ├── user-profile/
│   │   ├── UserProfile.js
│   │   └── UserAvatar.js
│   └── home-screen/
│       └── HomeScreen.js
├── utils/
│   ├── apiHelper.js
│   └── dateUtils.js
├── constants/
│   └── colors.js
└── styles/
    └── globalStyles.js
```

## Constants File Example
```javascript
// constants/colors.js
export const PRIMARY_COLOR = '#007AFF';
export const SECONDARY_COLOR = '#5856D6';
export const BACKGROUND_COLOR = '#FFFFFF';
export const TEXT_COLOR = '#000000';
```

---

*Last updated: ${new Date().toLocaleDateString()}*