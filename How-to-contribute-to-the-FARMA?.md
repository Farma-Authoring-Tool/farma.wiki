# How to contribute to the FARMA?

**Note**: the standards defined for the project are based on good development practices

To contribute to the farm, it is necessary to comply with the standards used in the project, described below.

## Standard Branch
Nomenclature chosen based on good development practices

@github_user/issue_number/type/issue_description

Ex: fulano/1/feat/exemple_name_branch

## Branch Types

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
[roptional footer(s)]

Ex: feat(api): exemple de commit.

## PR Template

name issue

What is this Branch? (mandatory)

change the 'FEATURE' to the developed issue type: 

What FEATURE was made in this Branch? (mandatory)

Description:

Motivation and Context:

How has this been tested?

Screenshots (if appropriate):

Types of changes
 
- [ ]  Bug fix (non-breaking change which fixes an issue)

- [x]  New feature (non-breaking change which adds functionality)

- [ ]  Breaking change (fix or feature that would cause existing functionality to not work as expected)

Checklist:

- [x]  My code follows the code style of this project.

- [x]  My change requires a change to the documentation.

- [x]  I have updated the documentation accordingly.

- [x]  Did the tests run without errors?
- [x]  No console errors or warnings after my change;