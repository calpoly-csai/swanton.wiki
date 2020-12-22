# Rasa 1.X Training #
Training a Rasa Core model happens in a couple of steps:
1. Acquire CSVs of generic intent, generic utterance, and chatbot stories data in [this format](https://docs.google.com/document/d/15mf8J8yWmYiavQjA9hnmg3NC-pMxFgDMBFufT91g8GA/edit?usp=sharing).

2. Dataset CSVs converted to the following, properly-formatted Markdown and Yaml files.:
* domain.yml
* nlu.md
* stories.md
Please refer to the Generating Training Data section to obtain the datasets needed for Rasa.

3. The domain.yml file must be stored in the root directory of the Rasa project directory. The nlu.md and stories.md files must be stored in the data directory of the Rasa project directory. You can find an example of a Rasa project directory [here](https://github.com/calpoly-csai/swanton/tree/master/rasa-1.x).

4. Run the following command in the Rasa project root directory to train the model on the data in the aforementioned Markdown and Yaml files:

```bash
rasa train
```

5. You can test your trained model by running the following command:

```bash
rasa shell
```

Rasa will load up your most recently trained model and allow you to interact with it.

# Generating Training Data #
The following steps will walk you through the process of generating the data needed to train a Rasa Core model to be used for our current system. In addition, if you are looking to port this onto a Raspberry Pi to utilize the voice assistant, you will need to follow the "Speech Generator" steps as well which can be found [here](https://github.com/calpoly-csai/swanton/wiki/Generate-Response-Audio).

## Prerequisites ##
To train a Rasa Core model on your machine, you will need the following:

1. The version we are using for Rasa is version 1 because it is the only version available as a Docker Container for the Raspberry Pi's ARM CPU architecture. As such, the current version of Rasa which we are using can be found [here](https://github.com/calpoly-csai/swanton/blob/master/rasa-1.x/docker-compose.yml#L4). 

2. The datasets for training the model are also required and can be found in CSV format through [this link](https://drive.google.com/file/d/1-LGT3bTQG-JiTyDenYgpJDSbFLqPUh87/view?usp=sharing).

## Story Generator ##
To convert the CSVs to the Markdown format as required by Rasa, you will use the [story_converter.py script](https://github.com/calpoly-csai/swanton/blob/master/story_converter.py). Please be sure that you have downloaded the CSVs mentioned in Prerequisites Step 2.

To convert the dataset, simply run the following command:
```bash
$ python3 story_converter.py --stories /path/to/chatbot_stories.csv --utter /path/to/generic_utterances.csv --intent /path/to/generic_intents.csv
```
The dataset arguments are required to run this program. This program will produce domain.yml, nlu.md, and stories.md to be used for training.