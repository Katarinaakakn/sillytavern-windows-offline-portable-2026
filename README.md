# SillyTavern on Windows: Setup Notes and Troubleshooting

This repository is a practical, source-linked setup guide for running the open-source SillyTavern frontend on Windows. It is documentation only; it does not distribute an offline installer, bundled runtime, model weights, character cards, or third-party assets.

## Before you begin

- Use the official SillyTavern repository and its current installation instructions: https://github.com/SillyTavern/SillyTavern
- Review the project license and the license of every extension or asset you choose to install.
- Use an API provider and account that you are authorized to access. Keep API credentials out of screenshots, repository files, logs, and shared presets.
- Do not expose a local SillyTavern instance to the public internet without understanding authentication and network security.

## Basic setup checklist

1. Read the upstream Windows installation instructions and select the supported installation method for your system.
2. Install only the prerequisites requested by the current upstream release.
3. Start the local service and open the address printed by the launcher on your own machine.
4. Configure a provider endpoint and key in the application UI; do not paste secrets into a shared character card or preset.
5. Import only character cards, lorebooks, and extensions whose source and redistribution terms you have checked.

## Troubleshooting

| Symptom | First checks |
|---|---|
| Launcher exits immediately | Confirm the supported Node.js version and read the first terminal error. |
| UI does not open | Check the local port shown by the launcher and whether another process is using it. |
| Provider request fails | Verify the endpoint, model name, account status, and key without sharing the key. |
| Extension breaks after update | Disable the extension, compare its supported upstream version, then re-enable one at a time. |

## Scope and maintenance

This guide does not claim that a prebuilt package exists. Update notes should be added only after checking an upstream release or reproducing a change locally. Report the upstream version and evidence for any future revision.
