## What is Charles?
Charles is an open source virtual assistant project. He is designed to be closely integrated with other systems from [Hoogle](https://github.com/naclcaleb/Hoogle).

## What Makes Him Special?
Most virtual assistants (e.g. Siri, Alexa, Google Assistant, Cortana, Bixby, etc.) use a **selective** model to create their reponses - in other words, they take your response, classify it, and then use pre-programmed responses to answer your request.
But with the neural networks we have now, this is no longer the best use of our resources. Charles uses a **generative** model. This means that instead of choosing from a list of hard-coded responses, he **_creates his own responses_** using a sequence to sequence neural network.

## How far is he along in the process of building?
Charles has a working neural network that can generate responses and a functioning knowledgebase to give him relevant factual information.
The first, most important thing for Charles is his training. We need to create a large (very large) dataset that will correct the weights and biases in the network so that he can give the best responses.

Another thing we need to work on is his API. There are some specific challenges we have to face with this, such as:
Wake word detection on a server using a microphone from a wireless device.
Should the speech recognition happen on a server or on the device?
How should the text-to-speech engine work?

All these are important pieces to Charles, and places where you can help!