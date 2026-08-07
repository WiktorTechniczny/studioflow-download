# StudioFlow

StudioFlow is a Windows desktop application for managing professional voice production workflows with the ElevenLabs API. It brings voice generation, projects, batch processing and exported audio files into one focused workspace.

**Current version: 0.3.8**

## What's new in 0.3.8

- Save is blocked when a file with the same name already exists; StudioFlow no longer creates `(1)` or `(2)` duplicates.
- Filename conflicts are shown in red next to the recording name.
- Renaming an already saved recording also stops on a collision.
- The Speed slider is now always sent to Eleven v3 for single generation, CSV batches and row regeneration.

[Download StudioFlow 0.3.8](https://github.com/WiktorTechniczny/studioflow-download/releases/tag/v0.3.8)

## Download

Download the newest Windows installer from the [Releases page](https://github.com/WiktorTechniczny/studioflow-download/releases/latest).

## Key features

- Generate individual voice recordings from text.
- Process larger scripts and datasets in CSV batch workflows.
- Create and organize projects for different clients, markets or campaigns.
- Configure voice, model, language, output format and destination folder.
- Track generation history and quickly locate exported recordings.
- Work with multilingual content and international voice-production projects.
- Keep project files and generated audio in a user-selected local directory.

## Bring your own API key

StudioFlow uses a BYOK model. Each user connects their own ElevenLabs API key, so generations use that user's ElevenLabs account, available models and usage limits. No shared private API key is bundled with the application.

## Privacy

The application runs locally on Windows. Project information, generation history and exported files can be stored locally in folders selected by the user. API credentials should be treated as confidential and must never be shared or committed to a repository.

## Responsible use

Use StudioFlow only with content and voices that you are authorized to use. Do not use it for unauthorized voice cloning, impersonation, deceptive content, spam calls or automated communications without a valid legal basis. Users are responsible for complying with applicable laws and the ElevenLabs terms of service.

## Project links

- [Fullstack Studio](https://fullstack-studio.dev/)
- [Latest StudioFlow release](https://github.com/WiktorTechniczny/studioflow-download/releases/latest)

This repository distributes the public Windows installer and release notes. The production source code is not published here.