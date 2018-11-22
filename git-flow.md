GridGo uses git as the main version control system. Thus we follow some generic rules which are recommended by git:

1. Branching everytime you can. 
2. Use pull request to ask owner to merge your changes to develop branch.

### branching structure

- `master` branch is used for RC/release builds
- `develop` branch is used for development, but you should create your own branch from `develop` before merging into it (after you have enough testing to make sure it won't break `develop`).
- After all features according to the roadmap have been completed, we will start release process.

### release process

1. After all features have been completed, a `code-freeze` process will begin, during this process testing will happen and no pushes except fixes will be allow.
2. When it is stable, corresponding RC tag version will be created and `develop` branch will be merged into `master` branch. 
3. Then some alpha testing will happen, during this process only critical and security fixes will be allowed. After that the final version will be released.

### maven builds

- Nightly builds (SNAPSHOT) will be taken from `dev` branch (when it passes all test cases)
- RC build will be taken from `master` and happen along with RC release
- Final build will be taken from `master` and happen with final release