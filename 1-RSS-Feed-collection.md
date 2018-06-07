## How to collect data from RSS feed?

For every feed you want to include, you must provide feed link calling function ``` clojure (articles-to-db provider topic)```. For example, when you from core.clj call function
```
(articles-to-db :reuters :science)
```
this call will collect all articles from [reuters science](http://feeds.reuters.com/reuters/scienceNews) feed and put them in db.
Entry in database looks like this:

|id|title|link|content|
|--|-----|----|-------|
|93|Mystery dinosaur ...|https:/ /www.reuters.com/article...|PARIS (Reuters) - The 9-metre long (30 ft) skeleton ...|

For now, while app is still in early release, you can change links only in optim-ai-zer.prep.feed namespace.