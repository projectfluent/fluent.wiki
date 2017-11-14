  - Update the version number in `package.json`.
  - Update `spec/CHANGELOG.md`.
  - [Generate the Railroad Diagram](http://www.bottlecaps.de/rr/ui) and save it as `spec/diagram.xhtml`.
  - Commit:

        $ git commit -m "Fluent Syntax Spec X.Y.Z"

  - Test the generated documentation with `make build && make serve` and push it live with `make deploy`.

  - [Draft a new release](https://github.com/projectfluent/fluent/releases) and paste the relevant section from `spec/CHANGELOG.md`.