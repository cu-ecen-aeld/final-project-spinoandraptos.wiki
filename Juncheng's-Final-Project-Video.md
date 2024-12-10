# Overview

This page provides an overview of Juncheng Man's contribution to the AESD Final Project, as well notable lessons learnt and challenges overcome.

# Video Outline

See [video here](https://drive.google.com/file/d/1jXPRuq7WVi_9U-t7bwJqHB4QwtOeT2hx/view?usp=sharing)

The video demonstrates:

* Overview of the embedded system and the purpose it should accomplish.
* Walkthrough of code implementation and logic flow.
* Functional demonstration of the system.

## Challenges

My most difficult challenges when implementing this project were:

* Challenge 1: Running an automatic speech recognition (ASR) model on a RAM-constrained device like the Raspberry Pi 3B. The Raspberry Pi 3B has only 1GB RAM, making it challenging to run most forms of AI models which typically demand high RAM usage. This limited the choices of possible ASR models to a minimum. Models that required large dependencies like Torch were impractical to implement, and even miniature versions of ASR like the OpenAI Whisper Tiny required a minimum of 1-2GB RAM to run successfully. Only options like Vosk and PocketSphinx could run efficiently with minimal memory requirements, but this came at a tradeoff of performance and accuracy, resulting in many mis-transcribed words.

* Challenge 2: Managing pushbutton interrupts for the recording of user audio input. Each button interrupt generates a new thread for the handling of the interrupt, and access to the audio stream during recording across streams gets messy, easily leading to memory errors. After many rounds of logic refinement, I made the only variables modified by the button interrupts global variable flags while all the recording takes place in the main thread signaled by the flags in order to avoid memory errors.

* Challenge 3: Many python packages are not compatible with Buildroot setuptools/pep517 due to incorrect configurations and packages etc. I had to find replacement for some intended python packages to use or search for an earlier release that was compatible with Buildroot. 

## Lesson Learnt

The most important topics I learned from this project were:

* How to build a custom Linux image incorporating python packages for a hardware platform.
* How to interface external devices with a hardware platform using a Linux image.
* Algorithms for grading user pronunciation based on phoneme distance measurements.