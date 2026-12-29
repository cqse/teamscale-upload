We use [semantic versioning](http://semver.org/):

- MAJOR version when you make incompatible API changes,
- MINOR version when you add functionality in a backwards-compatible manner, and
- PATCH version when you make backwards compatible bug fixes.

# Next Release
- [fix] a `404 Not Found` response with an unrecognized reason was always reported as a project that does not exist; the error message now refers to the response of the server instead

# 2.11.2
- [fix] when an upload attempt fails, its upload session is now deleted in Teamscale instead of being left open
- [fix] with `--debug`, the conversion of Xcode reports crashed with a `NullPointerException` if `xcodebuild` was not available
- [maintenance] update the bundled Java runtime to Java 25 (25.0.4.1). On Windows, Windows 10 / Windows Server 2016 or later is required
- [maintenance] the build runs on any Java 17 or newer and downloads the required JDK automatically
- [maintenance] the build verifies the SHA-256 checksums of all downloaded dependencies, plugins and of the bundled Java runtime
- [maintenance] upgrade dependencies with known vulnerabilities: Bouncy Castle 1.86, commons-compress 1.28.0, commons-io 2.22.0 and commons-lang3 3.21.0
- [maintenance] upgrade jvm-native-trusted-roots to 2.0.8, which reads the certificate store of the operating system without JNA
- [maintenance] remove the dependency on Google Guava

# 2.11.1
- [fix] the README of the Windows distribution referred to a non-existent `teamscale-upload.exe` instead of `teamscale-upload.bat`
- [fix] the help screen and error messages were partially translated to the language of the operating system; they are now always English

# 2.11.0
- [feature] added `vulnerability-report` command for uploading vulnerability reports, e.g. a Software Bill of Materials, to Teamscale. Requires Teamscale 2026.7.0 or later

# 2.10.2
- [fix] the Docker image now contains a `git` binary, so revision auto-detection works for a mounted repository
- [feature] the Docker image now uses `/workspace` as its working directory, so a repository can be mounted with `-v "$PWD:/workspace:ro"` without passing `-w`

# 2.10.1
- [feature] publish a Docker image `cqse/teamscale-upload` to Docker Hub on each release, tagged with the release version and `latest`. `teamscale-upload` is on the `PATH` inside the image, so it can also be called by name if you override the entrypoint

# 2.10.0
- [feature] added `--path-prefix` option: for coverage reports it restricts the project files that covered paths are matched against; for test execution reports it is prepended to the test execution names

# 2.9.19
- [fix] fix homebrew version for MacOS (Tahoe).

# 2.9.16
- [maintenance] update runtime JDK version to 17.0.19

# 2.9.15
- [maintenance] added homebrew tap

# 2.9.13
- [maintenance] removed `jlink` mentions from published artifacts
- [maintenance] dropped level of "Request successful" logging to `debug`

# 2.9.12
 - [feature] added `--max-attempts` option to retry uploads on transient errors
 - [deprecation] The graalVM distribution of teamscale-upload is discontinued. The previous release (2.9.11) is the last release with a graal-vm distribution. To migrate from the graal-vm distribution to the new gradle-based distribution, simply call `bin/teamscale-upload` instead of `teamscale-upload`.

# 2.9.11
- [feature] added `--proxy` option and ability to authenticate against a proxy via environment variables `TEAMSCALE_PROXY_USER` and `TEAMSCALE_PROXY_PASSWORD`
- [maintenance] removed deprecated `--move-to-last-commit` option

# 2.9.10
- [feature] added --version command-line option
- [maintenance] added link to teamscale docs in README.md

# 2.9.9
- [fix] added error message when user gives input file that does not exist
- [maintenance] updated gradle build to newer gradle version

# 2.9.8
- [fix] updated the okhttp library to fix broken pipe issues

# 2.9.7
- [feature] provide checksums for distributables.

# 2.9.6
- [fix] extended documentation on --format and --input options. Both are optional, but we need at least one of them to define the report format.


# 2.9.5
- [fix] Merged Xcode result bundles were not processed properly

# 2.9.4
- [fix] Uploading XCode coverage files was not possible when using Xcode version 16

# 2.9.3
- [fix] Using the `--insecure` flag now skips loading any custom certificates from OS trust stores

# 2.9.2
- [fix] more readable error message when connection to host is refused
- [fix] jlink-based executables now work correctly with XCResults

# 2.9.1
- [feature] added jlink-based executable distributions
- [fix] added support for more connection-security algorithms

# 2.8.2
- [fix] fixed potential vulnerability to a zipslip attack (by malicious tar files in xcode reports)

# 2.8.1
- [fix] Use TLSv1.2
- [fix] Use versioned API endpoints to be more robust in case of API changes

# 2.8.0

- [feature] add support for importing trusted certificates from the operating system

# 2.7.1
- [fix] restore compatibility with Ubuntu 20.04 LTS

# 2.7.0
- [fix] response message contained object identifier instead of meaningful information
- [fix] error message on file-access problems contained stack trace

# 2.6.0

- [feature] add `--debug` to enable more detailed logging in case of problems
- [fix] links in error messages were encoded incorrectly and thus not always clickable
- [fix] handle empty stdin gracefully when `--accesskey -` is given instead of crashing

# 2.5.0

- [feature] new `--timeout` command line argument for specifying request timeouts in seconds
- [feature] support for faster coverage extraction from XCResult bundles with [XCode 13.3 command line tools](https://developer.apple.com/documentation/xcode-release-notes/xcode-13_3-release-notes) (see 82004604)
- [feature] release for MacOS

# 2.4.0

- [feature] if a revision exists in multiple repositories the correct repository can be passed using `--repository`
- [feature] upload can be moved to the latest revision using `--move-to-last-commit`

# 2.3.0

- [feature] access keys can now also be passed via stdin or environment variable

# 2.2.0

- [feature] add automatic conversion of XCResult bundles when uploading XCode reports

# 2.1.1

- [fix] change confusing error message when incorrect --commit parameter is given

# 2.1.0

- [feature] suppress unnecessary stack traces in error messages

# 2.0.1

- reduce size of binaries by compressing them. No functional changes

# 2.0.0

- [breaking change] certificates are now validated by default. Use `--insecure` to disable validation
- [breaking change] remove `--detect-commit` option and make that the default behaviour
- [feature] allow users to provide self-signed certificates that should be trusted in a Java keystore
- [feature] allow users to append lines to the default message

# 1.0.0

Initial release

