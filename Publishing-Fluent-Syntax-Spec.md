  - Update the version number in `package.json`.
  - Update `spec/CHANGELOG.md`.
  - Commit:

        $ git commit -m "Fluent Syntax Spec X.Y.Z"

  - Test and deploy the generated documentation:
 
        $ npm run build:guide
        $ npm run deploy

  - [Draft a new release](https://github.com/projectfluent/fluent/releases) and paste the relevant section from `spec/CHANGELOG.md`.