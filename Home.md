## What is optim-AI-zer?

Project optim-AI-zer is an application which collect, process and recommend articles from RSS feeds for given article by similarity or for given keywords.

Essentialy, optim-AI-zer:

* [Collect text](https://github.com/masandcomm/optim-ai-zer/wiki/RSS-Feed-part) from given RSS feed, remove noise and store it to MySQL database

* [Pre-process text](https://github.com/masandcomm/optim-ai-zer/wiki/Preprocessing) (tokenize and clean for each article in corpus)

* Process values given from previou step and create adequate document term matrix

* Simulated annealing algorithm process matrix using given inputs (list of keywords or similar text) and return list of possible solutions (list of articles similar to given text or list of articles containing given words).

