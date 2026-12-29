# imghunt Android preview

Base branch: `feature/native-web-search`.

## Next milestone and acceptance test

Test provider timeouts and stale search responses. Cancel superseded requests and preserve attribution when saving.

## Build verification

Use the Verify Android preview run for the exact commit under test. Extract android-preview, run `sha256sum -c SHA256SUMS` inside it and confirm the application ID and version in the badging report. Install on a clean test device. Preview keys may differ between builds. Preserve existing user data and use the original signing identity for an upgrade test before release.
