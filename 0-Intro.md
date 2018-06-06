## What is optim-AI-zer?

Project optim-AI-zer is an application which collect, process and recommend articles from RSS feeds for given article by similarity or for given keywords.

Essentialy, optim-AI-zer:

* [Collect text](https://github.com/masandcomm/optim-ai-zer/wiki/1-RSS-Feed-collection) from given RSS feed, remove noise and store it to MySQL database.

* [Preprocess text](https://github.com/masandcomm/optim-ai-zer/wiki/2-Preproccesing) (tokenize and clean for each article in corpus).

* Process values given from previous step and create adequate [document term matrix](https://github.com/masandcomm/optim-ai-zer/wiki/3-Transformation).

* [Simulated annealing algorithm](https://github.com/masandcomm/optim-ai-zer/wiki/4-Simulated-Annealing) process matrix using given inputs (list of keywords or similar text) and return list of possible solutions (list of articles similar to given text or list of articles containing given words).

