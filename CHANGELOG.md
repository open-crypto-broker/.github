# Changelog

The list of commits in this changelog is automatically generated in the release process.
The commits follow the Conventional Commit specification.

## [0.2.0] - 2026-12-16

### 🚀 Features

- Pin internal workflows (#116)

## [0.1.0] - 2026-12-11

### 🚀 Features

- Update macOS to version 26 (#111)
- Add PSF-2.0 identifier to allow list (#108)
- Add release workflows
- SLSA level 3 workflow adjustments (#92)
- Add dockerfile path and context option to workflow (#79)
- Add license check (#55)
- Add weekly CLI version check (#52)
- Add version sync check workflow (#53)
- Add workflow linter for .github repo (#54)
- Add dependabot config (#48)
- Change severity-cutoff to medium for security scan (#38)
- Use hash tagged actions, fix lint issues (#34)
- Add workflow lint (#35)
- Add security scan workflow (#30)
- Add new inline html tags (#29)
- Added composite npm version bump (#22)
- Add version tag for Helm deployment (#16)
- Add reusable workflow for binary generation (#14)
- Added action for publishing container images to GHCR (#3)
- Add git-cliff action (#2)
- Add Markdownlint action (#1)

### 🐛 Bug Fixes

- Correct markdownlint version (#112)
- Move repo checkout before checking input path (#104)
- Change the field from which the license information is taken (#86)
- Switch SBOM file format (#64)
- Adjust permissions for npm version bump action (#63)
- Move logic into shell script (#61)
- Add own grant action for better config file loading (#57)
- Adjust ordering of steps that config is not deleted (#56)
- Pass token as input for changelog generation (#50)
- Adjust docker release permission (#47)
- Adjust permissions for docker release (#46)
- Change package permission to write (#45)
- Set cutoff level to critial (#44)
- Add id-token permission for docker action (#42)
- Adjust fetch depth for workflow lint, refactor gh release commands (#41)
- Adjust release workflow permissions (#40)
- Adjust npm version bump action (#39)
- Refactor workflow lint action (#37)
- Adjust npm version (#31)
- Adjust build release workflow (#28)
- Remove helm version update (#27)
- Add submodule checkout (#25)
- Moved checkout to workflow (#26)
- Adjust workflows for release pipeline (#24)
- Added shell for commands (#23)
- Adjust go version file (#21)
- Reorder MDL stages and execute only if files are found (#13)
- Adjust FILES variable... (#12)
- Remove quotes from markdownlint argument (#11)
- Lint all changed files directly (#10)
- Remove newline from git diff operation (#9)
- Adjust markdownlint argument with quotes (#8)
- Adjust multiline output in Markdownlint pipeline (#7)
- Added dockerfile path, root context (#4)

### 🚜 Refactor

- Adjust license check output (#58)
- Adjust workflow files (#49)
- Download git-cliff instead of compiling it (#17)
- Use Go version from go mod file (#15)
- Adjust Markdownlint action (#5)

### ⚙️ Miscellaneous Tasks

- Uodate CLI tools to latest versions
- Update CLI tools (#95)
- Adjust severity cutoff value for Grype vulnerability scan (#89)
- Remove SBOM upload from sbom-action (#88)
- Update CLI tools (#80)
- Update grant (#76)
- Update markdownlint-cli2 (#73)
- Add Python-2.0 to allowed license list (#70)
- Update zizmor (#69)
- Update CLI tools (#65)
- Pin markdownlint to a specific version (#36)
- Update actions to latest versions for Node 24 support (#32)
- Update feature request template
- Added feature request template
- Update bug report template
- Added templates for issues (bug, feature) and PRs
- Added templates for issues (bug, feature) and PRs

### ◀️ Revert

- "refactor: Adjust Markdownlint action (#5)" (#6)
