# RoomSca — App Store privacy and support pages

## Included files
- `docs/privacy.html`: Privacy Policy in English, Vietnamese and French.
- `docs/support.html`: Support page and FAQ in English, Vietnamese and French.
- `RoomSca/AppLinks.swift`: app links and support email prefilled.
- `RoomSca/SettingsView.swift`: adds a link to the support webpage in app Settings.

## Before publishing
1. Create a public GitHub repository named `roomsca` (or choose another repository name).
2. Copy the contents of `docs/` into the repository root, or adjust the paths below.
3. In GitHub, open **Settings → Pages** and publish from the `main` branch and `/ (root)`.
4. Replace `YOUR-GITHUB-USERNAME` in `RoomSca/AppLinks.swift` with your actual GitHub username. If your repository name differs from `roomsca`, update the URLs too.
5. Confirm both pages open in a private/incognito browser:
   - `https://YOUR-GITHUB-USERNAME.github.io/roomsca/privacy.html`
   - `https://YOUR-GITHUB-USERNAME.github.io/roomsca/support.html`
6. Copy the final URLs into App Store Connect:
   - Privacy Policy URL → `privacy.html`
   - Support URL → `support.html`
7. Add the two Swift files to the Xcode project by replacing the existing files. Build and test the Settings screen.

## Important privacy declaration note
This draft is based on inspection of the supplied project source. It found ARKit/RealityKit camera use, Photos add-only saving, and local language storage through UserDefaults; no app account, analytics, advertising or developer-operated networking code was found in the inspected Swift project. This is not a guarantee about future builds or any code/dependencies not included in the ZIP. Re-check the complete final archive and any added SDKs before selecting App Privacy answers in App Store Connect. Do not claim "Data Not Collected" if you later add analytics, advertising, accounts, cloud sync, telemetry or other data transmission.

## Support contact
`nguyenaquanle03@gmail.com`

## Review before release
- Confirm the app name, developer identity and email are correct.
- Confirm the privacy statements match the exact build submitted to Apple.
- Test all links on a real phone and desktop browser.
- Keep the policy updated whenever the app's data practices change.
