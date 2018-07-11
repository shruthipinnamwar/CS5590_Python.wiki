# Word embeddings (word2vec)
Source Code : https://github.com/shruthipinnamwar/CS5590_Python/tree/master/DL-3
YOutube Video : https://youtu.be/71wrhsavIfs
## 1. Change parameters like 'learning rate' then see the change in Loss and how the nearby words change
# Implementation:
### I changed the learning rate from 0.01 to 0.05
# Observation:
### Loss was higher with larger learning rate
### Time the program took to run was higher with bigger learning rate
# Source code and Outputs:
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/1.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/1.PNG)
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/2.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/2.PNG)
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/3.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/3.PNG)
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/4.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/4.PNG)
# 2. Change the window size then see the result and justify how and why it changes
# Implementation:
### I changed the window size from 1 to 5
# Observation:
###  The loss was smaller with the larger window size.
# Source code and Outputs:
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/5.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/5.PNG)
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/6.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/6.PNG)
# 3. Change the embedding size then see the result and nearby words output
# Implementation:
### I  changed the embedding size from 150 to 15.
# Observations
 ### The loss was significantly smaller with the smaller embedding size 
### Program Ran Faster
### Words has more spaces.
# Source code and Outputs:
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/7.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/7.PNG)
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/8.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/8.PNG)
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/9.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/9.PNG)
# 4. Change the number of steps and then justify the result
# Implementation:
### I changed the number of steps from 200001 to 300000.
# Observations
 ### Large time to run
### Results were less accurate
# Source code and Outputs:

![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/10.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/10.PNG)
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/11.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/11.PNG)
5. Show the graph for W2Vec in TensorBoard
![https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/12.PNG](https://github.com/shruthipinnamwar/CS5590_Python/blob/master/DL-3/DL%20ICP3%20Documenation/12.PNG)

References : https://github.com/tensorflow/tensorflow/blob/master/tensorflow/examples/tutorials/word2vec/word2vec_basic.py