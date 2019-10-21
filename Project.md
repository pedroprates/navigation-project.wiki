This is the first project from the [Deep Reinforcement Learning Nanodegree](https://www.udacity.com/course/deep-reinforcement-learning-nanodegree--nd893) from Udacity. The project consists on training a [Deep Q-Learning](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf) network, using state-of-the-art techniques such as [Experience Replay](https://arxiv.org/abs/1511.05952), [Double Q-Learning](https://arxiv.org/abs/1509.06461) and others. 

The **DQN** algorithm will run through an *Unity Environment* and will be trained to maximize future expected reward. So it's going to learn to explore and collect bananas, from a square-world, with a simple reward system: **+1** if a *yellow* banana is picked and **-1** if it picks a *blue* one. Therefore the **DQN** algorithm will learn to pick *yellow* bananas while avoiding the *blue* ones. 

## Environment

### Unity Environment

The first step to replicate this project is to download the *Unity Environment* that the **Deep Q-Learning Network** must be trained on. You can select the specific download for your OS:

* [Linux Environment](https://s3-us-west-1.amazonaws.com/udacity-drlnd/P1/Banana/Banana_Linux.zip)
* [Mac OS X Environment](https://s3-us-west-1.amazonaws.com/udacity-drlnd/P1/Banana/Banana.app.zip)
* [Windows 32-bit Environment](https://s3-us-west-1.amazonaws.com/udacity-drlnd/P1/Banana/Banana_Windows_x86.zip)
* [Windows 64-bit Environment](https://s3-us-west-1.amazonaws.com/udacity-drlnd/P1/Banana/Banana_Windows_x86_64.zip)

