# Reviewing strings for iOS products

A new version of Firefox for iOS is [released every week](https://whattrainisitnow.com/release/?version=nightly#ios-target). A new release of Mozilla’s iOS products often means an update to strings. iOS developers land strings in the [mozilla-mobile/firefox-ios](https://github.com/mozilla-mobile/firefox-ios) repository throughout the release cycle, as part of Pull Requests that often include additional code changes to other files. Members of the Localization team are automatically requested for review on PRs that include string changes, using the [Firefox iOS l10n GitHub team](https://github.com/orgs/mozilla-mobile/teams/firefox-ios-l10n). While the [localization TPM for mobile]([url](https://mozilla-hub.atlassian.net/wiki/spaces/FDPDT/pages/183861372/Localization+Intake+Process#Project-Ownership)) is primarily responsible for reviewing, the group setup allows other members to step in and assist as needed.

L10N Review is enforced through the `CODEOWNERS` file on the `Strings.swift` file in the [iOS repo](https://github.com/mozilla-mobile/firefox-ios/blob/main/.github/CODEOWNERS):

* GitHub assigns the `@mozilla-mobile/firefox-ios-l10n` team for review.
* The reviewer team is assigned on all PRs touching `/firefox-ios/Shared/Strings.swift`
* The team can be removed from review, and is not blocking (i.e. a PR with string changes can be merged without l10n approval).
* Members of the team are automatically notified when the team is tagged.

## Reviewing strings in the source repository

### Github

[] TODO: Find example PR and walk reader through it

#### Acceptable changes

[] TODO: Mimic style and examples for Android


## Downstream import workflow

Once a PR is merged, L10n **automations** import new or changed strings from the source repo into the localization repositories for [Firefox for iOS](https://github.com/mozilla-l10n/firefoxios-l10n) and [Focus for iOS](https://github.com/mozilla-l10n/focusios-l10n). These downstream imports are scheduled twice a week for Firefox (Monday and Thursday) and once a week for Focus (Tuesday), and are run using the `standard` update type. The import lands as a PR in the corresponding l10n repo, automatically flagging the [l10n-mobile team](https://github.com/orgs/mozilla-l10n/teams/l10n-mobile) for review. The PR must be **reviewed and merged** by a localization TPM to expose the strings to localizers in Pontoon (see [Adding projects](adding_projects.md) for more details on the automation used).

It’s also possible to **manually** trigger a string import (`import_strings.yml`) from the GitHub `Actions` section of either of the repositories. Manual string imports are useful when developers land time-sensitive strings (like for an upcoming release), when updates or fixes in the code need to be pulled in before the next scheduled import, or in cases where a different import type could be useful (see [other types below](#alternative-import-types)). Manual imports create a PR as normal, and need TPM review as well.

Using [Firefox for iOS](https://github.com/mozilla-l10n/firefoxios-l10n/tree/main/en-US) as an example, and assuming the default `standard` type is used, the workflow follows 4 main steps:

1. Strings are checked by the linter for errors.
2. If no errors are detected, strings are extracted and saved to the `en-US` XLIFF file (this is the source file Pontoon uses as a template for all target locales).
3. If the automation detects an existing source string has *changed*, the translations for that string are considered stale, and the automation removes them from all target locale files ([see details below](#string-changes)).
4. A PR is opened with the changes for TPM review.

### Linter checks

The l10n repo has a linter in place that checks reference strings for common errors. It runs whenever a PR touches the `en-US` folder, and identifies errors such as misused quote or ellipsis characters, or hard-coded brand names. It’s possible to add exceptions in the corresponding [JSON file](https://github.com/mozilla-l10n/firefoxios-l10n/blob/main/.github/scripts/linter_config.json). The linter also runs on the [product repository side](https://github.com/mozilla-mobile/firefox-ios/blob/main/.github/workflows/firefox-ios-l10n-linter.yml), for both Firefox and Focus, and it allows [exceptions](https://github.com/mozilla-mobile/firefox-ios/tree/main/.github/l10n) there too.

### String changes

An existing string is considered to have changed if any of these elements changes:
* `id` attribute of `trans-unit`.
* `original` attribute of `file`.
* `source` text.

As a consequence, the `standard` import removes target translations if:
* The source text is modified even slightly, or
* The source string is moved from one file to another in the product repository.

Translations for that string will therefore also disappear from Pontoon, to avoid divergence between the source and target languages.

Any **new** or **removed** strings in the `en-US` file are handled by Pontoon, which will add them to or remove them from the target files accordingly.

### Alternative import types

When changes to a source text are trivial, or the string move is caused by code refactoring, translations shouldn’t be considered stale. To avoid them getting deleted by the automation, the import can be [triggered manually](https://github.com/mozilla-l10n/firefoxios-l10n/actions/workflows/import_strings.yml) using a different import type: either `nofile` or `matchid`.

Both of these types rebuild the locale target files from the updated `en-US` structure, and move the existing translations into them.

* `nofile` will copy translations **if the `ID` and `source` text match**. It ignores any changes to `file`. This is useful to minimize the impact of code refactoring, when strings are moved around for taxonomy purposes only.
* `matchid` will copy translations **if the `ID` alone matches**. It ignores changes to both `file` and `source` text. This is useful for source changes that don’t require invalidating existing translations (minor capitalization changes, typo fixes, etc.).

## Reviewing the import PR

Since the l10n team is `CODEOWNER` on the `Strings.swift` file in the [iOS repo](https://github.com/mozilla-mobile/firefox-ios/blob/main/.github/CODEOWNERS), the localization TPM for mobile has usually been pinged for review before strings are merged in the product repository, and therefore has evaluated the localizability of strings early in the process.

During that first review, the TPM usually analyzes:
* How they would translate the strings, and whether they anticipate any issues when translating into other languages.
* Whether the context comments are clear and thorough enough so translators can easily understand location, meaning and intent of the string.
* Whether there are any issues for localization in the way the string is being implemented in the code (lack of pluralization, etc.).

This means that, when the automation PR lands, the TPM is tasked with performing one final check before exposing the strings, to ensure everything looks as expected and there are no surprises. Any strings that appear in the PR that the TPM has not previously approved should be reviewed thoroughly.

### Acceptable changes

Changes to attributes like `tool-version` and `build-num` are expected, and happen every time the version of Xcode changes. Seeing `datatype="plaintext"` move to the end of `file original` is also acceptable, such as [here](https://github.com/mozilla-l10n/firefoxios-l10n/pull/195/files#diff-6f29eb799be1b575316c0187d69a38fce3c63e27e5a22eb180b338ee177e9caeL3529).

Note that these types of changes have no impact on the string or its translations, and they will not appear as new strings for localizers in Pontoon.

Changes to comments (`<note>`) are also not considered a string change. They are also normally OK, and should only lead to the string being updated if the change in the note implies a significant change in the meaning of the string.

### Potentially problematic changes

* String changes without a new `ID`. IDs in XLIFF files are stored in the `trans-unit` attribute; for example, the ID of [this string](https://github.com/mozilla-l10n/firefoxios-l10n/pull/192/files#diff-6f29eb799be1b575316c0187d69a38fce3c63e27e5a22eb180b338ee177e9caeR3201) is `CreditCard.DisplayCard.ExpiresLabel.v115`.
* Other general [localization issues](https://mozilla-l10n.github.io/documentation/localization/dev_best_practices.html).

### Changes to target locales

Although most PRs only make changes to the source `en-US` locale, changes to source strings, and running the import in `nofile` or `matchid` mode can mean changes to target locale files will appear in the PR ([example](https://github.com/mozilla-l10n/firefoxios-l10n/pull/192/files#diff-220a1dc4ddc01bbae6a176ba4122aa644042181c78a638b052f45462b758ca6f)).

Whenever changes appear in locale files, it is important to spot check them to ensure there are no surprises or unexpected modifications.

Any time you are unsure about deletions, pinging the iOS developer who authored the change is recommended.

### Issues? Find the commit and author

Whenever you have doubts about a string or spot issues, you will need to identify the commit that introduced a string in order to contact the developer who added it, so they can make the necessary fix. The following section explains how to find that commit.

Let’s consider an example of new strings for Firefox for iOS, with [this past PR](https://github.com/mozilla-l10n/firefoxios-l10n/pull/192).

The ID is `CreditCard.DisplayCard.ExpiresLabel.v115`, the label `Expires`. Imagine there is no localization comment there, you will want to know which GitHub PR introduced this string, and who was the author.

Currently, the only strings with no localization comments are strings located in `InfoPlist.strings` and `Info.plist` — see [bug 1277515](https://bugzilla.mozilla.org/show_bug.cgi?id=1277515) for more details. Otherwise, strings should always have localization comments.

First open the [code repository page](https://github.com/mozilla-mobile/firefox-ios). Then use the search box at the top, searching for the [string ID (or the string)](https://github.com/search?q=repo%3Amozilla-mobile%2Ffirefox-ios%20CreditCard.DisplayCard.ExpiresLabel.v115&type=code). To the left, filter by `Pull Requests`. This should bring you to the Pull Request where the string was introduced, as well as the author of the string.

If there are no PRs associated with the string, instead click on the search results appearing to the right of the "Filter by" selector. Choose the file ending with `/Strings.swift`, to open up (in this case) [this file](https://github.com/mozilla-mobile/firefox-ios/blob/4bba2a088f0e5795dca89c10b3194dd97f3c2621/Client/Frontend/Strings.swift#L250). Then use the `Blame` [link](https://github.com/mozilla-mobile/firefox-ios/blame/4bba2a088f0e5795dca89c10b3194dd97f3c2621/Client/Frontend/Strings.swift#L250) on the top left. Then on the left, you will see the GitHub PR that introduced the string and its author.

If the search doesn’t return the expected string (which is common), you can manually locate it in the `/Strings.swift` file ([example](https://github.com/mozilla-mobile/firefox-ios/blob/main/firefox-ios/Shared/Strings.swift) with Firefox for iOS), and click `Blame` on the top left.

You can then contact the author or tag them in either the original source PR, or the new strings PR, to explain the issue and request a fix.

## Wrapping up the review

If the import PR look clean and strings look ready for exposure to localizers, you can approve the PR and then merge it.

New strings should automatically appear in their respective Pontoon projects ([Firefox for iOS](https://pontoon.mozilla.org/projects/firefox-for-ios/) and [Focus for iOS](https://pontoon.mozilla.org/projects/focus-for-ios/)) but it’s always a good idea to double-check all strings land and they look as expected. You can also manually run a [sync](https://pontoon.mozilla.org/sync/) for the project.
