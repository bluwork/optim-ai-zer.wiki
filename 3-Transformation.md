## Text transformation

Machines (computers) don't understand words (for now), only numbers. So, we need to send them numbers. Lot of them.
How to do that?
 * Solution:
     * Every document in corpus will become array of numbers in [document term matrix](https://en.wikipedia.org/wiki/Document-term_matrix). Length of every array will be same and equal to number of unique filtered words in corpus.
     * If document have unique word in self, then weight is calculated using TF-IDF,
     * If document don't have word, weight is 0.
    
* This function calculate term frequency in document.     
``` clojure
(defn tf
  "Return single term frequency in given doc"
  [term doc]
  (if (some #(= term %) doc)
    (double (/ ((frequencies doc) term) (count doc)))
    0.0))
```
* This function tell us in how much documents we can find given term
``` clojure
(defn doc-with-term
  [term filtered-corpus]
  (apply + (map (fn [doc] (if (some #(= term %) (keys (frequencies doc)))
                            1
                           0)) filtered-corpus)))
```
* This function calculate inverse document frequency for given term in whole filtered corpus.
``` clojure
(defn idf
  "Return idf value of single term in corpus"
  [term]
  (Math/log (/ (count filtered) (+ 1 (doc-with-term term filtered)))))
```

* This function returns all unique terms for given corpus. Size of this list is, practically, size of each document in document term matrix.

``` clojure
(defn corpus-uniques
  "Return unique keywords for given corpus"
  [filtered-corpus]
  (set (mapcat #(set %) filtered-corpus)))
```
* In this phase of development, we only referencing var. In later, this value can be persisted in db, and change only when corpus change.
``` clojure
(def uniques (corpus-uniques filtered))
```
* To have less calculation for IDF for each term, we, in advance, calculate IDF once, for every unique term. Later, we use this value when calculating TF-IDF weight for each document.

``` clojure
(defn idf-uniques
  [uniques]
  (apply hash-map (mapcat (fn [word] [word (idf word)]) uniques)))
```
For now, just referencing. In later, persistence to db is preferable, and changing only when unique terms change.

``` clojure
(def idfs (idf-uniques uniques))
```
* All preparation is done, and we are ready to finally calculate TF-IDF for each term. 
``` clojure
(defn generate-dt-row
  [document]
    (map (fn [uniq-word] (if (some #(=  % uniq-word) document)
                         (* (tf uniq-word document) (idfs uniq-word))
                         0.0)) uniques))
```
*This function do most of hard work, preparing matrix by generating row for each document and column for each unique term in corpus.
``` clojure
(defn dt-m
  "Create document term matrix for each article using Neanderthal"
  []
  (u/dge-matrix (map #(generate-dt-row %) filtered)))
```
* And finally, we have matrix.

``` clojure
(def matrix (dt-m))
```
Matrix is ready to be used in [Simulated Annealing algorithm](https://github.com/masandcomm/optim-ai-zer/wiki/4-Simulated-Annealing).