# hustle-mode-iOS: dependency and account inventory

**Classification:** Small iOS sound/playback app or prototype.  
**Application identifier:** `com.pa.hustle-mode`.  
**Audited source:** [`master` pinned snapshot](https://github.com/OurAngryBadger/hustle-mode-iOS/tree/e8341cf4c41f77d1f50cbb636ded6aff449dab11).

## Runtime services and SDKs

UIKit and AVFoundation with a bundled WAV. No Podfile/Swift package, remote API or account flow observed in the inspected Xcode project and source.

## Build, accounts and publication

Native Xcode target and team-based signing settings exist. No developer-team identity, signing access, TestFlight or App Store release was verified.

**Account ownership:** No actual provider login, secret, store-account owner, paid plan or billing identity was established by this read-only repository review. Do not assume code credentials or historical references are still valid.

## Source evidence

- [`hustle-mode.xcodeproj/project.pbxproj`](https://github.com/OurAngryBadger/hustle-mode-iOS/blob/e8341cf4c41f77d1f50cbb636ded6aff449dab11/hustle-mode.xcodeproj/project.pbxproj)
- [`hustle-mode/ViewController.swift`](https://github.com/OurAngryBadger/hustle-mode-iOS/blob/e8341cf4c41f77d1f50cbb636ded6aff449dab11/hustle-mode/ViewController.swift)
- [`hustle-mode/AppDelegate.swift`](https://github.com/OurAngryBadger/hustle-mode-iOS/blob/e8341cf4c41f77d1f50cbb636ded6aff449dab11/hustle-mode/AppDelegate.swift)
- [`hustle-mode/Info.plist`](https://github.com/OurAngryBadger/hustle-mode-iOS/blob/e8341cf4c41f77d1f50cbb636ded6aff449dab11/hustle-mode/Info.plist)

## Verification limits

Reviewed 4 nonempty targeted source/config files on the default commit. This is not an exhaustive transitive software bill of materials, current provider connectivity test, live store lookup, security assessment, or proof that an unobserved service is absent. No deployment, app build or account changes were made. Source links require existing GitHub access where applicable.
