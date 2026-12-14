# npm-api (team-npm)

Demo repository for the dependency scan: `.github/workflows/dependency-scan.yml` runs Trivy and Renovate,
`.github/scripts/flatten.mjs` merges them into one list (package names as Trivy writes them) for DefectDojo.

| File | Packages |
|---|---|
| `service/pom.xml` | commons-io:commons-io 2.13.0, org.postgresql:postgresql 42.5.0 |
| `tools/requirements.txt` | Markdown 3.5, idna 3.7, typing_extensions 4.7.0 |
