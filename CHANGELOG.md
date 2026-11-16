# Changelog

All notable changes to DoctorClaw will be documented in this file.

This project follows [Semantic Versioning](https://semver.org/).

## [1.0.2] - 2026-11-16

### Fixed
- Windows installer: `install.bat` now uses CRLF line endings and ASCII only, so cmd parses it correctly (dependencies install out of the box).
- `install.sh` under Git Bash/MSYS/Cygwin now hands off to `install.bat` instead of failing.

## [1.0.1] - 2026-11-16

### Fixed
- Slowdown in long sessions: chat history is trimmed before sending to Ollama, and thinking is disabled by default (`max_history_messages`, `think` config options).

## [1.0.0] - 2026-02-06

### Added
- Initial release of DoctorClaw system diagnostics agent
- Express server with Ollama integration for AI-powered troubleshooting
- Interactive setup wizard with `-i` flag and auto-setup with `-y` flag
- Action execution engine with READ_FILE, RUN_CMD, RUN_SCRIPT, and WRITE_FILE support
- Safety controls: blocked commands list, path-based read/write restrictions, automatic file backups
- Multi-tab chat interface with session persistence
- Settings panel for configuring Ollama, paths, and OpenClaw integration
- Dark/light theme toggle
- OpenClaw auto-detection and directory validation
- Ollama version checking and update recommendations
- ElevenLabs TTS/STT integration (experimental audio conversing)
- WebSocket-based realtime speech-to-text proxy
- macOS/Linux/Windows installer scripts
- Versioning system with `npm run version:patch/minor/major` scripts
