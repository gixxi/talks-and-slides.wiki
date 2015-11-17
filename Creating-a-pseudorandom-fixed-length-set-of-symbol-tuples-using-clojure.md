# The problem

You have a symbol set (e.g. *1,2,3,4* or *5,6,7,8*) and you want to have a pseudorandom, _countable, finite_ (lacks redundancy) set of tuples that solely consist of those very symbols. Furthermore you want to consume, access tuples by index. Here pseudorandom means that alice or the bad guy can guess the predecessor or successor of element _n_ of the set with negligible propability.

Typical application is to assign an object an ID consisting of a reduced symbol set (so no ISO-8859-1 but just 1,2,3,4 whatsoever).

## Naive Approach

Taking an element just by chance and checking whether is was already consumed would work ... if you have plenty of time and can cope with non-determinism. You think bad idea, me too. So let's move on.

# The approach

We are using a bit number theorie that is central to modern cryptography, _safe primes_. A safe prime is a prime p of form _2q + 1_ where q is a prime as well. Refer to <a href="https://oeis.org/A005385">Safe Primes</a> for a list up to 2903. Thanks to safe primes we can have a multiplicative group Z of order p, where we can obtain a generator element that generates a subgroup of order q. Since subgroups are non-redundant, we got our pseudorandom set of size q.

In order to have a normalized set ranging from 0 .. q - 1 rather than from 1 .. p - 1 we have to normalize a bit.
To obtain a sample in our symbol system, we just pick an element from the subgroup by index, rebase it to the size of the symbol set and output the symbols as per the rebased digits.

# The code (clojure)

```
(defn rebase [n b]
  [n b]
  (if (= n 0) (list 0)
      (loop [n n xs ()]
        (if (pos? n)
          (recur (quot n b)
                 (conj xs (mod n b)))
          xs))))

(defn pow
  "powers a by b in ring of Z(n)"
  [a b n]
  (loop [a a b b t 1]
    (if (zero? b)
      t
      (let [t (if (odd? b)
                (mod (* t a) n)
                t)
            b (if (odd? b)
                (dec b)
                b)]
        (recur (mod (* a a) n) (quot b 2) t)))))

(defn generator [p q]
  (some
   #(if 
        (= (pow % q p) (dec p)) %)
   (range 2 (- p 2))))

(defn subgroup [p q g]
  (map #(pow g % p) (range 1 q)))

(defn normalized-subgroup [p q]
  (map second 
       (sort-by first (zipmap (into #{} (subgroup p q (generator p q)))
                                     (range)))))

(defn gen [x xs normalized-subgroup minsize]
  "returns a pseudorandom symbol tuple of length (count xs) using the symbols of xs, x must be between 0 and (-> normalized-subgroup count dec). Function ensures that for all x1, x2 x1 not x2 that results are different"
  (let [x (nth normalized-subgroup x)
        xs' (rebase x (count xs))
        raw (map #(get xs %) xs')]
    (concat (repeat (- minsize (count raw)) (xs 0)) raw)))
```

# Examples

Using Symbols 1,2,3,4 getting 28 tupels

```
(println (let [xs (shuffle [1 2 3 4])
               p 59
               q (quot (dec p) 2)
               subgroup (normalized-subgroup p q)
               tupels (map #(apply str (gen % xs subgroup 4)) (range (dec q)))]
           [tupels (count (into #{} tupels))]))
```

results in

> [(3433 3332 3444 3333 3412 3414 3443 3441 3413 3334 3344 3311 3434 3322 3321 3323 3341 3314 3432 3342 3312 3411 3324 3331 3431 3343 3442 3313) 28]

Using Symbols A,B,C,D getting 52 tupels

```
(println (let [xs (shuffle [\A \B \C \D])
               p 107
               q (quot (dec p) 2)
               subgroup (normalized-subgroup p q)
               tupels (map #(apply str (gen % xs subgroup 4)) (range (dec q)))]
           [tupels (count (into #{} tupels))]))
```

results in

> [(DCBB DDAB DACC DDDA DBDA DACD DABD DADB DCCD DACB DDBA DAAA DCBA DABC DDCD DDBB DCCC DAAC DCAB DCAC DAAB DCDD DCDC DCBC DCCA DBDC DCDA DCCB DABB DCAA DABA DAAD DCDB DADC DDCA DDDB DDCB DCAD DDDD DCBD DADA DDAD DDCC DDDC DBDD DADD DACA DBDB DDAA DDBD DDAC DDBC) 52]

