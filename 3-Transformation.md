## Text transformation

Bag of Words - Vector Space Model

Term document matrix

Document Term Matrix

defn tf
  "Return single term frequency in given doc"
  [term doc]
  (if (some #(= term %) doc)
    (double (/ ((frequencies doc) term) (count doc)))
    0.0))

(defn term-count
  "Return count of single term in document"
  [term doc]
  (if (some #(= term %) doc)
    ((frequencies doc) term)
    0))

(defn idf
  "Return idf value of single term in corpus"
  [term docs]
  (Math/log (/ (count docs) (apply + (map #(term-count term %) docs)))))

(defn tf-idf
  "Return tf-idf value for single term in corpus"
  [term doc docs]
  (* (tf term doc) (idf term docs)))

(defn source-tf-idf
  [tokenized-corpus]
  (let [z tokenized-corpus]
    (map (fn [y] (map (fn [x] (tf-idf x y z)) y)) z)))

(defn tf-idf-matrix
  "Create document term matrix for each article using Neanderthal"
  [prepared-docs] (u/dge-matrix (source-tf-idf prepared-docs)))

(defn kwords-for
  [index]
  (into {} (single-article-kwords (tokenize (:content (nth corpus index))) pref-frequency)))

(defn same-kwords
  [f s]
  (filter (complement nil?) (map (fn [x] (if (some #(=  % x) (keys (kwords-for s)))
                  x)) (keys (kwords-for f)))))