# Acoustic Fingerprinting Localisation Using an Embedded Platform and Microphone

Welcome to the Saturn-Black wiki! This project revolves around developing an AI to determine the location of the user based on microphone readings from a thingy52, localized to UQ - GP South.


## KPI's

1. Room localisation is accurate to within 2 meters.
2. Can identify the activity being undertaken 70% of the time.
3. Room identification is accurate 80% of the time.
4. Application is responsive, can perform an accurate location/activity estimation within 5 seconds.
5. Application performs updates in realtime as user moves around.


## DIKW Pyramid


## System Integration

The system integration requires the functionality of the onboard microphone from the Thingy:52 to stream ambient audio data in ADPCM compressed 16-bit 16 kHz format. Placing the Thingy:52 unit strategically throughout level 1 and 2 of the building, the microphone will record the audio and through the MQTT protocol, the streamed audio data will be transmitted to the processing unit (PC) for analysis. AI or ML-based models are then developed to interpret the audio data from the Thingy:52's microphone to determine the user's location within the designated areas. A graphical user interface (GUI) and the M5 Core2 platform will then display the determined location and graphical representations of the audio data received.


## Network


## KPI's