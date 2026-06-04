## Why?
- We want to be able to analyze Markov Chains
- We need a way to manage all of the data we get from fly tracking

## What?
- A Python class
- Storage and conversion functions for Markov chains written in NumPy and Pandas
- Processing from behavioral .csv files

## How?

1. Create a MarkovChain object by importing (`from MarkovChain import MarkovChain`) and instantiating the MarkovChain object as in this example:

```
t1_chain = MarkovChain(filepath, name="Treatment 1")
```

2. The chain will automatically run conversion functions, giving us the transition matrices and entropy calculations.

These can be accessed with the following syntax.

```
t1_chain.probability_list -> a list of transition probability matrices
t1_chain.frequency_list -> a list of transition frequency matrices
t1_chain.entropy_vals -> entropies calculated per matrix
```