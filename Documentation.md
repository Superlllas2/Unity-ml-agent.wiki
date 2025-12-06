# Project Documentation – Reinforcement Learning Evaluation
## 1. Overview

This project evaluates how different **PPO hyperparameters** in Unity ML-Agents affect training performance on two hardware setups:

* **MacBook Pro (MacOS, M3 Max, 64GB RAM)**

* **Windows 11 Desktop (Windows 11, Ryzen 9 7950X, RTX 4090, 64GB RAM)**

The agent’s task is to **push a box to a target zone** in a simple 3D environment.
The core objective is to measure how training curves, sample efficiency, and computation time differ across machines when a key PPO parameter is tweaked.

Two experiments were performed:

* **Experiment 1 - Network Width Variation** (64 / 128 / 256 units)

* **Experiment 2 - Batch Size Variation (Primary Evaluation Task)** (1024 / 2048 / 4096)



## 2. Environment Setup
### Scene Setup

*   Simple 3D room (fixed size)
    
*   **Agent**: sphere with Rigidbody
    
*   **Ball**: cube with Rigidbody
    
*   **Target**: static position in the scene
    
*   Spawn positions are **fixed** for controlled experiments (random spawn code is commented out)
    

### Initialization

```
public override void Initialize()
{
agentRb = GetComponent<Rigidbody>();
ballRb = ball.GetComponent<Rigidbody>();
cornerDetector = ball.GetComponent<BoxCornerDetector>();

startAgentPos = transform.position;
startBallPos = ball.position;
ballRb.WakeUp();
}
```


### Episode Reset
```
public override void OnEpisodeBegin()
{
    ballInTargetZone = false;

    agentRb.velocity = Vector3.zero;
    agentRb.angularVelocity = Vector3.zero;
    ballRb.velocity = Vector3.zero;
    ballRb.angularVelocity = Vector3.zero;

    // DEFAULT SPAWN
    transform.position = startAgentPos;
    transform.rotation = startAgentRot;

    ball.position = startBallPos;
    ball.rotation = startBallRot;

    previousBallToTargetDist = Vector3.Distance(ball.position, target.position);

    SuccessTracker.Add(0);
    if (cornerDetector) cornerDetector.wallsTouching = 0;
}
```

Observations
------------

The agent uses **vector observations** only (no visual observations).

```
public override void CollectObservations(VectorSensor sensor)
{
    Vector3 agentToBall = ball.position - transform.position;
    sensor.AddObservation(agentToBall.normalized);
    sensor.AddObservation(agentToBall.magnitude);

    Vector3 ballToTarget = target.position - ball.position;
    sensor.AddObservation(ballToTarget.normalized);
    sensor.AddObservation(ballToTarget.magnitude);

    sensor.AddObservation(agentRb.velocity);
    sensor.AddObservation(agentRb.angularVelocity);
    sensor.AddObservation(ballRb.velocity);
}
```


Included information:

*   Agent - ball:    
    *   normalized direction
    *   distance
        
*   Ball - target:    
    *   normalized direction        
    *   distance
        
*   Agent:    
    *   velocity        
    *   angular velocity
        
*   Ball:    
    *   velocity
        

Actions
-------

The agent outputs **3 continuous actions**:

1.  Move on X-axis (left/right)
    
2.  Move on Z-axis (forward/back)
    
3.  Rotate around Y-axis
    

### Action Application

```
public override void OnActionReceived(ActionBuffers actions)
{
    var move = new Vector3(actions.ContinuousActions[0], 0, actions.ContinuousActions[1]);
    var rotate = actions.ContinuousActions[2];

    agentRb.AddForce(move * forceMultiplier);

    if (agentRb.angularVelocity.magnitude < 1f)
        agentRb.AddTorque(Vector3.up * rotate * torqueMultiplier);

    // Reward ball progress toward the goal
    var currentBallToTargetDist = Vector3.Distance(ball.position, target.position);
    var delta = previousBallToTargetDist - currentBallToTargetDist;
    previousBallToTargetDist = currentBallToTargetDist;
    if (delta > 0f) AddReward(0.1f * delta);

    // Step penalty
    AddReward(-0.001f);
}
```

