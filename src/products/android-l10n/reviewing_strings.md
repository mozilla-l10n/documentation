# Reviewing strings for Android products

A new major version of Firefox for Android is [released every two weeks](https://whattrainisitnow.com/release/?version=nightly). A new release of Mozilla’s Android products often means an update to strings. Android developers land strings in the [`mobile/android`](https://github.com/mozilla-firefox/firefox/tree/main/mobile/android) directory in `mozilla-firefox` throughout the release cycle, as part of patches that often include additional code changes to other files. Members of the Localization team are designated as blocking reviewers in Phabricator for patches that include string changes, using a group called [android-l10n-reviewers](https://phabricator.services.mozilla.com/tag/android-l10n-reviewers/). While the [localization TPM for mobile]([url](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/183861372/Localization+Intake+Process#Project-Ownership)) is primarily responsible for reviewing, the group setup allows other members to step in and assist as needed.

L10N review is enforced through a [Herald rule](https://phabricator.services.mozilla.com/H478):

* The rule flags a reviewer group (`android-l10n-reviewers`).
* The group is added as a blocking reviewer to all patches touching `strings.xml` files for `mozilla-firefox`:
  * `android-components/components/**/values/strings.xml`
  * `fenix/**/values/strings.xml`
  * `focus-android/**/values/strings.xml`
* The group reviewer is removable (i.e. it won’t be added back automatically if removed).
* Members of the group are notified when the group reviewer is tagged.

Let’s go over some of the steps needed over time in order to review strings correctly.

## Reviewing strings in the source repository

### Phabricator

[] TODO: Find newer example diff and walk reader through it

[This Phabricator diff](https://phabricator.services.mozilla.com/D239505) is an example where the group reviewer was automatically flagged for review. Navigate to the `strings.xml` file found under the Table of Contents on the left, and click to jump to it. You then have the option to comment on the strings and leave a review. If the strings look good, you can navigate to the bottom of the page to *Add Action* and select *Accept Revision* from the dropdown. If changes are needed, select *Request Changes* instead.

Let’s use Firefox for Android (code name `fenix` in the [mobile/android](https://github.com/mozilla-firefox/firefox/tree/main/mobile/android) directory) as an example, and this [revision](https://phabricator.services.mozilla.com/D225047).

#### Acceptable changes

[] TODO: update to leave only moz:Removed in as a small note (devs still occasionally do this, so leaving a note is a good idea)

The first string change only adds attributes — `moz:RemovedIn="133" tools:ignore="UnusedResources"` — to an existing string, and these are not visible to localizers:
* `moz:RemovedIn` was used up to Firefox 150 (March 2026) to indicate which version of Firefox stopped using the string. This process has been superseded by the implementation of a cross-channel logic in the android-l10n repository, which automatically imports strings from all supported branches. When a code patch makes strings unused, they should be removed directly from the source files, leaving localized files unchanged (Pontoon will remove them).
* `tools:ignore` is used by automation to exclude the string from automated checks. More details are available in the [Android documentation](https://firefox-source-docs.mozilla.org/mobile/android/fenix/Working-with-Strings.html).

Changes to comments for existing strings are acceptable but should be reviewed for accuracy.

The review process for new strings, such as in [this patch](https://phabricator.services.mozilla.com/D240634), is similar to the review process used in other Mozilla products. Things to look out for:

* Unclear strings and missing localization comments: the best way to identify them is to translate the strings, only having the string and comment as context (not the entire file, or the associated bug). For example: is the word used both a noun and a verb in English? Is the ID clear enough to give context (e.g. `buttonLabel`)?
* Duplicated strings.
* Other general [localization issues](https://mozilla-l10n.github.io/documentation/localization/dev_best_practices.html).

A [linter](https://searchfox.org/mozilla-central/rev/b63f8c50a3398aff80d2a5f185a90dcdba47f419/mobile/android/android-components/components/tooling/lint/src/main/java/mozilla/components/tooling/lint/StringLintXmlDetector.kt) runs in `mozilla-firefox` and catches a specific set of issues:

* Typography errors:
  * Incorrect ellipsis (3 dots instead of a single Unicode character).
  * Incorrect straight quotes (`’` instead of typographic apostrophe `’`).
  * Incorrect double quotes (`""` instead of `“”`).
* Hardcoded brand names (as defined [here](https://searchfox.org/mozilla-central/rev/b63f8c50a3398aff80d2a5f185a90dcdba47f419/mobile/android/android-components/components/tooling/lint/src/main/java/mozilla/components/tooling/lint/StringLintXmlDetector.kt#173-178)).
* Comments lacking explicit references to placeables (also referred to as placeholders) like `%s` or `%1$s` when the string uses them. This is set up to enforce developers to explain what replaces these variables at run-time, providing additional context for localizers.

As mentioned before, you will notice `tools:ignore` attributes associated to some strings, e.g. `tools:ignore="UnusedResources"`. This attribute is used for strings that have been pre-landed in the codebase, but are not actually used in the code yet. Once a string is ready for use, developers will remove the `UnusedResources` value from the attribute, for example see line 1026 in the `strings.xml` file in [this Phabricator diff](https://phabricator.services.mozilla.com/D240991).

`tools:ignore="BrandUsage"` is required when a brand name needs to be hardcoded in a string, which is typically the case for surveys or experiments due to technical constraints. It’s worth noting that, in most cases, brand names should be replaced with a placeholder, and a localization comment should explicitly call out the placeholder and specify what it will be replaced with at runtime (for example: `%1$s is replaced by the brand name (e.g. Firefox)`).

Note that engineers can decide to temporarily hard-code strings in English, for example if the content is being finalized or if the feature is only available in English. Android products can load arbitrary XML files from the `values` folder, while the localization infrastructure is set up to only look at `values/strings.xml` (via `l10n.toml` configuration files). Typically, developers will use a file called `static_strings.xml` for this purpose.

## Downstream import workflow

[] TODO: Add more details on automation (schedule, manual triggers, overall flow, PR creation)

Once the patch lands in `mozilla-firefox`, a GitHub workflow is used to extract these source strings from [`mozilla-firefox`](https://github.com/mozilla-firefox/firefox), and open pull requests in the [android-l10n](https://github.com/mozilla-l10n/android-l10n) repository (a group reviewer, called `l10n-mobile`, is automatically flagged for review).

## Reviewing the import PR

[] TODO: Follow iOS structure (what looks good, what to look out for, how to identify issues, what to do if issues are found)

Note that, although you previously reviewed the strings in Phabricator, it’s still a good idea to take a final look at the content. A linter also runs via [GitHub workflow](https://github.com/mozilla-l10n/android-l10n/blob/main/.github/workflows/reference_linter.yaml) to flag common errors. If the new string contains exceptions like `tools:ignore="BrandUsage"`, automation will update the [linter configuration](https://github.com/mozilla-l10n/android-l10n/blob/main/.github/scripts/linter_config.json) accordingly. If automation fails to import exceptions from the XML files, you can manually add an exception to the linter configuration, including the string ID displayed in the error log.

In case of issues, you can comment in the `android-l10n` pull request and CC the developer who introduced the strings. These strings will be available for localizers in Pontoon only after the pull request is merged, so it’s important to communicate promptly with developers if any fixes are needed.

## Wrapping up the review

If the import PR look clean and strings look ready for exposure to localizers, you can approve the PR and then merge it.

New strings should automatically appear in their respective Pontoon projects ([Firefox for Android](https://pontoon.mozilla.org/projects/firefox-for-android/) and [Focus for Android](https://pontoon.mozilla.org/projects/focus-for-android/)), but it’s always a good idea to double-check that strings land and they look as expected. You can also manually run a [sync](https://pontoon.mozilla.org/sync/) for the project. Note that `android-components` files are included and localized within the [Firefox for Android](https://pontoon.mozilla.org/projects/firefox-for-android/) project.
