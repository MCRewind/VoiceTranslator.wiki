Welcome back to the VoiceTranslator Wiki!

Today we added indexing to our language dictionaries. We did this by reading words from a huge English word list and comparing them to the Yandex online dictionary, if the word exists in both than an id is assigned and a Word object is populated. We will run the program over night to write the 500,000 words to a json file for easier reading in the future.

We also added Spanish verb tense for past, present, future and progressive and added irregulars for past and preset. 

Next we plan to finish Spanish verb tenses than begin on French and English. Assuming the json writing goes to plan we will switch to reading word objects from jsons with google's Gson library. 

-Clayton & Stuart