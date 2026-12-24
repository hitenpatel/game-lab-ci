# game-lab-ci

Build workflows for a private project. The source is private and is not stored here: whoever starts a run hands it over encrypted, and it is removed when the run ends. Runs are started by hand.

- `ios.yml`: simulator builds, tests on an iPhone simulator, and an unsigned release build.
- `android.yml`: debug, profile and unsigned release builds, and tests on an emulator.

The results a run keeps are encrypted for the project's own key, so the `result` files cannot be read by anyone else.
