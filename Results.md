The algorithm has been trained for over 2,000 episodes, while having an epsilon value starting as 1.0, with a decay of 0.995 and a minimum of 0.01. The network is a two-layer perceptron with 64 neurons on each layer, and it has been trained fully on **CPU** using *PyTorch* framework on Python 3.6. 

After training, the `agent` got the mean score of 15.1 over the last 100 episodes, the score by episode is plotted below, and it is normal for a Reinforcement Learning algorithm to have scores that have noise, but we can see that a moving average can show that the score is getting higher as we are training.

![scores](https://github.com/pedroprates/navigation-project/blob/master/images/scores.png?raw=true)