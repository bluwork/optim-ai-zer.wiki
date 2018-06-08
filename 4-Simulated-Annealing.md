

[Source code](https://github.com/masandcomm/optim-ai-zer/blob/master/src/optim_ai_zer/algos/simann.clj)
## What is purpose of using this algorithm?
Purpose is to find most similar documents in corpus for given document.
## What are inputs and what are outputs?

Inputs are transformed documents, more precisely their numerical representations in document term matrix and document for whom we search similar documents.

Outputs are indices of documents (which we use to fetch similar documents from database).

Other parameters we are need are initial temperature and cooling rate.

How this algorithm works? 

* starts with a random solution

* uses variable representing the temperature which start high and gradually gets lower.

* cost is calculated before and after the change, and the costs are compared:

    * new cost is lower - new solution becomes the current solution - similar to hill climbing
    * new cost is higher - new solution can still become better solution with a certain probability (probability depends from temperature value).

* temperature: willingness to accept a worse solution

    Formula: p=e^((-highcost-lowcost)/temperature)
    
    
* when starts, temperature is very high, exponent is near 0, probability is almost 1
* when temperature decreases, the difference between the high cost and the low cost becomes more important: bigger diff - lower probability.

## How this algorithm is implemented in optim-AI-zer?

* When function ```(sim-ann-articles! reper matrix init-temp cr)``` is called, initial data is given as parameters:
      
    * initial temperature (e.g. 10000).
    * cooling rate (e.g. 0.003).
    * matrix (document term matrix created in the process of [text transformation](https://github.com/masandcomm/optim-ai-zer/wiki/3-Transformation).
    * reper (in this case index of article for whom we calculate similarity).
    * best represents atom which contains references to best solutions (more similar documents indices).
``` clojure
(defn sim-ann-articles!
  "Iterative process for article recommendation system"
  [reper matrix init-temp cr]
  (let [best (atom [(dec (mrows matrix))])]
    (loop [temp init-temp sol (inc reper)]
      (if (< (u/vec-dist matrix reper sol) (u/vec-dist matrix reper (last @best))) (swap! best conj sol))
      (if (< temp 1)
        (reverse @best)
        (recur (* temp (- 1 cr)) (calculate-cost matrix reper sol temp) )))))
```
* For every loop:
    * temp decrease, acceptance probability decrease
    * cost is calculated by calling ``` (calculate-cost matrix reper sol temp)```
        - if acceptance probability is bigger than random number 0 - 1 new solution is better solution,
        - if is not, old solution stays for the next iteration.

``` clojure
(defn calculate-cost
  "Calculate cost and return old or new solution based on
   acceptance probability"
  [matrix reper sol temp]
  (let [next-sol (u/rand-w-o-num! (mrows matrix) reper)]
    (if (> (acceptance-probability (u/vec-dist matrix reper sol) (u/vec-dist matrix reper next-sol) temp) (rand))
      next-sol
      sol)))
```

## How do we calculate acceptance probability?

First, explanation - what ``` curr-dist``` and ``` new-dist``` are?

They represent cosine distances between two documents in document term matrix.

``` cos-distance = 1 - cos-similarity``` 
    
``` curr-dist``` represent cosine distance between our reper document and old 
solution, and  ``` new-dist``` represents cosine distance between our reper 
document and new solution.

If ```new-dist``` is smaller, documents are similar, function return probability
 of 1.0, which indicate that new solution is better solution.

In other case, probability is calculated from formula which will 
return high probability if temperature is high, and very small value if temperature is near 0. In other
words, sometimes when temp is very high, worse solution may be accepted as new solution in search
for global minimum.

``` clojure
(defn acceptance-probability
  "Returns probability based on distances and temperature."
  [curr-dist new-dist temp]
  (if (< new-dist curr-dist)
    1.0
    (Math/exp (/ (- curr-dist new-dist) temp))))
```

When temperature drops below 1, looping is over and function ```simulate-annealing!```
returns list of best solutions (indices of documents numbers in db).
``` clojure
(if (< temp 1)
        (reverse @best)
 ....)
```
