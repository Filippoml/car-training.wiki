## Introduction
The prototype that I decided to develop is based on Artificial Intelligence and Machine Learning using [Unity's MLAgents](https://github.com/Unity-Technologies/ml-agents), which is an open-source Unity plugin that enables games and simulations to serve as environments for training intelligent agents.
Before making this project, I didn’t have any experience with machine learning, so it was a bit challenging for me to understand the theory about it and the integration of the MLAgents with Unity.
Using the MLAgents Toolkit, agents can be trained using reinforcement learning, imitation learning, neuroevolution or other machine learning methods through a simple-to-use Python API. 
I decided to use the reinforcement learning method for this project which works on a simple principle:
the brain will learn by continuously changing its behavior, trying different things to maximize its rewards and to minimize its punishments.
I set the CarAgent to be rewarded in three different ways: rewarding the agent a very small amount (0.001) while it is moving forward, rewarding the agent when it reaches a checkpoint (10 * checkpoints reached) and rewarding the agent with a large amount when it reaches the end (50). Finally, the CarAgent is only punished when it touches a wall (-100 * lesson_number).

## Results Comparison
The purpose of this project is to demonstrate that the more time an agent is trained, the more accurate it will be to follow the road.
For this test, 3 trainings have been completed with 3 different numbers of steps: respectively 80k (green), 165k (blue) and 250k (red). 
![](https://github.com/Filippoml/car-training/blob/master/Wiki/Graph1.PNG?raw=true)
This graph shows the relation between the number of steps and the cumulative rewards. As can be seen, the red one is higher and it’s the agents that have been trained for more time.

![](https://github.com/Filippoml/car-training/blob/master/Wiki/Graph2.PNG?raw=true)
This other graph shows the relation between the number of steps and the number of penalties for a bad prediction. It is evident that the more an agent gets trained the smaller number of bad predictions it does. 


Because I wanted to prove even more that I compared the training of 10 minutes and the training of 30 minutes for 5 minutes for 4 times on Unity to see how many times the agents would fail, colliding with the wall. The table underneath shows the average data of the 4 tests and demonstrates that the longer training has less hits. 
 

![](https://github.com/Filippoml/car-training/blob/master/Wiki/Table.PNG?raw=true)

## Another [example](https://www.youtube.com/watch?v=VMp6pq6_QjI) of usage of MLAgents
One cool example of usage of MLAgents that I found online was about teaching one agent how to park in a 3D physics simulation using the deep reinforcement learning (Proximal Policy Optimization (PPO) algorithm).
 
![](https://github.com/Filippoml/car-training/blob/master/Wiki/Example.PNG?raw=true)
The AI starts off with random behavior, i.e. the Neural Network is initialized with random weights. It then gradually learns to solve the task by reacting to environment feedback accordingly. The environment tells the AI whether it is doing good or bad with positive or negative reward signals.
 
## Learning Sources

### MLAgents Documentation

https://github.com/Unity-Technologies/ml-agents/tree/master/docs

### How to set-up MLAgents

https://www.youtube.com/watch?v=p7YO3uNJvV4  
https://www.youtube.com/watch?v=2wc5gttJ9Oc

### How to work with MLAgents

https://www.youtube.com/watch?v=axF_nHHchFQ  
https://www.youtube.com/watch?v=kl6BeKPfADA  
https://www.youtube.com/watch?v=_YsHcGrM4XI