### Heuristic Controls

```
public override void Heuristic(in ActionBuffers actionsOut)
{
    var c = actionsOut.ContinuousActions;
    c[0] = Input.GetAxis("Horizontal");
    c[1] = Input.GetAxis("Vertical");
    c[2] = Input.GetKey(KeyCode.Q) ? -1f : Input.GetKey(KeyCode.E) ? 1f : 0f;
}
```

Reward Function
---------------

The final reward system used in experiments is **lightly shaped**:

* Progress reward: ball moving closer to target
    
* Collision reward: agent colliding with the ball (was abused by the agent sometimes, it thought that touching it many times is correct)
    
* Step penalty: small negative reward each step
    
* Success reward: large positive reward when ball reaches target
    

### Progress Reward and Step Penalty

```
// Inside OnActionReceived
var currentBallToTargetDist = Vector3.Distance(ball.position, target.position);
var delta = previousBallToTargetDist - currentBallToTargetDist;
previousBallToTargetDist = currentBallToTargetDist;

if (delta > 0f)
    AddReward(0.1f * delta);   // reward for progress

AddReward(-0.001f);            // step penalty
```

### Collision Reward

```
private void OnCollisionEnter(Collision collision)
{
    if (collision.gameObject.CompareTag("Ball"))
    {
        AddReward(0.2f);       // reward for hitting the ball
    }
}
```

### Success Reward and Logging

```
public void NotifyBallEnteredGoal()
{
    ballInTargetZone = true;
    SuccessTracker.Add(1);
    AddReward(3f);             // main success reward
    EndEpisode();

    var rate = SuccessTracker.GetRate();
    Academy.Instance.StatsRecorder.Add("PushBall/SuccessRate", rate);
    Debug.Log($"Success Rate: {rate:P2}");
}
```

Experiment 1 – Network Width Variation
--------------------------------------

### Goal

Evaluate how network width affects learning speed and stability on the PushBall task. Assumption, was that small network will be fine, but the bigger it gets, noticeably difficult it gets to do a simple task. In simple words, it is too smart for a simple task.

### Shared Settings

* PPO trainer
    
* Same environment, observations, actions, and reward function
    
* Same batch size, buffer size, learning rate, and other PPO hyperparameters
    
* Same maximum steps and time horizon
    

### Network Configurations

* hidden\_units = 64
    
* hidden\_units = 128
    
* hidden\_units = 256
    
Graphs
------
#### Cumulative Reward Overview:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Batch%20Size%20Overall%20Cumulative%20Reward.png)
Hard to make any conclusions. It's here for just an overview.

#### Cumulative Reward Big vs Small networks:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Cumulative%20Reward%20Big%20vs%20Small%20networks.png)
It is clear, that the bigger networked struggled much more than a small one. It took less than 1 million steps for every small network agent to reach the goal. The absolute opposite for a big network.

#### Cumulative Reward Medium Network Mac vs Windows:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Cumulative%20Reward%20Medium%20Network%20Mac%20vs%20Windows.png)
This agent parameter setup, as of the end of the experiment, was the most stable and fitting for the task and environment I made. The task was simple enough to make the experiments running on quite small PPO parameters. This clearly shows, that agents trained on Mac were faster than agents trained on Windows. **This proves that for such simple environment, randomness is more important than hardware.**.

#### Network Entropy Big vs Small networks:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Network%20Entropy%20Big%20vs%20Small%20networks.png)
Even with this graph it is possible to see, that the smaller network entropy drops faster, meaning that it is confident earlier. The big network spikes higher and takes more time to stable off. Generally speaking, smaller network agents reached lower entropy values faster than big network agents. It was also expected that the bigger network, would also have decay faster, having more steep graph, and we can see a tiny bit of the gray graph, the righ-most, that went down quickest.

#### Episode Length Big vs Small networks:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Episode%20Length%20Big%20vs%20Small%20networks.png)
Generally speaking, it was expected, that bigger networks would take more time to stabilize, and would be fluctuating more. It is visible, that the small network fas faster to lower down the episode length, when the big network struggled to learn fast.

