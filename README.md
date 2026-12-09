Node.js 22 for Android ARM64

A community-built Node.js 22 runtime for Android ARM64 (AArch64), compiled from the Node.js 22.x source branch with the Android NDK.

This is an independent community build. It is not an official Node.js Android distribution.

Features

- Node.js 22.x for Android ARM64 (AArch64).
- Built with Android NDK r29 (API level 29 target).
- Automated GitHub Actions build workflow.
- Release ZIP containing the Node.js executable and "libc++_shared.so".

Download

Download the ZIP from the "GitHub Releases page" (../../releases).

Latest published project release: "v22.0.0-android-arm64".

«Version note: The release tag is this repository's package version label, not a claim that the bundled runtime is Node.js 22.0.0. The workflow checks out the moving upstream "v22.x" branch. The exact Node.js patch version can change between builds. Run "./node.bin --version" after extraction to check the version in your package.»

Package contents

node-runtime/
└── node-runtime/
    ├── node.bin
    └── lib/
        └── libc++_shared.so

Run on Android

The binary targets Android ARM64. A compatible Android ARM64 shell environment, such as Termux, is required.

1. Download and extract "node-22-android-arm64.zip".
2. Open a terminal and enter the extracted inner runtime directory:

cd node-runtime/node-runtime

3. Confirm the device architecture:

uname -m

Expected result: "aarch64".

4. Set executable permission and library path:

chmod 755 node.bin
export LD_LIBRARY_PATH="$PWD/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"

5. Check Node.js:

./node.bin --version

If you get a missing shared library, permission, or exec-format error, include the exact error when reporting an issue.

Build from Source

1. Fork this repository.
2. Open the Actions tab.
3. Select Build Node.js 22 for Android ARM64.
4. Click Run workflow.
5. Wait for the build to complete.
6. Download the generated artifact.

The workflow currently checks out upstream Node.js from the "v22.x" branch. For reproducible builds, record the upstream commit used by each build or pin the workflow to a specific Node.js tag or commit before making a new release.

Build Information

Component| Configuration
Runtime series| Node.js 22.x
Target platform| Android
Architecture| ARM64 / AArch64
Android NDK| r29
Android API target| 29
Build automation| GitHub Actions
Release format| ZIP

Compatibility

This build targets Android ARM64 devices. Compatibility can depend on Android version, system libraries, permissions, and the shell/execution environment. It has not been verified on every Android device.

Disclaimer

This is an independent community build and is not an official Node.js release. Node.js is a trademark of the OpenJS Foundation. This project is not affiliated with, endorsed by, or sponsored by the OpenJS Foundation or the Node.js project.

Contributing

Contributions, bug reports, device testing, and suggestions are welcome. Please read "CONTRIBUTING.md" (CONTRIBUTING.md) before submitting a pull request. For security concerns, see "SECURITY.md" (SECURITY.md).

If this project is useful, consider giving the repository a star.

---

Built for the Android ARM64 community.
