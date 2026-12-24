# game-lab-ci

Build workflows for a private project. The source is on a private host and is cloned when a run starts; nothing from it is stored here. Runs are started by hand for a given commit.

- `ios.yml`: simulator builds, tests on an iPhone simulator, and an unsigned release build.
- `android.yml`: debug, profile and unsigned release builds, and tests on an emulator.

The results a run keeps are encrypted for the project's own key, so the `result` files cannot be read by anyone else.
