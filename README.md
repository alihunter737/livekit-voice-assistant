# LiveKit Voice Assistant

A voice AI agent built with the LiveKit Agents framework. It uses Deepgram for
speech-to-text, Groq (llama-3.3-70b) for the LLM, and Cartesia for text-to-speech,
with Silero VAD.

## Requirements
- Python 3.10+
- A .env file with LiveKit and provider API credentials
- pip install livekit-agents livekit-plugins-deepgram livekit-plugins-groq livekit-plugins-cartesia livekit-plugins-silero python-dotenv

Run with: python livekit-voice-assistant.py
"@
System.Collections.Hashtable["sfml-banking-system"] = @"
# SFML Banking System

A C++ GUI banking application built with SFML. Supports account creation, sign-in
(CNIC + PIN), and an account menu with deposit, withdrawal, and transfer between
accounts. Account data is persisted to data.txt.

## Build
- Requires the SFML library.
- Compile with your C++ toolchain linking SFML (graphics, window, system).
