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
``` clojure
(defn tf
  "Return single term frequency in given doc"
  [term doc]
  (if (some #(= term %) doc)
    (double (/ ((frequencies doc) term) (count doc)))
    0.0))
```
``` clojure
(defn doc-with-term
  [term filtered-corpus]
  (apply + (map (fn [doc] (if (some #(= term %) (keys (frequencies doc)))
                            1
                           0)) filtered-corpus)))
```
``` clojure
(defn idf
  "Return idf value of single term in corpus"
  [term]
  (Math/log (/ (count filtered) (+ 1 (doc-with-term term filtered)))))
```
``` clojure
(defn corpus-uniques
  "Return unique keywords for given corpus"
  [filtered-corpus]
  (set (mapcat #(set %) filtered-corpus)))
```
``` clojure
(def uniques (corpus-uniques filtered))
```
``` clojure
(defn idf-uniques
  [uniques]
  (apply hash-map (mapcat (fn [word] [word (idf word)]) uniques)))
```
``` clojure
(def idfs (idf-uniques uniques))
```
``` clojure
(defn generate-dt-row
  [document]
    (map (fn [uniq-word] (if (some #(=  % uniq-word) document)
                         (* (tf uniq-word document) (idfs uniq-word))
                         0.0)) uniques))
```
``` clojure
(defn dt-m
  "Create document term matrix for each article using Neanderthal"
  []
  (u/dge-matrix (map #(generate-dt-row %) filtered)))
```
``` clojure
(def matrix (dt-m))
```