# RGM Therapy

RGM Therapy is a prototype designed to help therapists visually present rhythm and movement sequences during Ronnie Gardiner Method (RGM) sessions. It provides a therapist control panel and a separate participant display.

> **Clinical note:** This is a research and demonstration prototype. It does not claim clinical efficacy or patient-safety validation, provide a diagnosis, or replace a therapist's clinical judgment. The responsible therapist should select the tempo, movements, and session level according to each participant's needs.

## Features

- Set the session tempo in the therapist control panel (30-350 BPM, with 0.5x, 1x, and 2x tempo options).
- Choose from 11 predefined RGM levels.
- Create, save, and reuse a custom session sequence in a 4x4 movement grid.
- Open a separate participant window that displays the active movement and session state in sync.
- Use the fine-tuning controls during an active session to move the RGM sequence one beat backward or forward. This does not change the tempo or seek the music.
- Select a local audio file or scan a folder for audio. Supported extensions: MP3, WAV, OGG, FLAC, M4A, and AAC.
- Read BPM metadata from local files when available; otherwise, estimate the BPM from the audio.
- Play supported links from YouTube, SoundCloud, Mixcloud, Vimeo, and HTTPS direct-audio URLs.

### Tempo and time signature

- For local audio files, the time signature is read from the file's metadata when available; otherwise, 4/4 is used by default.
- Online tracks start at **120 BPM**. Their tempo is not detected automatically, so the therapist must manually set the required BPM. Online time signatures are not analyzed and default to 4/4 in the current version.
- Automating online-track tempo detection is planned for a future version. Until then, verify and set the tempo manually.
- BPM estimates are provided as an aid; the therapist should confirm that the tempo is appropriate for the session.

## Installers

Windows installers are in the `installers/` folder:

- [64-bit Windows installer](./installers/RGM_Mesudi_x64_setup.exe)
- [32-bit Windows installer](./installers/RGM_Mesudi_x86_setup.exe)

Use the x64 installer for 64-bit Windows and the x86 installer for 32-bit Windows. The x86 build may also run on 64-bit Windows; the x64 build cannot run on 32-bit Windows.

If WebView2 Runtime is not already installed, the installer may need an internet connection to download it. Internet access is also required for online music providers.

## Using the application

1. In the therapist control panel, select a local audio file or load a supported online music link.
2. Check the detected BPM for a local file; enter the BPM manually for an online track.
3. Choose a predefined session level, or select **Custom** and drag movements into the 4x4 grid to create a sequence.
4. Save the custom sequence if needed.
5. Select **Open Participant Window** to open the participant display. If using a second monitor, move the window to that screen.
6. Start the music, then select **Start Session** to begin the movement sequence. While the session is active, use the **− / +** controls below the grid to move the sequence one beat backward or forward. This adjusts the RGM sequence position only; it does not change the tempo or music playback position. **Stop Session** stops the sequence; **Stop** stops both the music and session.

## Development and builds

### Requirements

- Node.js and npm
- Rust toolchain
- Visual Studio C++ Build Tools and Windows SDK for Windows builds
- WebView2 Runtime to run the Tauri desktop application

### Install dependencies and run in development mode

From the project root:

```powershell
npm.cmd ci
npm.cmd run tauri -- dev
```

### Build Windows installers

Install the required Rust targets:

```powershell
rustup target add x86_64-pc-windows-msvc i686-pc-windows-msvc
```

Build the 64-bit and 32-bit packages separately:

```powershell
npm.cmd run tauri -- build --target x86_64-pc-windows-msvc
npm.cmd run tauri -- build --target i686-pc-windows-msvc
```

Tauri creates MSI and NSIS packages in architecture-specific folders:

```text
src-tauri/target/x86_64-pc-windows-msvc/release/bundle/
src-tauri/target/i686-pc-windows-msvc/release/bundle/
```

After rebuilding, copy the installers to `installers/` and rename them as needed for distribution. A Windows code-signing certificate has not been configured; unsigned installers may show a Windows security warning.

## Data and online services

- Selected local audio files are opened and analyzed on the device.
- Custom sessions are stored in the application's local data directory. The participant view also stores session information in local browser storage.
- The application has no user accounts or cloud synchronization and does not provide patient-record or clinical-record management.
- Online tracks are played through the providers' embedded players. Their connectivity, terms of service, and privacy policies apply; users are responsible for ensuring they have the rights to use the selected content.

## Feedback

This prototype is being refined through practitioner testing and feedback. When reporting an issue, include the Windows architecture (x86/x64), audio source, steps taken, and the expected and actual results when possible.

## Technology

- UI: React, TypeScript, and Vite
- Desktop shell: Tauri 2 and Rust
- Audio playback and timing: Tone.js
- Therapist/participant window synchronization: BroadcastChannel
