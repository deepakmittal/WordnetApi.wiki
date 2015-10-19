# Welcome to the WordnetApi wiki!

A php library that accesses wordnet (https://wordnet.princeton.edu/) to provide synonyms of words.

## Usage

`echo WordnetApi::_new("happy")->getSynonyms(); //returns all the synonyms`

`echo WordnetApi::_new("happy")->getRandomSynonym(); //returns one the synonyms`