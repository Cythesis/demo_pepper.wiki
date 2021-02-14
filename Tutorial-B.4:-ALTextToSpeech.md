## Usage
The ALTextToSpeech module allows the robot to speak. It sends commands to a text-to-speech engine, and authorizes also voice customization. The result of the synthesis is sent to the robot’s loudspeakers.

## Customization
Using parameters
The output audio stream can be modified.

For example, these effects are available:

- pitch shifting effect modifies the initial pitch of the voice,
- double voice effect produces a “delay/echo” effect on the main voice.
Additional parameters are available for microAITalk engine.  
Further information can be found [here](http://doc.aldebaran.com/2-5/naoqi/audio/altexttospeech-api.html#ALTextToSpeechProxy::setParameter__ssCR.floatCR).

## Examples
First import qi. Then ALTextToSpeech
```
tts = session('ALTextToSpeech')
tts.say('Hello, World')
```

