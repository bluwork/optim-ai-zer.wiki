## Preprocessing

For text normalization and tokenization, stop-words and stemming, [peco](https://github.com/dkmarley/peco) is used:
``` clojure
(def token-stem (tokenizer [:lower-case  :remove-stop-words :porter-stem]))
```
* Function below digest given text:
     * first create tokens using tokenizer defined above.
     * second filter (remove) all tokens which have frequency below value defined in second parameter.
``` clojure
(defn tokenize-and-filter
  "Returns tokenized and filtered text"
  [text freq]
  (let [tokens (token-stem text) freqs (frequencies tokens)]
    (filter (complement nil?)(map #(if (>= (freqs %) freq) %) tokens))))
```

* For each document in corpus this function call function above and create list of tokenized documents.
``` clojure
(defn filtered-corpus
  "Returns tokenized and filtered each document in corpus"
  [corpus]
  (map #(tokenize-and-filter (:content %) min-freq) corpus))
```
* In current phase of development, we just refer value to var filtered. In next development iterations, we can preserve this value in db, and change only when corpus is changed.

``` clojure
(def filtered (filtered-corpus corpus))
```
