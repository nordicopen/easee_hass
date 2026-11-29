# Contributing to Easee EV charger integration for Home Assistant

This integration project was started in 2020 and is still active and is maintained by a little group of volunteers without any affiliation with Easee.

Everybody is invited and welcome to contribute to Easee custom component for Home Assistant. There is a lot to do...if you are not a developer perhaps you would like to help with localization/translation. If you are a developer and have this device in your home and see room for improvement or bugfixes, why not spend a couple of hours and help to fix?

The structure of the code is far from perfect but we try to follow the principles in [Home Assistant contributor documentation](https://contributors.home-assistant.io/). That is especially valid for new features.

Keep your submissions small - split your PR in small pieces, and submit them one-by-one. It is easy to review a 5 line PR but very difficult and time consuming to review a complete feature of 500 rows.

Still interested?

The process is straight-forward.

 - Read [How to get faster PR reviews](https://github.com/kubernetes/community/blob/master/contributors/guide/pull-requests.md#best-practices-for-faster-reviews) by Kubernetes (but skip step 0 and 1)
 - Fork this [git repository](https://github.com/nordicopen/easee_hass).
 - We recommend the use of the supplied development container as it includes all necessary tools.
 - Write the code, fix bugs, etc.
 - Ensure that the changes work with latest release of Home Assistant.
 - Create a Pull Request against the [**master**](https://github.com/nordicopen/easee_hass/tree/master) branch of easee_hass.


## Feature suggestions

If you want to suggest or submit a new feature for the Easee integration, please [open a feature request](https://github.com/nordicopen/issues) on GitHub. Let the maintainers comment and verify the scope before you spend too much effort on preparing a PR.

## Issue Tracker

If you want to report an issue, please [create an issue](https://github.com/home-assistant/core/issues) on GitHub.

## AI policy

- AI tools are welcome as an aid, but you must fully understand and be able to explain every change you submit.
- State clearly if AI has been used in preparation of the PR.
- Contributions made by autonomous agents are not accepted.
- Don't use AI to answer questions from the reviewers or maintainers.

## Translation

We are using [Lokalise](https://lokalise.com/login/) to handle submission of translations. They provide us with an amazing platform that is easy to use and maintain.

To help out with the translation of the Easee integration [click here](https://app.lokalise.com/public/3637181265197452b3dc34.70096810/). If you are asked to login it is normally easiest to use "Log in with GitHub".

If you want to add a new language, please open an issue here in this repo.

The translations are pulled when a new release of the integration is prepared. So you must wait until there is a new release until your look for your updates.

If you want to add new elements that needs translation you should enter them in custom_components/easee_hass/strings.json and submit a PR. The new keys will appear in Lokalise when the PR is merged.
