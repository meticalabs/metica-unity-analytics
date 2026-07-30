# Metica Analytics Abstractions

Interface definitions for Metica analytics event tracking in Unity. Interfaces only, no implementation.

## Purpose

- Declares the analytics contract consumed by the Metica Unity SDK.
- Acts as an opt-in switch. When this package is installed, the Metica SDK compiles its analytics surface behind `METICA_ANALYTICS`.
- Ships no native code and adds nothing to the build when the SDK is not present.

## Download
Download the most recent version [here](https://github.com/meticalabs/metica-unity-analytics/releases)
