## Preprocessing

For text normalization and tokenization, stop-words and stemming, [peco](https://github.com/dkmarley/peco) is used:
``` clojure
(def token-stem (tokenizer [:lower-case  :remove-stop-words :porter-stem]))
```
``` clojure
(defn tokenize-and-filter
  "Returns tokenized and filtered text"
  [text freq]
  (let [tokens (token-stem text) freqs (frequencies tokens)]
    (filter (complement nil?)(map #(if (>= (freqs %) freq) %) tokens))))
```
``` clojure
(defn filtered-corpus
  "Returns tokenized and filtered each document in corpus"
  [corpus]
  (map #(tokenize-and-filter (:content %) min-freq) corpus))
```
``` clojure
(def filtered (filtered-corpus corpus))
```
