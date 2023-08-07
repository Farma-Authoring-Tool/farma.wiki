# How to contribute to the FARMA?

**Note**: the standards defined for the project are based on good development practices

To contribute to the farm, it is necessary to comply with the standards used in the project, described below.

## Standard Branch
Nomenclature chosen based on good development practices

@github_user/issue_number/type/issue_description

Ex: @fulano/1/feat/exemple_name_branch

### Types for branch name

Type     | MUST be used when a commit 
-------- | ------------------------------------------------------------------------
fix      | A bug fix
feat     | A new feature
refactor | A code change that neither fixes a bug nor adds a feature
test     | Adding missing tests or correcting existing tests
perf     | A code change that improves performance
docs     | Documentation only changes
style    | Changes that do not affect the meaning of the code (e.g. prettier format)
ci       | Changes to our CI configuration files and scripts
chore    | Changes to the build process or auxiliary tools and libraries

## Standard Commit
According to https://www.conventionalcommits.org/pt-br/v1.0.0/ the committees will follow this convention 

type(project): description
[optional body]
[optional footer(s)]

Ex: feat(api): exemple de commit.

## PR Template

<!--- Provide a general summary of your changes in the Title above -->

### Title
<!--- The title should contain the issue number and can have the same title -->
....

### Description
<!--- Describe your changes in detail -->
....

### Motivation and Context
<!--- Why is this change required? What problem does it solve? -->
<!--- If it fixes an open issue, please link to the issue here. -->
....

### How has this been tested?
<!--- Please describe in detail how you tested your changes. -->
<!--- Include details of your testing environment, tests ran to see how -->
<!--- your change affects other areas of the code, etc. -->
....

### Screenshots (if appropriate):
....

### Types of changes
<!--- What types of changes does your code introduce? Put an `x` in all the boxes that apply: -->
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)

### Checklist:
<!--- Go over all the following points, and put an `x` in all the boxes that apply. -->
<!--- If you're unsure about any of these, don't hesitate to ask. We're here to help! -->
- [ ] My code follows the code style of this project.
- [ ] My change requires a change to the documentation.
- [ ] I have updated the documentation accordingly.