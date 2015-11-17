# The problem

You have a symbol set (e.g. *1,2,3,4* or *5,6,7,8*) and you want to have a pseudorandom, _countable, finite_ (lacks redundancy) set of tuples that solely consist of those very symbols. Furthermore you want to consume, access tuples by index. Here pseudorandom means that alice or the bad guy can guess the predecessor or successor of element _n_ of the set with negligible propability.

Typical application is to assign an object an ID consisting of a reduced symbol set (so no ISO-8859-1 but just 1,2,3,4 whatsoever).

## Naive Approach

Taking an element just by chance and checking whether is was already consumed would work ... if you have plenty of time and can cope with non-determinism. You think bad idea, me too. So let's move on.

# The approach

We build the index set xs' over the shuffle of the symbol set xs.

e.g. ```xs = [1 2 3 4] xs' = [2 3 1 4]```