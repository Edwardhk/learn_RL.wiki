## Short personal summary of the RL paper read


### 1. Reinforcement Learning for a Simple Racing Game
Link: `https://web.stanford.edu/class/aa228/reports/2018/final150.pdf`

It has an in-depth discussion about the `CarRacing-v0` environment by OpenAI gym.

```
Basic environment setup for CarRacing-v0
- Score calculation, action and observation

Limitation of classic RL algorithm on large observation, i.e. 96x96x3(RGB)
⨉ Maximum likelihood-based methods
⨉ Table-based model-free methods
⨉ Linear approximation 

Potential pre-processing techniques for reducing computational cost
- Resizing and downsampling the image input
- Idenify whether it's 'road' or 'not road'
- The pre-processing needs to be low latency
- Still cannot get manageable state space

Suggested Deep Q-learning for this problem
- Use experience replay (refer to paper[1]), for decorrelating successive training samples
- Use an auxilary network called target network

Compared three class of neural network
1. Fully connected neural network
    - Small upward trend
    - Still receive negative value after ~1300 epochs
    - Can act as baseline benchmark

2. Convolutional neural network
    - Increased average reward after ~50 epochs
    - Set exploration to 0.3 -> receive positive rewards within ~5 epochs 

3. Transfer learning with VGG16
    - Network too deep and receive bottleneck for CPU
    - Failed to speed up the training
    - Excellent for grouping simliar images
```

### 2.  Playing Atari with Deep Reinforcement Learning
Link: `https://arxiv.org/pdf/1312.5602v1.pdf`

This paper has been referred by lots of reinforcement learning publishing.
```
TBC
```

### 3. End-to-End Race Driving with Deep Reinforcement Learning
Link : `https://team.inria.fr/rits/files/2018/02/ICRA18_EndToEndDriving_CameraReady.pdf`

This paper focuses on advanced design on CNN, reward shaping and several learning strategies, overall performance of the agents are better than #2
```
TBC
```
