## Preprocessing

Text normalization:
High/low frequency words removal:
Stop-words removal:
POS Tagging:
Stemming:
``` clojure
(def token-stem (tokenizer [:lower-case  :remove-stop-words :porter-stem]))
```
``` clojure
(def corpus (db/all-articles))
```
``` clojure
(def unique-words (atom #{}))
```
``` clojure
(def pref-frequency 1)
```
``` clojure
(defn tokenize
  "Returns tokenized text (input is :content value from article)"
  [text]
  (token-stem text))
```
``` clojure
(defn single-article-kwords
  "Returns keywords with frequency for given tokenized text"
  [tokenized-text freq]
  (into {} (filter #(> (val %) freq) (frequencies tokenized-text))))
```
``` clojure
(defn corpus-uniques
  "Return unique keywords for given corpus"
  [corpus]
  (set (apply concat (map (fn [x]  (keys (single-article-kwords (tokenize (:content  x)) pref-frequency))) corpus))))
```
``` clojure
(defn remember-uniques
  [corpus]
  (let [cu (corpus-uniques corpus)]
    (reset! unique-words (vec cu))))
```
``` clojure
(remember-uniques corpus)
(count @unique-words)
```
``` clojure
(defn generate-dt-row
  [document]
  (let [uniq-num (count @unique-words)]
    (map (fn [uniq-word] (if (some #(= (key %) uniq-word) document)
                         (float (/ (document uniq-word) uniq-num))
                         0.0)) @unique-words)))
```
``` clojure
(defn prepare-docs-for-dtm
  ([] (prepare-docs-for-dtm (db/all-articles)))
  ([corpus] (map #(single-article-kwords (tokenize (:content %)) pref-frequency) corpus)))
```
``` clojure
(defn source-tf
  "Returns seq of lists with numerically crunched articles -
  ready for matrix"
  [prepared-docs]
  (map #(generate-dt-row  %) prepared-docs))
```
``` clojure
(defn dt-m
  "Create document term matrix for each article using Neanderthal"
  ([] (dt-m (prepare-docs-for-dtm)))
  ([docs] (u/dge-matrix (source-tf docs))))
```
``` clojure
(defn train-d
  "Return indices for training and test data. Not yet implemented"
  [percent]
  (let [articles (db/all-articles) train-size (/ (* percent (count articles)) 100)]))
```    
(
