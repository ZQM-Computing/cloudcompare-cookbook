# Installation and runtime prerequisites

## Required software

The README identifies CloudCompare 2.13.2 as the reference runtime. Bash is required for the current CLI-inspection script; the target OS package may also include a GUI runtime and platform-specific libraries.

Install CloudCompare 2.13.2 from the official [CloudCompare download page](https://www.cloudcompare.org/release/). Select the correct OS/architecture build and verify its release. On Windows, confirm that the selected distribution supports command-line mode; some builds may launch the GUI rather than returning CLI help.

Verify the executable and inspect its CLI response:

```bash
CloudCompare -VERSION
```

If the platform uses a different executable name/path, set that explicitly in the script/environment after reviewing its source. The current pattern is:

```bash
bash examples/01-cli-basics/inspect-cli.sh build/cloudcompare-cli-help.txt
```

It only captures help and does not import, transform, or export a point cloud. Use a synthetic LAS/LAZ file for future processing patterns; the current repository does not implement them.

**Status: vendor install source and CLI inspection documented; runtime behavior remains pending on the target OS/build.**
