# Changelog

## 0.2.0

### Highlights
- **Requires Spotube with plugin API 0.1.0.** Spotube now only lets plugins read WebView cookies, or run scripts on websites, for domains they declare. This plugin declares none: its login runs on its own built-in page and sends your credentials straight to the Last.fm API, so it can't read any website's cookies.
- **Update checks.** The plugin now checks GitHub releases for new versions.

### Features
- Target plugin API 0.1.0 with an empty `cookieDomains`, and update `spotube-gradle` to 0.2.0 (`53e8293`).
- Implement the plugin update check with the GitHub API (`30885d6`).

### Chore
- Bump plugin version to 0.2.0 (`6c6535a`).

## 0.1.0

### Highlights
- **First release** of the Last.fm scrobbling plugin for Spotube, with sign-in through a generated login page (`351e576`).

### Features
- Add a GitHub Actions workflow for publishing the plugin (`b0ae409`).

### Chore
- Move the package namespace from `cc.spotube` to `org.spotube` (`dd3651e`).
- Set the plugin author to Team Spotube (`55ae66f`).
- Update `spotube-gradle` to 0.1.2 (`aacc25f`).
- Remove unnecessary Gradle plugin fetch steps from CI (`d8586a3`).
