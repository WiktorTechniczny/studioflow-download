# StudioFlow

StudioFlow is a Windows desktop application for managing professional voice
production workflows with the ElevenLabs API. It brings voice generation,
projects, batch processing and exported audio files into one focused workspace.

**Current version: 0.3.3**

## What's new in 0.3.3

- Automatic update checks when StudioFlow starts and every 15 minutes.
- An immediate in-app notification when a new version is available.
- Newly generated audio starts playing automatically.
- Audio filenames stay synchronized before and after saving.
- Generation settings and the last recording name persist across restarts and updates.
- STS uses its selected final format even when TTS input is MP3, and converts WAV output to the requested sample rate when needed.

[Download StudioFlow 0.3.3](https://github.com/WiktorTechniczny/studioflow-download/releases/tag/v0.3.3)

## Download

Download the newest Windows installer from the
[Releases page](https://github.com/WiktorTechniczny/studioflow-download/releases/latest).

## Key features

- Generate individual voice recordings from text.
- Process larger scripts and datasets in CSV batch workflows.
- Create and organize projects for different clients, markets or campaigns.
- Configure voice, model, language, output format and destination folder.
- Track generation history and quickly locate exported recordings.
- Work with multilingual content and international voice-production projects.
- Keep project files and generated audio in a user-selected local directory.

## Bring your own API key

StudioFlow uses a BYOK model. Each user connects their own ElevenLabs API key,
so generations use that user's ElevenLabs account, available models and usage
limits. No shared private API key is bundled with the application.

## Privacy

The application runs locally on Windows. Project information, generation
history and exported files can be stored locally in folders selected by the
user. API credentials should be treated as confidential and must never be
shared or committed to a repository.

## Responsible use

Use StudioFlow only with content and voices that you are authorized to use.
Do not use it for unauthorized voice cloning, impersonation, deceptive content,
spam calls or automated communications without a valid legal basis. Users are
responsible for complying with applicable laws and the ElevenLabs terms of
service.

## Project links

- [Fullstack Studio](https://fullstack-studio.dev/)
- [Latest StudioFlow release](https://github.com/WiktorTechniczny/studioflow-download/releases/latest)

This repository distributes the public Windows installer and release notes.
The production source code is not published here.







