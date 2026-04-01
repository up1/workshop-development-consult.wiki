# Workshop with Angular

## 1. Linting
* https://github.com/angular-eslint/angular-eslint
  * Early Bug Detection
  * Code Consistency
  * Improved Code Quality
  * Automation

```
$ng add angular-eslint
$ng lint
$ng lint --fix
```

## 2. Test and coverage
```
$ng test --watch=false
$ng test --watch=false --coverage
```

## 3. SonarQube

Install sonar-scanner
```
$npm install --save-dev sonar-scanner
```

Create file `sonar-project.properties` in root project
```
# Project identification
sonar.projectKey=my-angular-project
sonar.projectName=My Angular Project
sonar.projectVersion=1.0

# Source and test file configuration
sonar.sourceEncoding=UTF-8
sonar.sources=src
sonar.exclusions=**/*.spec.ts, **/node_modules/**, **/dist/**, **/e2e/**
sonar.tests=src
sonar.test.inclusions=**/*.spec.ts

# Path to coverage report  with clover format
sonar.javascript.coverage.reportPaths=coverage/demo01/clover.xml

```

package.json
```
"scripts": {
    "sonar": "sonar-scanner",
...
```

Run
```
$npm run sonar
```