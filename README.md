# Task 24 – Legacy Code Modernisation
## PHP Student Management System

A legacy PHP Student Management module modernised using AI-assisted development techniques. This project demonstrates how to improve code quality, security, maintainability, and PHP 8+ compatibility while preserving existing application functionality.

## 🎯 Project Objective

To analyse and modernise a sample legacy PHP Student Management module using modern PHP practices, PDO, MySQL, and PHPUnit while maintaining backward compatibility and verifying behaviour through regression testing.

## ✨ Application Features

The project includes two separate implementations:

### 1. Legacy Application
- Student registration
- Student listing
- Student information update
- Student deletion
- Database connection

### 2. Modernised Application
- Improved code structure
- Reusable functions
- Separate database connection logic
- PDO prepared statements
- Input validation
- Improved error handling
- PHP 8+ compatibility
- Secure database operations

## 🔍 Legacy Code Analysis

The legacy implementation is reviewed to identify common problems:

- Outdated PHP coding practices
- Duplicated code
- Poor database connection management
- Unsafe SQL query handling
- Missing input validation
- Potential SQL injection vulnerabilities
- Weak error handling
- Difficult-to-maintain code structure

Detailed findings are documented in `docs/legacy_analysis.md`.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8+ | Backend development |
| MySQL | Relational database |
| PDO | Secure database connectivity |
| PHPUnit | Automated testing |
| Composer | Dependency management |
| AI Assistance | Code analysis and refactoring support |

## 🏗️ Modernisation Approach

The project follows a structured modernisation process:

1. **Legacy Analysis** – Review the original code and identify technical issues.
2. **Baseline Testing** – Write tests for expected legacy behaviour before refactoring.
3. **Refactoring** – Improve naming, structure, database handling, and validation.
4. **PHP Upgrade** – Check compatibility with PHP 8+.
5. **Regression Testing** – Run equivalent tests against both implementations.
6. **Risk Documentation** – Identify upgrade risks and document rollback procedures.

## 📁 Project Structure

```text
Task_24_Legacy_Code_Modernisation/
│
├── README.md
│
├── legacy/
│   └── StudentManager.php
│
├── modernised/
│   ├── StudentManager.php
│   ├── Database.php
│   └── StudentValidator.php
│
├── tests/
│   ├── LegacyBehaviourTest.php
│   └── ModernisedBehaviourTest.php
│
├── docs/
│   ├── legacy_analysis.md
│   ├── refactoring_plan.md
│   ├── modernisation_risks.md
│   ├── behaviour_comparison.md
│   └── rollback_plan.md
│
├── composer.json
├── learning_notes.md
└── ai_usage.md
```

## ⚙️ Installation and Setup

### Prerequisites

- PHP 8.0 or later
- MySQL Server
- Composer
- PHPUnit
- PHP PDO MySQL extension

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Task_24_Legacy_Code_Modernisation
```

### 2. Install Dependencies

```bash
composer install
```

### 3. Configure Environment Variables

Configure the following environment variables:

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=student_management
DB_USER=your_database_user
DB_PASSWORD=your_database_password
```

Use environment variables for database configuration. Never commit actual credentials or `.env` files to GitHub.

### 4. Database Setup

1. Start the MySQL server.
2. Create the `student_management` database.
3. Configure the database connection.
4. Ensure the required student table exists.
5. Run the application tests.

## 🧪 Testing

PHPUnit is used to verify the expected functionality of both implementations.

Run all tests:

```bash
vendor/bin/phpunit tests
```

Run legacy behaviour tests:

```bash
vendor/bin/phpunit tests/LegacyBehaviourTest.php
```

Run modernised behaviour tests:

```bash
vendor/bin/phpunit tests/ModernisedBehaviourTest.php
```

### Testing Coverage

- Student registration
- Student listing
- Student updates
- Student deletion
- Database operations
- Input validation
- Invalid input handling
- SQL injection protection
- Regression behaviour

**Test Results:** Actual PHPUnit results must be recorded after executing the tests. Do not assume that tests pass without verification.

## 🔐 Security Improvements

The modernised implementation focuses on:

- PDO prepared statements to prevent SQL injection.
- Environment variables for database credentials.
- Input validation before database operations.
- Improved exception handling.
- Separation of database logic from business logic.
- Avoiding exposure of sensitive database information.

## 📊 Behaviour Comparison

| Area | Legacy Version | Modernised Version |
|---|---|---|
| Code structure | Basic / less organised | Modular |
| Database access | Legacy handling | PDO |
| SQL queries | Review required | Prepared statements |
| Validation | Limited | Improved |
| Error handling | Basic | Structured |
| Code reuse | Limited | Reusable functions |
| PHP compatibility | Must be checked | Targeted for PHP 8+ |
| Maintainability | Difficult | Improved |

The detailed comparison is available in `docs/behaviour_comparison.md`.

## ⚠️ Modernisation Risks

Potential upgrade risks include:

- Breaking changes in PHP 8+
- Differences in database behaviour
- Existing database schema incompatibility
- Dependency version conflicts
- Changes in function parameters or return values
- Backward compatibility issues
- Unexpected application behaviour after refactoring

Risk assessment and mitigation steps are documented in `docs/modernisation_risks.md`.

## ↩️ Rollback Strategy

The original legacy implementation is preserved separately and is not overwritten during modernisation.

If the modernised implementation causes unexpected problems:

1. Stop using the modernised version.
2. Restore the previous working application version.
3. Restore database backups if schema changes occurred.
4. Verify the original functionality.
5. Investigate and correct the issue before retrying.

Refer to `docs/rollback_plan.md`.

## 🤖 AI Usage Disclosure

AI tools were used as development assistants for:

- Analysing legacy PHP code.
- Identifying security and maintainability issues.
- Suggesting refactoring improvements.
- Improving database handling with PDO.
- Recommending validation techniques.
- Suggesting PHPUnit test cases.
- Preparing technical documentation.

All AI-generated code changes must be reviewed and tested before acceptance.

The AI usage log documents:
- AI-generated files.
- Human-written modifications.
- Accepted suggestions.
- Rejected suggestions.
- Bugs discovered.
- Verification performed.

See `ai_usage.md` for more information.

## 📚 What I Learned

- Understanding legacy PHP applications.
- Identifying outdated coding patterns.
- Refactoring PHP applications.
- Using PDO for secure database operations.
- Writing reusable PHP functions.
- Implementing input validation.
- Using PHPUnit for automated testing.
- Performing regression testing.
- Understanding PHP 8+ compatibility.
- Documenting modernisation risks and rollback strategies.
- Using AI responsibly in software development.

## ✅ Project Completion Checklist

- [ ] Legacy code analysis completed.
- [ ] Baseline tests created.
- [ ] Original legacy implementation preserved.
- [ ] Modernised implementation completed.
- [ ] PDO prepared statements implemented.
- [ ] Input validation implemented.
- [ ] PHP 8+ compatibility checked.
- [ ] Regression tests executed.
- [ ] Behaviour comparison documented.
- [ ] Modernisation risks documented.
- [ ] Rollback plan prepared.
- [ ] AI usage documented.

## 👨‍💻 Project Information

**Project:** Task 24 – Legacy Code Modernisation  
**Application:** PHP Student Management System  
**Technology:** PHP 8+, MySQL, PDO, PHPUnit  
**Development Approach:** AI-Assisted Code Modernisation  
**Status:** Implementation and testing to be verified

---

*This project demonstrates how AI-assisted development can help modernise legacy applications while preserving existing functionality, improving security, and maintaining code quality.*
