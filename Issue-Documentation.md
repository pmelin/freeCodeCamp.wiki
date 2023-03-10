
## Description
Issue number 48753 (https://github.com/freeCodeCamp/freeCodeCamp/issues/48753) describes the need to migrate several end-to-end test from Node.js to TypeScript. This will require to change the source code of the tests to use types and also address any issues raised by the compiler and linter. It also makes necessary to change configuration files that expected those tests to be JavaScript files instead of TypeScript.

## Requirements
 The pull request must make clear what were the changes on the source code to make the tests work using TypeScript, so the solution will need to split into at least two commits: one which renames the file extensions from .js to .ts and another commit that will effectivelly refactor the files addressing the compiler and linter issues. This way by comparing the changes on each commit the changes become more clear. Errors and warnings raised by the TypeScript compiler or the linter cannot be ignored. 

## Source Code Files

    The migrated tests are:

    1. cypress/e2e/default/learn/challenges/projects.ts
    2. cypress/e2e/default/learn/responsive-web-design/show-cert-from-superblock.ts
    3. cypress/e2e/default/legacy/redirects/challenges.ts

    The modified configuration files are:

    1. .github/workflows/e2e-web.yml
    2. cypress/tsconfig.json 

## Source Code Fix

The file projects.ts required the creation of multiple TypeScript interfaces to allow the compiler to understand the Curriculum data structure.
The show-cert-from-superblock.ts required a simple cast of a variable of type unknown to String.
The challenges.ts required to fix a variable name that conflicted with a global variable with same name declared on an upper scope. 

The commits can be seen here: https://github.com/pmelin/freeCodeCamp/commits/chore/cypress_ts_migration

## submit the fix. 
Link to be pull request: https://github.com/freeCodeCamp/freeCodeCamp/pull/49635
