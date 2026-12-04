# Welcome to NativeWind Boilerplate

This is an Expo project template with a lot of batteries included to help you get started quickly.

## Get started

Use an LTS release of Node.js supported by Expo. The Linux build uses Node.js 26 and JDK 17. Install Corepack if your Node.js distribution does not include it, then install the pnpm version pinned in `package.json`.

```bash
corepack enable pnpm
corepack install
pnpm --version
```

1. Install the locked dependencies.

   ```bash
   pnpm install --frozen-lockfile
   ```

2. Create a development build on a connected device or emulator. Local iOS builds require macOS and Xcode.

   ```bash
   pnpm android
   # or
   pnpm ios
   ```

3. Start the development server.

   ```bash
   pnpm start
   ```

### Build an Android development APK without a device

Set `JAVA_HOME` to JDK 17 and `ANDROID_HOME` to your Android SDK. Add the JDK `bin`, Android SDK `platform-tools`, and `cmdline-tools/latest/bin` directories to `PATH`. For Expo SDK 58, install these SDK packages and accept their licenses.

```bash
sdkmanager --install 'platform-tools' 'platforms;android-37.0' 'build-tools;37.0.0' 'ndk;27.1.12297006' 'cmake;3.22.1'
pnpm expo prebuild --platform android --no-install
(cd android && ./gradlew :app:assembleDebug -PreactNativeArchitectures=arm64-v8a)
```

The ARM64 APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`. For an x86-64 Android emulator, build with `-PreactNativeArchitectures=x86_64`. The development app connects to Metro at launch.

## Important changes to make

1. Change the name in `app.json` and `package.json` (search for `changethisname`).

2. Create the images for the app icon and splash screen in the `assets/expo` folder. You can use [this tool](https://www.figma.com/community/file/1466490409418563617/expo-app-icon-splash-v2-community) to generate the icons.

## Useful commands

- `pnpm typecheck`: Run TypeScript type checking.
- `pnpm lint`: Run ESLint to check for code issues.
- `pnpm format`: Format the code using Prettier.
- `pnpm expo install <package>`: Install Expo libraries with versions compatible with this SDK.

## Updating dependencies

This template pins dependency versions exactly and uses a hardened `pnpm-workspace.yaml`. Updates should be intentional, lockfile-backed, and checked by Expo before they are merged.

### 1. Use the pinned pnpm version

`pnpm-workspace.yaml` has `pmOnFail: error`, so `pnpm` commands fail if your local pnpm version does not match `package.json`.

```bash
pnpm --version
```

If it differs from `packageManager`, use Corepack to install the pinned version.

```bash
corepack enable pnpm
corepack install
```

### 2. Update pnpm

Check the release tags and publication dates.

```bash
npm view pnpm dist-tags
npm view pnpm time --json
```

Select a stable version that has been published for at least seven days. Set the exact version in `packageManager` and verify the lockfile.

```bash
corepack install
pnpm --version
pnpm install --frozen-lockfile
```

### 3. Update Expo SDK packages

For patch updates within the current Expo SDK:

```bash
pnpm expo install --check
pnpm expo install --fix
pnpm dlx expo-doctor@1.21.9
```

For a full Expo SDK upgrade, upgrade one SDK at a time. Follow the [official Expo upgrade guide](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/) and release notes, then run:

```bash
pnpm add expo@^58.0.0
pnpm expo install --fix
pnpm dlx expo-doctor@1.21.9
```

Replace `58` with the next SDK version. If Expo writes ranges, pin the exact resolved versions and reinstall to refresh the lockfile before verifying it.

```bash
pnpm install --frozen-lockfile
```

If a patch fails the release age or trust check, select an eligible compatible patch and retain the workspace policy. Review any new dependency build script before approving its exact package version.

### 4. Update non-Expo packages

Check what is outdated:

```bash
pnpm outdated
```

Update ordinary JavaScript packages conservatively:

```bash
pnpm update --latest <package>
```

For React, React Native, Expo packages, Metro, NativeWind, Tailwind, Reanimated, Worklets, and Expo-managed native modules, prefer Expo's expected versions over npm's latest versions.

### 5. Verify the update

```bash
pnpm install --frozen-lockfile
pnpm expo install --check
pnpm dlx expo-doctor@1.21.9
pnpm typecheck
pnpm lint
pnpm audit
```

For native dependency changes, rebuild the development app:

```bash
pnpm android
# or
pnpm ios
```

## pnpm troubleshooting

If any React Native library has autolinking, Metro resolution, or native build issues with `pnpm` isolated mode, temporarily test this change in `pnpm-workspace.yaml`:

```yaml
nodeLinker: hoisted
```

## Building an APK

1. Login to your Expo account:

   ```bash
   pnpm dlx eas-cli@latest login
   ```

2. Configure your project for EAS Build:

   ```bash
   pnpm dlx eas-cli@latest build:configure
   ```

3. Configure your project for future updates:

   ```bash
   pnpm dlx eas-cli@latest update:configure
   ```

4. Build the APK:

   ```bash
   pnpm dlx eas-cli@latest build --platform android --profile preview
   ```