#### Network Policy Loss:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Network%20Policy%20Loss%20vs%20Small%20networks.png)
As expected, the same batch size resulted in kind of the same policy loss values. It stayed within one zone. The experiment 2 with different batch sizes showed a very different result. This is not very valuable experiment network wise, but it proves that batch size matters, check out the policy loss in the second experiment.

#### Network Value Loss:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Network%20Value%20Loss%201.png)
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Network%20Value%20Loss%202.png)
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Network%20Value%20Loss%203.png)
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Network%20Value%20Loss%204.png)
Here are the comparison of every experiment in the small environment with a small network with an according experiment in a big environment with a big network. Basically **value loss** tells us how sure the agent is about whether it's doing well or badly. Lower value loss means it understands the situation better. As expected, big network drop value loss faster at the beginning because they have more capacity and can quickly memorize early patterns, however, those patterns are wrong attempts, as expected. So they become confident early, but confident about failing. Later, when the agent finally starts doing the task correctly, the big network has to unlearn that wrong confidence, which caused spikes and instability before it became stable again. Smaller networks drop value loss more slowly because they can’t quickly memorize everything. They stay uncertain longer, but once the behavior improves, they end up learning the correct pattern more smoothly with fewer spikes.

### Summary of Findings

* All three network widths were capable of solving the task. Although it was much more difficult for a big network to do the same task. It needs more data to work better. Basically for a big network will take longer for a simple task, but it will be faster to complete a complex task. But, **if the task for harder, then, bigger network would be more stable** in the end. We could see that on the entropy graph, where in the end, the gray line becomes very vertical, and that's the big network effect. Also, the smaller network had troubles making resultative outcomes from what was happening, when the big network was overfitting the task, that was a difficulty in another way.
    
* hidden\_units = 128 gave the best balance between:   
    * convergence speed        
    * stability of the learning curve   
    * and training time
        
* hidden\_units = 64 worked but was a bit slower
    
* hidden\_units = 256 did not provide a significant improvement for this simple environment. Actually it was struggling for a longer period
    
* Windows runs consistently finished faster in wall-clock time due to higher throughput.
    

**Conclusion:** hidden\_units = 128 was selected as the baseline architecture for Experiment 2. It was the fastest to learn. However, interesting enough, once hidden\_units = 128 got some success, if was really fast to become stable.

Experiment 2 – Batch Size Variation (Primary Evaluation Task)
-------------------------------------------------------------

### Goal

With the network width fixed to 128, evaluate how **PPO batch size** affects:

* learning behaviour
    
* training stability
    
* and hardware performance (Mac vs Windows)
    

### Fixed Configuration

* PPO trainer configuration
    
* hidden\_units = 128, num\_layers = 2
    
* Same environments and reward function as in Experiment 1
    
* Same:    
    * learning rate        
    * buffer size ratio        
    * max steps        
    * time horizon        
    * and other PPO hyperparameters
        

### Batch Sizes Tested

* batch\_size = 1024
    
* batch\_size = 2048
    
* batch\_size = 4096
    

Total: **12 runs**.

### Expected Effects of Batch Size

* Smaller batch size:
   
    * More frequent updates
        
    * Noisier gradients
        
    * Faster early learning in wall-clock time
        
* Larger batch size:
    
    * Less frequent updates
        
    * Smoother, more stable learning curves
        
    * Higher computational and memory cost per update
   
Graphs
------
     
#### Overall Cumulative Reward:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Batch%20Size%20Overall%20Cumulative%20Reward.png)
That is just an overview of everything. This is difficult to make any use of it.

#### Batch Size 1024 Cumulative Reward:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Batch%20Size%201024%20Cumulative%20Reward.png)
Stable learning curves, it was expected to learn faster than a bigger network, but it seems to go unexpected way.

#### Batch Size 4096 Cumulative Reward:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Batch%20Size%204096%20Cumulative%20Reward.png)
Kind of following the same pattern, except the gray one. More unstable than a small batch size.

#### Policy/Entropy:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Batch%20Size%20Policy%3AEntropy.png)
Entropy decreases normally for almost all runs, which means agents explore early and then commit to a stable strategy (less randomness). Some runs drop faster than others, I can't tell if that's because of the batch size. A few curves went higher, meaning those agents kept more exploration and learned slower and less confidently.

