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

- [64-bit Windows installer](./installers/RGM_h10n3_x64_setup.exe)
- [32-bit Windows installer](./installers/RGM_h10n3_x86_setup.exe)

Use the x64 installer for 64-bit Windows and the x86 installer for 32-bit Windows. The x86 build may also run on 64-bit Windows; the x64 build cannot run on 32-bit Windows.

If WebView2 Runtime is not already installed, the installer may need an internet connection to download it. Internet access is also required for online music providers.

## Using the application

1. **Choose a music source, or work offline.** Select **Choose Audio File** for a local track. To browse a folder, select **Choose Folder**, then choose a track from the dropdown; only the selected track is loaded. For online music, paste a supported YouTube, SoundCloud, Mixcloud, Vimeo, or direct audio link and select **Load Link**. To run without music, leave the audio source empty.
2. **Set the tempo.** Local audio BPM is analyzed automatically, but treat the result as an estimate and adjust it if needed. Enter a whole-number BPM from 30 to 350 and select **Set Tempo** to apply it. The 1/2x, 1x, and 2x presets apply a tempo multiplier. Online tracks require a manually selected tempo. Offline sessions also require an applied tempo.
3. **Choose a session level.** Select one of the predefined levels or choose **Custom**. In Custom, drag movements into the 4x4 grid; empty cells are rests. To run offline, select Custom, apply a tempo, and add at least one movement.
4. **Save or reuse a custom session.** Select **Save Level** and enter a level name and music title. The saved session includes its grid and BPM; selecting it later restores those settings. Its music title is also shown in the participant display.
5. **Open the participant display.** Select **Open Participant Window**. Move the window to a second monitor if desired.
6. **Start playback and the session.** For local audio, **Start Session** starts the track if it is not already playing; when the track has leading silence, the movement sequence waits for the first audible sound. For online music, **Start Session** starts playback and begins the sequence when the player starts. You can also start music separately with **Play**.
7. **Control or stop the session.** While the session is active, **− / +** moves the movement sequence one beat backward or forward without seeking the music or changing the tempo. This adjustment is retained when stopping and restarting the session; loading a different local audio file resets it. **Stop Session** stops the movement sequence but leaves music playing; **Stop** stops both.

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
