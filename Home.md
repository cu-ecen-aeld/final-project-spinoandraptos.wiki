# Overview
For the final project, I will be creating an English pronunciation grader powered by a Automatic Speech Recognition (ASR) model on the Raspberry Pi 3B. The setup will consist of a microphone and a LCD display connected to the Raspberry Pi 3B. The microphone will be used for user input audio recording and the LCD for displaying the user's pronunciation score. In addition, a push button will be used for triggering and stopping recording of user audio.

# Target Build System
I will use Buildroot to deploy to Raspberry Pi 3B.

# Hardware Platform
My project will use the Raspberry Pi 3B platform using a custom image built using builtroot. The Raspberry Pi 3B will be borrowed from the E-store. The microphone, LCD display, and pushbutton will be self-sourced.

# Hardware Architecture
![System Architecture](https://github.com/cu-ecen-aeld/final-project-spinoandraptos/blob/main/Sys%20Arch.png)

# Open Source Projects Used:
Python packages
1. pyaudio: https://pypi.org/project/PyAudio/
2. wave: https://pypi.org/project/Wave/
3. os: Part of python3 package
4. numpy: Part of buildroot target packages
5. sys: Part of python3 package
6. types: Part of python3 package
7. re: Part of python3 package
9. transformers: https://pypi.org/project/transformers/
10. RPLCD: https://pypi.org/project/RPLCD/
11. RPI.GPIO: https://pypi.org/project/RPi.GPIO/
13. pip: Part of buildroot target packages
14. librosa: https://pypi.org/project/librosa/
15. pyyaml: Part of buildroot target packages
16. openai-whisper: https://pypi.org/project/openai-whisper/

# Previously Discussed Content
The Buildroot content created for the assignments will be modified for this purpose. No other previously discussed content will be used.

# New Content
The new content to be implemented will be a Python-based application that provides automatic pronunciation grading for specified English words. GPIO, I2C and USB interfacing will also be implemented.

# Shared Material
There will be no shared materials, the Buildroot respository created for the assignments will be used as a reference for image building.

# Source Code Organization
Buildroot repository will be hosted at https://github.com/spinoandraptos/final-project-assignment-spinoandraptos

Application code will be hosted at https://github.com/cu-ecen-aeld/final-project-spinoandraptos

# Team project members:
Juncheng Man - Responsible for both hardware design and firmware design

# Schedule Page
[Schedule Page](https://github.com/users/spinoandraptos/projects/1/views/1)