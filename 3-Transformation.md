## Text transformation

For each document weight of each term is calculated. Every document holds value of each unique keyword in corpus (with frequency defined in previous step (pref-frequency).
``` clojure
(defn generate-dt-row
  [document]
  (let [uniq-num (count @unique-words)]
    (map (fn [uniq-word] (if (some #(= (key %) uniq-word) document)
                         (float (/ (document uniq-word) uniq-num))
                         0.0)) @unique-words)))
```
Every document is added to list.
``` clojure
(defn source-tf
  "Returns seq of lists with numerically crunched articles -
  ready for matrix"
  [prepared-docs]
  (map #(generate-dt-row  %) prepared-docs))
```
Next step is creation of Document Term Matrix.
``` clojure
(defn dt-m
  "Create document term matrix for each article using Neanderthal"
  ([] (dt-m (prepare-docs-for-dtm)))
  ([docs] (u/dge-matrix (source-tf docs))))
```
Matrix is ready to be used in [Simulated Annealing algorithm](https://github.com/masandcomm/optim-ai-zer/wiki/4-Simulated-Annealing).