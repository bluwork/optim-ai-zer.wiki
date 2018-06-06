## Preprocessing

For text normalization and tokenization, stop-words and stemming, [peco](https://github.com/dkmarley/peco) is used:
``` clojure
(def token-stem (tokenizer [:lower-case  :remove-stop-words :porter-stem]))
```
For keeping reference on all unique keywords in corpus, we use:
``` clojure
(def unique-words (atom #{}))
```
Prefered frequency (e.g. tokens with frequency in document less than 2 will not be used in calculation). For corpus prepared with links in feed.clj (380 documents), best results are with pref-frequency value 1.
``` clojure
(def pref-frequency 1)
```
For tokenization, stemming and stop-words removal we call func ``` (tokenize text)```
``` clojure
(defn tokenize
  "Returns tokenized text (input is :content value from article)"
  [text]
  (token-stem text))
```
To later calculate values for DTM, we must clean token list for every document.
``` clojure
(defn single-article-kwords
  "Returns keywords with frequency for given tokenized text"
  [tokenized-text freq]
  (into {} (filter #(> (val %) freq) (frequencies tokenized-text))))
```
This function return all unique words for given corpus (e.g. 380 documents).
``` clojure
(defn corpus-uniques
  "Return unique keywords for given corpus"
  [corpus]
  (set (apply concat (map (fn [x]  (keys (single-article-kwords (tokenize (:content  x)) pref-frequency))) corpus))))
```
Reference to all unique keywords must be created.
``` clojure
(defn remember-uniques
  [corpus]
  (let [cu (corpus-uniques corpus)]
    (reset! unique-words (vec cu))))
```
``` clojure
(remember-uniques corpus)
```

