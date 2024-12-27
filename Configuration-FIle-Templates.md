# project-ios-app.xcconfig

```
//
//  project-ios-app.xcconfig
//  WireDrop
//
//  Created by Anton Meier on 2024-12-25.
//

// Bundle identifier for iOS app.
PRODUCT_BUNDLE_IDENTIFIER = ...

// The team ID to use for signing certificates and provisioning profiles.
DEVELOPMENT_TEAM = ...
```

# project-ios-app.xcconfig

```
//
//  project-ios-extension.xcconfig
//  WireDrop
//
//  Created by Anton Meier on 2024-12-25.
//

// Bundle identifier for iOS extension. Needs to be different from main iOS app.
PRODUCT_BUNDLE_IDENTIFIER = ...

// The team ID to use for signing certificates and provisioning profiles.
DEVELOPMENT_TEAM = ...
```


# project-macos-app.xcconfig


```
//
//  project-macos-app.xcconfig
//  WireDrop
//
//  Created by Anton Meier on 2024-12-25.
//

// Bundle identifier for macOS app.
PRODUCT_BUNDLE_IDENTIFIER = ...

// The team ID to use for signing certificates and provisioning profiles.
DEVELOPMENT_TEAM = ...

// Human readable profile name, or UUID.
PROVISIONING_PROFILE_SPECIFIER = ...

// The name of a valid code-signing certificate in your keychain.
CODE_SIGN_IDENTITY = ...
```
