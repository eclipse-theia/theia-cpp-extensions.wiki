# Publishing

## Release Procedure

The release procedure of the repo is quite different from the [upstream](https://github.com/eclipse-theia/theia) one.\
The following lists the procedure in easy to follow steps:

- create a commit that bumps the version of `theia` required ([example](https://github.com/eclipse-theia/theia-cpp-extensions/commit/f080bed334ec51805300c3aa7618dbbbd6b4a534))
  - bump the `theia` dependencies normally, excluding `@theia/cpp-debug`
  - perform `yarn` and confirm the application successfully builds and starts - if the changes require additional fixes (to fix incompatibilities or breaking changes) perform them as well
  - merge the commit
- reset the repo to master
- perform the publishing `npx lerna publish --exact --ignore-scripts --yes --no-push ${version}`
  - ex: `npx lerna publish --exact --ignore-scripts --yes --no-push 1.19.0`
  - confirm the release was successful `npm info @theia/cpp-debug` should display the provided version as the `latest`
- prepare commit to master
  - lerna commit ([example](https://github.com/eclipse-theia/theia-cpp-extensions/commit/aa0942c033ea0f1ccb4f11329813aa2d0c601bac))
  - manual fixes to ensure build is successful ([example](https://github.com/eclipse-theia/theia-cpp-extensions/commit/50271003c86af3ae7bb3ed70896ecd8f7787a0ab))