#### Episode Length:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Batch%20Size%20Episode%20Length.png)
Episode length drops once the agent learns the task, which confirms successful convergence. Runs with a long lines before dropping show slower learning.

#### Policy Loss:
![alt](https://github.com/Superlllas2/AdvancedTools/blob/master/wiki_pictures/Batch%20Size%20Policy%20Loss.png)
This graph came as expected. Higher batch sizes produced smaller policy updates per iteration.

#### Overall
The final outcome is similar across architectures, but efficiency is worse with increased network size. Event hough it is not that clear on these graphs, but that what I observed, when I was spectating the learning process.

#### batch\_size = 1024

* High update frequency, as expected
    
* Learning curves more noisy and spiky
    
* Faster initial improvement in wall-clock time
    
* Lower per-update compute cost on both machines. The hardware was not as used

* With a small batch size, the agent has to succeed quickly, otherwise it makes wrong conclusions. For example, when the batch was 1024, it though that touching the box many times is success, because his step reward was partially covered by the reward of touching the box. Even though, agent pushed it few times closer to the target zone, it did not learn it.

* In one of the tries it actually learned it. The agent was quick enough to learn, it only took just under 1mil steps, to be able to reach 100% success rate. The only issue is that it took more trainings to finally learn.


Evaluation
----------

#### batch\_size = 2048

* Good balance between stability, convergence speed and compute cost
        
* It's a practical default choice for this environment
    

#### batch\_size = 4096

* Very smooth and stable learning curves
    
* Fewer updates per second, takes more time per step
    
* Clearly higher computational load. Windows handles this well, Mac shows a significant drop in steps/sec and longer time to converge
        

Hardware Comparison
-------------------

### MacBook Pro (M3 Max)

* Handles batch\_size = 1024 and 2048 without major issues
    
* With batch\_size = 4096:   
    * Steps per second drop noticeably       
    * Training time increases significantly
        
* Did not really become the bottleneck at the largest batch size
    

### Windows Desktop (Ryzen 9 + RTX 4090)

* Maintains high throughput for all tested batch sizes
    
* Converges faster in wall-clock time across 1024 / 2048 / 4096
    
* Large batch sizes are less problematic due to stronger CPU/GPU
    

Conclusions
-----------
**General**
It was complicated to understand what is exactly going wrong in the learning process. Wether it is a noisy reward system or randomness, or anything else. I was experimenting and saw different outputs in the learning curves. The most frustration is randomness, because PPO algorithm has its seed and it can take some little to infinity amount of time to reach the first rewards, but it also has to make some sensible conclusions out of it. Initially it is frustrating when I did not know exactly what was the reason for the agent to fail learning. At some point when I decided to simplify the rewarding system, it shown good results. Most of the trainings, it was fast to learn. The lowest time was 5 minutes to reach the goal. Some of them never reached the desired goal, even in 5 hours of training. The longest time to reach success was 2.5 hours. So **even though PPO parameters affect learning curve a lot, the most important is the experience with agent trainings**.

*   **Network width:**
    
    *   hidden\_units = 128 is sufficient for the PushBall task
        
    *   Larger networks did not significantly improve results. It actually made learning more difficult, for a simple task like pushing box.
        
*   **Batch size:**
    
    *   Strongly affects learning dynamics and stability
        
    *   Smaller batches (1024) → faster but noisier training
        
    *   Larger batches (4096) → smoother learning curves but much heavier computation
        
*   **Hardware:**
    
    *   The Windows machine did its job faster. It generally faster than Mac.
        
    *   The MacBook M3 Max **did not** become a performance bottleneck at high batch sizes, as expected
        

**Best overall configuration for this task:**

*   PPO with:
    
    *   hidden\_units = 128
        
    *   batch\_size = 2048
        

Future Work
-----------

Possible extensions: Add static obstacles or additional boxes to increase environment complexity. Play with the PPO parameters making it according to difficulty of the environment. If the task/environments gets too complicated, try testing curriculum learning. Repeat the batch size evaluation using **SAC** instead of **PPO**.

