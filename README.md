# GitHub Followers

Search for a GitHub user, browse their followers and save your favorites. The UI is written entirely in code, with no third-party libraries.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![iOS](https://img.shields.io/badge/iOS-13.2%2B-000000) ![UI](https://img.shields.io/badge/UI-Programmatic%20UIKit-2396F3)

## Features

- Search by username
- Follower grid with paging and live filtering
- Profile sheet with repositories, gists, followers and following
- Favorites saved on the device
- English and Arabic
- Custom alerts, loading view and empty state

## How it is built

| Part | Approach |
| --- | --- |
| Networking | `URLSession` behind protocols, with typed endpoints |
| Data access | `UsersRepository` |
| Images | Downloaded once and kept in `NSCache` |
| Favorites | `Codable` values in `UserDefaults` |
| Layout | Auto Layout helpers in `Extensions/UIKit/UIView` |

## Getting started

```bash
git clone https://github.com/m7amdelbana/ios-githubfollowers.git
cd ios-githubfollowers
open "GitHubFollowers.xcodeproj"
```

Pick a simulator and press **⌘R**. To run on a device, choose your own team under **Signing & Capabilities**. The app uses the public [GitHub REST API](https://docs.github.com/rest) and needs no token. GitHub limits how many requests you can make per hour without signing in.

## Project structure

```text
GitHubFollowers/
  Modules/         One folder per screen
  Network/         API client, services and models
  Repository/      Data access used by the screens
  ReusableViews/   Buttons, labels, alerts and more
  Utils/           Storage, language and logging
  Extensions/      Swift and UIKit helpers
```

## See also

[ios-githubfollowers-storyboards](https://github.com/m7amdelbana/ios-githubfollowers-storyboards) builds the same idea with storyboards and VIPER.

> Written in 2020 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
