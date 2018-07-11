# Word embeddings (word2vec)
## 1. Change parameters like 'learning rate' then see the change in Loss and how the nearby words change
# Implementation:
### I changed the learning rate from 0.01 to 0.05
# Observation:
### Loss was higher with higher learning rate
### Time the program took to run was higher with greater learning rate

# 2. Change the window size then see the result and justify how and why it changes
# Implementation:
### I changed the window size from 1 to 5
# Observation:
###  The loss was smaller with the larger window size.

# 3. Change the embedding size then see the result and nearby words output
# Implementation:
### I  changed the embedding size from 150 to 15.
# Observations
 ### The loss was significantly smaller with the smaller embedding size 
### Program Ran Faster
### Words has more spaces.
# 4. Change the number of steps and then justify the result
# Implementation:
### I changed the number of steps from 200001 to 1000.
# Observations
 ### Large time to run
### Results were less accurate
5. Show the graph for W2Vec in TensorBoard
