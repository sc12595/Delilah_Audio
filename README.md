
# Don't Lie to Delilah — Audio Module

## Project Overview

Delilah is an interactive robotic system developed for the
Foundation of Robotics course at NYU Tandon School of Engineering.

The audio module enables users to interact with the robot through
voice commands, communicate their emotions, and request
corresponding physical objects.

## Features

- Offline speech recognition using Vosk
- Wake-word detection
- Female text-to-speech voice
- Continuous conversation mode
- Keyword-based emotion classification
- Expanded emotion vocabulary
- Emotion-to-object mapping
- Conversational and empathetic responses
- Finite state machine for conversation management
- Microphone input disabled during robot speech

## System Architecture

User Speech
    ↓
Microphone (SoundDevice)
    ↓
Speech Recognition (Vosk)
    ↓
Wake-Word Detection
    ↓
Conversation State Machine
    ↓
Emotion Classification
    ↓
Emotion-to-Object Mapping
    ↓
Spoken Response (pyttsx3)
    ↓
ROS 2 Communication (Planned)

## Recognized Emotion Keywords

| Emotion | Keywords | Target Object |
|---|---|---|
| Happy | happy, joyful, delighted, excited, cheerful, glad, happiness, joy | flower |
| Sad | sad, depressed, unhappy, lonely, miserable, upset, sadness | tissue |
| Angry | angry, mad, furious, frustrated, annoyed, irritated, anger | candy |
| Bored | bored, boredom, uninterested, restless | toy |

## Conversation Commands

- "Hey Delilah" or "Delilah": Activate conversation mode.
- "Goodbye" or "Bye": Return to idle mode.
- Emotion keywords: Select the corresponding target object.

Once activated, Delilah remains in conversation mode until
the user ends the conversation.

## Software Requirements

- Python
- Vosk
- SoundDevice
- NumPy
- pyttsx3

## Installation

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Activate the environment on Linux:

```bash
source .venv/bin/activate
```

Install the required Python libraries:

```bash
python -m pip install -r requirements.txt
```

## Pretrained Speech Recognition Model

Download the following Vosk model:

vosk-model-small-en-us-0.15

https://alphacephei.com/vosk/models

Extract the model into the Delilah_Audio project folder.

The pretrained model and virtual environment are excluded
from the GitHub repository.

## Usage

Run the current audio module:

```bash
python delilah_v2.py
```

Say "Hey Delilah" to activate the robot.

Example conversation:

User: Hey Delilah!

Delilah: Hey there! How are you feeling today?

User: I am feeling joyful.

Delilah: That's wonderful! I'm glad you're having a good day.
Let me get you a flower.

User: I changed my mind. I'm feeling sad.

Delilah: I'm sorry you're feeling this way. I'm here for you.
Let me get you a tissue.

User: Goodbye.

Delilah: Talk to you later!

## Development Files

| File | Description |
|---|---|
| mic_test.py | Microphone recording and playback |
| speech_test.py | Continuous speech-to-text recognition |
| wake_word.py | Wake-word detection |
| tts_test.py | Text-to-speech testing |
| voice_test.py | Voice selection and testing |
| delilah_interactive.py | Integrated wake-word and speech response |
| delilah_emotion.py | Emotion classification and state management |
| delilah_mapping.py | Emotion-to-object mapping |
| delilah_v2.py | Enhanced continuous conversation module |
| requirements.txt | Python dependencies |

## Current Development Status

- [x] Microphone and speaker testing
- [x] Live speech recognition
- [x] Wake-word detection
- [x] Text-to-speech integration
- [x] Emotion classification
- [x] Emotion-to-object mapping
- [x] Female voice integration
- [x] Expanded emotion vocabulary
- [x] Continuous conversation
- [ ] Linux deployment
- [ ] External audio hardware testing
- [ ] ROS 2 integration
- [ ] Computer vision integration
- [ ] Motion planning integration

## Current Limitations

- Emotion classification is based on predefined keywords.
- Negation and complex sentence context are not yet handled.
- Conversation mode does not currently have an inactivity timeout.
- Microsoft Zira is a Windows-specific voice.
- Audio device indices may differ between computers.
- Linux compatibility has not yet been tested.
- Physical object retrieval is not yet integrated.

## Future Improvements

- Randomized conversational responses
- Negation and context handling
- Conversation timeout and cancellation
- Linux-compatible female voice
- ROS 2 target-object publisher
- Integration with the physical LeKiwi robot

## Development Environment

Initial development and testing:

- Windows
- Visual Studio Code
- Python 3.14.7
- Vosk pretrained English model
- Internal laptop microphone and speakers

Target deployment:

- Beelink MINI S
- Linux
- External microphone and speaker
- ROS 2
- LeKiwi robotic platform

## Academic Project

Foundation of Robotics (ROB-GY 6003)

NYU Tandon School of Engineering

Fall 2026
