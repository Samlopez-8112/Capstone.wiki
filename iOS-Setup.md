1. Info.plist Configuration
- Cleaned up invalid entries.
- Added proper location permission keys

2. Podfile Adjustments
- Set the minimum iOS platform to iOS 14.0
- Enabled use_frameworks! and use_modular_headers!
- Patched the post_install hook to strip out invalid compiler flags

3. Pod Installation
- Removed legacy Pods, lockfiles, and workspace
- Updated the CocoaPods repo and reinstalled dependencies
- Regenerated a clean Runner.xcworkspace

4. Xcode Project Configuration
- Opened the project via Runner.xcworkspace
- Assigned the correct Bundle Identifier and set Base Configurations

5. Outcome
- After these changes all build errors were resolved and the application successfully deployed to a physical iPhone device