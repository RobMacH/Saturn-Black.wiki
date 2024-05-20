# Acoustic Fingerprinting Localisation Using an Embedded Platform and Microphone

Welcome to the Saturn-Black wiki! This project revolves around developing an AI to determine the location of the user based on microphone readings from a thingy52, localized to UQ - GP South.

## System Overview

![](https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/System_Overview.jpg)

## DIKW Pyramid

### Data 
The audio signal from the Thingy:52 - Raw acoustic data of the T52's surroundings

### Information
The Fourier Transform of the audio signal - The components of the audio signal broken into an N-dimensional array (where N is the number of specific frequencies we're looking for.) Where the values in each element corresponds to the strength of each component frequency.

### Knowledge
The ML model's training data - Using the training data collected by the T52, the ML model gains an understanding of where each [location](https://github.com/RobMacH/Saturn-Black/wiki/GP-South-Localisation) within each room is placed within the N-dimensional FT vector space; what each room sounds like.

### Wisdom
The location of the Thingy:52 - The ML model will predict the T52's location based on the FT frequency values.


## System Integration

The system integration requires the functionality of the onboard microphone from the Thingy:52 to stream ambient audio data in ADPCM compressed 16-bit 16 kHz format. Placing the Thingy:52 unit strategically throughout level 1 and 2 of the building, the microphone will record the audio and through the MQTT protocol, the streamed audio data will be transmitted to the processing unit (PC) for analysis. AI or ML-based models are then developed to interpret the audio data from the Thingy:52's microphone to determine the user's location within the designated areas. A graphical user interface (GUI) and the M5 Core2 platform will then display the determined location and graphical representations of the audio data received.


## Network
Communication between the Thingy:52, PC, and M5 Core2 is handled with [MQTT](https://mqtt.org/). Each device transmits with their own topic, and subscribes to each other as necessary. Messages are sent in [JSON](https://en.wikipedia.org/wiki/JSON#Syntax) format and contain the following:

```
{
 "deviceID":0/1/2, //0 - Thingy:52, 1 - PC, 2 - M5
 "data":XXX
}
```

The PC subscribes to the Thingy:52 to receive audio data, then the M5 Core2 subscribes to the PC for the ML output for data display.

## KPI's

1. Thingy52 can record audio data for up to 30 seconds
2. 100% of the audio data can be broadcasted over Bluetooth from the Thingy to the PC (32KB per second)
3. AI model can classify audio data with at least 70% accuracy
4. M5 Core2 can visually represent 20/20 of the available rooms in GP South when indicated by MQTT
5. Room localisation can be performed as close as 2 metres and communicated to user visually 

# Team
## Team Roles
Robert MacHunter - AI Model\
Lucas Schuurmans-Stekhoven - GUI\
Hannah Khouri- Microphone

## Team Photo
<img src="https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/Team.JPG" alt="CM" width="400"/>\
Left to right - Lucas, Robert, Hannah

