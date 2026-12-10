# Firefox Mobile L10N FAQs

This document includes a series of frequently asked questions about Firefox mobile localization across platforms. While it is primarily intended for developers, it also provides valuable context for product managers and technical program managers.

If you don't see your question addressed here, check also the main [Firefox L10n FAQ](../firefox_desktop/firefox_l10n_faqs.md) or browser our Developer best practices [documentation](../../localization/dev_best_practices.md). You’re also welcome to file an [issue](https://github.com/mozilla-l10n/documentation/issues) so we can add your question to this FAQ.

<!-- toc -->

## General

### Who can I contact if I have more questions?

A Program Manager (Localization TPM) is assigned to every Mozilla project that is localized through community. You can find this information in [Pontoon](https://pontoon.mozilla.org/projects/), under any project in the header section. More information about the localization team is available in the Confluence page dedicated to [Localization](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/11045331/Localization+l10n+and+Translation) (available to Mozilla staff only).

### Should I enable my feature only for English, or ship it in English for everyone?

More information about this can be found [here](../firefox_desktop/firefox_l10n_faqs.md#should-i-enable-my-feature-only-for-english-or-ship-it-in-english-for-everyone).

## Builds and distribution

### How can users get localized builds?

Unlike [Firefox desktop](../firefox_desktop/firefox_l10n_faqs.md#how-can-users-get-localized-builds), we ship multilingual builds by default and users can simply switch language from within the app for Android or through the device settings for iOS.

## Schedule and release cycle

### I landed strings in my mobile source repository, when are they going to be localized?

A lot of steps happen between a dev landing the strings and the translations being available. Here is a happy-path breakdown of the phases and time required depending on the project:

#### Android

There is an [automation](https://github.com/mozilla-l10n/android-l10n/blob/main/.github/workflows/update_fenix.yaml) running every Monday, Wednesday and Friday to import strings from the source repository into the l10n repository (although it can also be triggered manually). That means it usually takes around 48 business hours for your strings to appear in the l10n repo, and the longest it will take is 72h.

Ideally, you honored the [Herald rule](https://phabricator.services.mozilla.com/H478), and the strings you landed were reviewed and approved by a member of the [android-l10n-reviewers](https://phabricator.services.mozilla.com/tag/android-l10n-reviewers/) group before you landed your Phabricator patch. This usually makes the rest of the process straightforward and avoids delays due to back-and-forth.

Once the strings have landed in the localization repository, the localization TPM for mobile reviews the strings one more time. If no issues are detected, the TPM merges the pull request so strings are exposed in Pontoon. This review process usually adds an extra 24h.

Once the strings are exposed in [Pontoon](https://pontoon.mozilla.org/), localizers can technically begin working on them right away. It will take at least 24h for translations to be imported back into the source repository and included in the next build. However, since our contributors are volunteers spread across the globe, it's important to keep in mind that their rhythyms and timelines vary widely. While many locales are active and responsive, we can’t always expect full localization coverage for every release, and we aim to give localizers at least **two weeks** to translate strings for an upcoming release.

So, in total, the shortest amount of time required for a round trip is 96 business hours, but the normal amount of time that we expect and bake into every release is around 17 days.

#### iOS

There is an [automation](https://github.com/mozilla-l10n/firefoxios-l10n/blob/main/.github/workflows/import_strings.yml) running every Monday and Thursday to import strings from the source repository into the l10n repository (although it can also be triggered manually). That means that it usually takes around 48 business hours for your strings to appear in the l10n repo and the longest it will take is 96h.

Ideally, you honored the [CODEOWNERS flag](https://github.com/mozilla-mobile/firefox-ios/blob/main/.github/CODEOWNERS), and the strings you landed where reviewed and approved by a member of the [@mozilla-mobile/firefox-ios-l10n](https://github.com/orgs/mozilla-l10n/teams/l10n-mobile) team before you merged your PR. This usually makes the rest of the process straightforward and avoids delays due to back-and-forth.

Once the strings have landed in the localization repository, the localization TPM for mobile reviews the strings one more time. If no issues are detected, the TPM merges the pull request so strings are exposed in Pontoon. This review process usually adds an extra 24h.

Once the strings are exposed in [Pontoon](https://pontoon.mozilla.org/), localizers can technically begin working on them right away. It will take at least 24h for translations to be imported back into the l10n repo and the source repository. The import back to source usually happens on the day [version branches are created](https://whattrainisitnow.com/release/?version=nightly#ios-target). However, since our contributors are volunteers spread across the globe, it's important to keep in mind that their rhythyms and timelines vary widely. While many locales are active and responsive, we can’t always expect full localization coverage for every release, and we aim to give localizers at least two weeks to translate strings for an upcoming release.

The upstream automation will import localizations back to the source repository every Thursday for ([Firefox for iOS](https://github.com/mozilla-mobile/firefox-ios/blob/main/.github/workflows/firefox-ios-import-strings.yml) and every Monday for [Focus for iOS](https://github.com/mozilla-mobile/firefox-ios/blob/main/.github/workflows/focus-ios-import-strings.yml) for Focus for iOS). The upstream import can also be triggered manually, and is usually done right before a new [version branch is created](https://whattrainisitnow.com/release/?version=nightly#ios-target).

So, in total, the shortest amount of time required for a round trip is 96 business hours, but the normal amount of time that we expect and bake into every release is around 17 days.

### Can I uplift a patch to Beta or Release?

While Nightly is always open for new strings, Beta and Release are string frozen, meaning that patches with new strings are normally not allowed to land.

Uplifts need to be evaluated case by case, but in general they should be avoided in the context of a [2-week release cycle](../firefox_desktop/build_system.md). Possible alternatives are uplifting ad-hoc patches without string changes, or exposing the feature/change only to English users.

One more thing to consider is the timing of the uplift. The last week of the Beta cycle is frozen (after Release Candidate [is built](https://whattrainisitnow.com/release/?version=beta)), meaning that we can’t take any updates to localization and ship it in that version. Anything uplifted close to the deadline, or after, will ship untranslated. Always flag the [localization TPM for mobile](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/183861372/Localization+Intake+Process#Project-Ownership) for feedback in the case the patch introduces strings. In the case the uplift is accepted, you can follow the steps below and depending on the product.

#### Firefox for iOS / Focus for iOS

1. The iOS developer creates a backport of the pull request adding that string into the release branch.
2. Once that's merged, they run a GitHub action ([Firefox](https://github.com/mozilla-mobile/firefox-ios/actions/workflows/firefox-ios-import-strings.yml), [Focus](https://github.com/mozilla-mobile/focus-ios/actions/workflows/firefox-ios-import-strings.yml)) to import strings toward that specific release branch (see screenshot).
3. Then once merged, the translations for that string should be part of that beta/release.

![iOS uplifting](../../assets/images/mobile/uplifting_strings.png)

#### Firefox for Android / Android-Components / Focus for Android

[Automation](https://github.com/mozilla-firefox/firefox/blob/34ac48a163f4a44757d91e99f608d890120956be/.cron.yml#L456-L463) runs every day and copies translations from [`android-l10n`](https://github.com/mozilla-l10n/android-l10n/) to [autoland](https://github.com/mozilla-firefox/firefox/tree/autoland). There are two other tasks: [one](https://github.com/mozilla-firefox/firefox/blob/34ac48a163f4a44757d91e99f608d890120956be/.cron.yml#L465-L472) copies translations every day from main to beta, while [another](https://github.com/mozilla-firefox/firefox/blob/34ac48a163f4a44757d91e99f608d890120956be/.cron.yml#L474-L481) copies translations from beta to release every Sunday.

### I need to add new strings for version X: when is the deadline?

For both Firefox for Android and Firefox for iOS, there is time from the beginning of Nightly to String Freeze date to land strings in the mobile source repositories. The sooner you land content, the higher will be the chances that the content will be localized in several languages before reaching release.

Make sure to check the [release schedule](https://whattrainisitnow.com/) to see the relevant dates and additional details.

## Development

### Where can I find guidelines for developers?

This information can be found [here](../../localization/dev_best_practices.md).

### Where can I find the localized strings?

Note that while Firefox for Android and Focus for Android both live under the same `android-l10n` repository, Firefox for iOS and Focus for iOS live under two separate repositories (see below for more details).

We also have locales that have different codes between Pontoon and the repository for Android.

#### Firefox for Android (comprised of Fenix and Android-Components) and Focus for Android

All localized files for Fenix, Android-Components and Focus live in the `mozilla-l10n/android-l10n` repository, under [this folder](https://github.com/mozilla-l10n/android-l10n/tree/main/mozilla-mobile). As an example, the French `strings.xml` translations for Focus would be found under [values-fr](https://github.com/mozilla-l10n/android-l10n/tree/main/mozilla-mobile/focus-android/app/src/main/res/values-fr).

The locale folder will be displayed as `values-{locale code}`, and you will have an extra "r" for locales with hyphens (for example `es-AR` in [values-es-rAR](https://github.com/mozilla-l10n/android-l10n/tree/main/mozilla-mobile/fenix/app/src/main/res/values-es-rAR)).

We also have some locale codes different for some folders: Hebrew is found under [values-iw](https://github.com/mozilla-l10n/android-l10n/tree/main/mozilla-mobile/fenix/app/src/main/res/values-iw) and Indonesian falls under [values-in](https://github.com/mozilla-l10n/android-l10n/tree/main/mozilla-mobile/fenix/app/src/main/res/values-in).

#### Firefox for iOS

Localized files are available [here](https://github.com/mozilla-l10n/firefoxios-l10n). Each locale will have its own folder with one XLIFF file for the entire app.

#### Focus for iOS

Localized files are available [here](https://github.com/mozilla-l10n/focusios-l10n). Each locale will have its own folder with one XLIFF file for the entire app.

### Should I remove obsolete or unused strings?

Yes. Removing obsolete or unused strings keeps source code clean and easier to maintain, while also improving the localization process. When deprecated strings remain in the project, localizers may spend valuable time translating or reviewing content that’s no longer in use — leading to wasted effort. By cleaning up unused strings, you ensure translators can focus on what truly matters: relevant, user-facing content. The links below will explain how to ensure you are correctly removing strings:

* For Android, the string should be removed from the source XML file, leaving localized files unchanged (they will be updated by Pontoon).
* [Documentation](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings#how-to-remove-a-string) for iOS.

### When should “Mozilla” or “Firefox” brand be hardcoded?

We don’t usually hardcode brand names, but this can happen in some edge cases. If in doubt, reach out to the current [localization TPM for mobile](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/183861372/Localization+Intake+Process#Project-Ownership) or on the Slack #l10n channel.

Hardcoding brand names in strings can cause problems in case the brand name changes. Instead, developers should use placeholders and replace them at run-time with the expected brand name. This makes it easier to update them in one place and keeps string files cleaner and more flexible for translation workflows. Among other things, it allows forks and repackaged versions of Firefox to use their own branding without editing hundreds of strings, and losing existing translations.

One reason to use hardcoded brand names is when you always want the text to mention that specific brand name, e.g. Mozilla or Firefox. One example is telemetry, as shown in this [issue](https://github.com/mozilla-l10n/focusios-l10n/pull/119#discussion_r1919628152): if telemetry is enabled, the data is always sent to Mozilla, not to a fork’s third-part vendor.

### When do I have to use a different ID when updating existing strings?

[This document](../../localization/making_string_changes.md#general-guidelines) explains in details why and when it is necessary to use new string IDs when updating existing strings. As a general guideline:

* If you are changing a string such that its **meaning has changed**, you must update the string ID. That will force retranslation in Pontoon across all locales.
* If your changes are relevant only for English — for example, to correct a typographical error or to make capitalization consistent — then there is generally no need to update the string ID.

### Plural support

On Android, we support [quantity strings](https://developer.android.com/guide/topics/resources/string-resource#Plurals), i.e. `<plurals>`.

On iOS, we do not handle [proper plural support](../../localization/dev_best_practices.md#use-proper-plural-forms) yet.
For this reason, you should try to use plural neuter expressions, where there isn’t a noun associated to the number:
for example, instead of `%S files were copied`, use `Copied files: %S`.

If in doubt reach out to the current [localization TPM for mobile](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/183861372/Localization+Intake+Process#Project-Ownership) or on the Slack #l10n channel.

### Use localization notes and avoid using comments as development notes

Localizers typically see one string at a time, without access to the full source code or interface. As a result, they may struggle to understand the meaning or context of a string.

Notes targeting developers can be unclear or overly technical — rather than giving context which would be most helpful for translation. To support accurate and meaningful translations, it’s essential to include clear, concise, and context-rich comments specifically written for localizers.

These comments are generally referred to as *localization notes*. Please read more about this in our [best practices guide](../../localization/dev_best_practices.md#add-localization-notes).

## Translation completion and community

### Is my feature going to be localized in language X before launch?

More information [here](../firefox_desktop/firefox_l10n_faqs.md#is-my-feature-going-to-be-localized-in-language-x-before-launch).

### I see pending suggestions in Pontoon, how can I get them approved?

Please read here for [more information](../firefox_desktop/firefox_l10n_faqs.md). You may also reach out to the current [localization TPM for mobile](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/183861372/Localization+Intake+Process#Project-Ownership) or on the Slack #l10n channel.
