## RPi Requirements
* Rasa 1.x Server 
* Rasa 1.x trained model
* DeepSpeech Python library
* [DeepSpeech model](https://github.com/mozilla/DeepSpeech/releases/download/v0.8.1/deepspeech-0.8.1-models.tflite)
* [DeepSpeech scorer](https://github.com/mozilla/DeepSpeech/releases/download/v0.8.1/deepspeech-0.8.1-models.scorer)
* PyAudio
* Response data directory

## Run
With a Rasa server running with a trained Rasa model on the Swanton data set, simply run:  
```
$ python run_assistant.py
```
The script will run and once you see the ```Waiting``` prompt in standard out, hold the button to input a question.