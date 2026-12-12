# Kholosy Car

Arabic driving-school management built with TanStack Start, React, Tailwind CSS and Lovable Cloud.

## Web development

```sh
bun install
bun run dev
```

## Windows desktop app

The Tauri 2 desktop target is a native Windows shell for the published app. It deliberately loads `https://kholosycar.auroragroup.online` so hosted authentication, server operations and private credentials stay on the server. The computer needs an internet connection; no business records are cached by the desktop shell.

The native layer provides Windows window controls, saved window size and position, native notifications for new account alerts, trusted external-link handling, branded icons, and WebView2 bootstrapper setup. Existing file inputs, downloads, printing and clipboard features continue through WebView2.

### Prerequisites on Windows 10 or 11

1. Install [Bun](https://bun.sh/) and [Rust](https://rustup.rs/) using the stable MSVC toolchain.
2. Install Microsoft Visual Studio Build Tools with **Desktop development with C++**.
3. Install WebView2 only if it is not already present; the configured installer can download its bootstrapper.
4. For MSI builds, keep the Windows **VBSCRIPT** optional feature enabled (enabled by default on most systems).

### Development

Publish the current web changes before testing them through the hosted desktop shell, then run:

```sh
bun install
bun run desktop:dev
```

Development uses the local web server at `http://localhost:8080`; release builds use the published app URL.

### Generate EXE and MSI installers

Run on a 64-bit Windows machine:

```sh
bun install
rustup target add x86_64-pc-windows-msvc
bun run desktop:build
```

The unsigned installers are generated at:

```text
src-tauri/target/x86_64-pc-windows-msvc/release/bundle/nsis/Kholosy Car_1.0.0_x64-setup.exe
src-tauri/target/x86_64-pc-windows-msvc/release/bundle/msi/Kholosy Car_1.0.0_x64_en-US.msi
```

Both installer types are configured with Desktop and Start Menu shortcuts and branded installer pages. Installation and uninstallation use Windows' standard application management. The current-user NSIS installer does not require administrator rights.

For public distribution, add a code-signing certificate to `bundle.windows` or sign the resulting binaries with Windows `signtool`; unsigned installers can show a Windows SmartScreen warning. Do not commit certificates or private keys.

### Automatic Windows builds (GitHub Actions)
`.github/workflows/build-windows.yml` builds the NSIS `.exe` and `.msi` installers on every push to `main` or manually (Actions → "Build Windows desktop app" → Run workflow). Download them from the run's **Artifacts** section (`kholosy-car-windows-installers`). No release is published.
