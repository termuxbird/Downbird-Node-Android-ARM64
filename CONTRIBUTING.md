# Contributing

Thanks for your interest in contributing to Node.js for Android ARM64.

## Before opening a change

1. Check existing issues and pull requests to avoid duplicate work.
2. For substantial changes, open an issue first to discuss the proposed approach.
3. Keep changes focused and explain why they are needed.

## Pull requests

Please include:

- A clear description of the change.
- The Android architecture and API level affected, where relevant.
- The Node.js version and NDK version used for testing.
- Build logs or reproducible test steps for build-related changes.
- Any changes to third-party components or their license notices.

## Testing

- Run the GitHub Actions workflow where possible.
- Confirm that the produced binary targets Android ARM64 (AArch64).
- Do not claim device compatibility unless it has been tested on a real device.
- Report failures with the relevant workflow run and error output.

## Licensing

By submitting a contribution, you confirm that you have the right to submit it
under the repository's applicable license. Third-party code and binaries must
retain their original license terms and notices.
