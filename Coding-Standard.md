# Coding standard


## Java Coding Standards (Clean Code)
* Naming Conventions: 
  * Classes/Interfaces use PascalCase
  * Methods and variables use camelCase
  * Constants are UPPER_CASE_WITH_UNDERSCORES
* Structure: Use Javadoc for all public classes and methods
* Limit line length to 100 characters, and use 4 spaces for indentation.
* Best Practices: Follow SOLID design principles to ensure maintainability
* Exception Handling: Never catch Exception or Throwable. Use specific exception types and avoid throwing Exception
* Project structures
  * Layer-based
  * Clean architecture
  * Hexagonal architecture
* References
  * https://google.github.io/styleguide/javaguide.html
  * https://www.oracle.com/java/technologies/javase/codeconventions-programmingpractices.html

## C# Coding Standards (.NET)
* Naming Conventions: 
  * Use PascalCase for namespaces, classes, methods, and public properties
  * Use camelCase for local variables and method arguments
  * Private fields often start with a lowercase letter or an underscore (e.g., _myField)
* Formatting: Use C# editor config to enforce standards in Visual Studio/VS Code
* Best Practices: Prefer var for implicit types, use StringBuilder for heavy string manipulation, and use string.IsNullOrEmpty for string checks
* Asynchronous Code: Prefer async/await over synchronous calls, and avoid using .Result or .Wait() to prevent deadlocks
* Project structures
  * Layer-based
  * Clean architecture
  * Hexagonal architecture
* References
  * https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions
  * https://www.dofactory.com/csharp-coding-standards

## Angular Coding Standards (2025 Updates) 
* Modern Structure: Use Standalone Components instead of NgModules for better tree-shaking and less boilerplate
* Reactivity: Embrace Angular Signals for efficient, fine-grained change detection over Zone.js
* Naming: Use kebab-case for file names (e.g., user-profile.component.ts) and match them to the class name in PascalCase
* Structure: Feature-based modularity: group by features (/features/user/) rather than by file type (e.g., /components/, /services/)
* Typescript: Avoid using the any type to maintain type safety
* References
  * https://angular.dev/style-guide
  * https://angular.dev/ai/develop-with-ai

## List of tools
* Global: SonarQube, [snyk](https://docs.snyk.io/developer-tools/snyk-cli/getting-started-with-the-snyk-cli)
* Java: Checkstyle, PMD
* C#: StyleCop.Analyzers, Roslyn Analyzers
* Angular: ESLint, Prettier, and Angular CLI linting