# Adding a new project to android-l10n

Follow the steps below to add new projects to [android-l10n](https://github.com/mozilla-l10n/android-l10n). You will have to coordinate with Android developers, release engineers, and a localization TPM throughout the process.

## Setting up the project

Before anything else, check that the new project is properly set up for localization by following [these directions](https://pontoon.mozilla.org/docs/admin/adding-new-project/). Once the new project exists in its corresponding source repository and follows the guidelines above, it can be added to the `android-l10n` repository.

The `mobile/android` directory in `mozilla-firefox` contains all [current Android projects](https://github.com/mozilla-firefox/firefox/tree/main/mobile/android). Android developers will need to create a TOML file, in that directory, under the corresponding folder for the new project (example for fenix [here](https://github.com/mozilla-firefox/firefox/blob/main/mobile/android/fenix/l10n.toml)). The project also needs a `res/values/strings.xml` file that will contain the project's source strings (example for fenix [here](https://github.com/mozilla-firefox/firefox/blob/main/mobile/android/fenix/app/src/main/res/values/strings.xml)).

The TOML file should be pre-populated with the list of target locales. When a new project is announced, TPMs typically reach out to localizers on existing communication channels, so they can opt in their locale. If the Android project shares strings with `android-components`, then you need to first make sure the new project's locales are listed in the `android-components` [TOML file](https://github.com/mozilla-firefox/firefox/blob/main/mobile/android/android-components/l10n.toml) (if missing, they will need to be added).

## Configuring downstream imports

Localized files will be stored in the [android-l10n GitHub repository](https://github.com/mozilla-l10n/android-l10n). You will need to set up a GitHub [workflow](https://github.com/mozilla-l10n/android-l10n/tree/main/.github/workflows) to automatically extract source strings and TOML files for your project from the [`mozilla-firefox` source repo](https://github.com/mozilla-firefox/firefox). This automation will be responsible for creating required files in the l10n repository. You may need to sync up with a [localization TPM](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/183861372/Localization+Intake+Process#Project-Ownership) to set this up.

Once the automation is in place, it will automatically import new English strings and configurations from the code repository. It should also be possible to trigger the import [manually](https://github.com/mozilla-l10n/android-l10n/actions).

## Configuring upstream imports

TaskCluster is used to import translations and the TOML files back to the [`autoland`](https://github.com/mozilla-firefox/firefox/tree/autoland) branch in `mozilla-firefox` (see the `android_l10n_import` task [here](https://searchfox.org/firefox-main/source/taskcluster/kinds/android-l10n/kind.yml)). Once imported, code sheriffs merge new translations to the `main` branch together with other code changes (this allows sheriffs to back out updates with errors that break Android builds). TaskCluster is also used to uplift strings from the `main` branch to `beta` and `release` (see the `android_l10n_sync` task [here](https://searchfox.org/firefox-main/source/taskcluster/kinds/android-l10n/kind.yml)). For new projects, sync with release engineers to make sure that the project is added to the `android-l10n` [TaskCluster kind](https://searchfox.org/firefox-main/source/taskcluster/kinds/android-l10n/kind.yml).

![Android automation](../../assets/images/android/android_automation.png)

## Adding the project to Pontoon

Once all of this is done and merged, you can now enable the new project in Pontoon, our translation management system (see [instructions for adding new projects](https://pontoon.mozilla.org/docs/admin/adding-new-project/)).

Going forward, you will need to update the localization deadline for the project under Pontoon resources. For existing Android projects, the deadline falls **two days** before the *Release Candidate* date of the current [Beta version](https://whattrainisitnow.com/release/?version=beta). They follow the same two-week release cycle as other Firefox browsers, so the deadline in Pontoon must be updated regularly. When setting up a new project, confirm what type of release cycle it will follow. To update the deadline for each release, navigate to the [Pontoon admin](https://pontoon.mozilla.org/admin/) page, select your project, and update the *Target date*.
