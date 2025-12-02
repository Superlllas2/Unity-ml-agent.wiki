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

*   Simple 3D room (fixed size).
    
*   **Agent**: capsule with Rigidbody.
    
*   **Ball**: sphere with Rigidbody.
    
*   **Target**: static position in the scene.
    
*   Spawn positions are **fixed** for controlled experiments (random spawn code is commented out).
    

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

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   public override void OnEpisodeBegin()  {      ballInTargetZone = false;      agentRb.velocity = Vector3.zero;      agentRb.angularVelocity = Vector3.zero;      ballRb.velocity = Vector3.zero;      ballRb.angularVelocity = Vector3.zero;      // DEFAULT SPAWN      transform.position = startAgentPos;      transform.rotation = startAgentRot;      ball.position = startBallPos;      ball.rotation = startBallRot;      previousBallToTargetDist = Vector3.Distance(ball.position, target.position);      SuccessTracker.Add(0);      if (cornerDetector) cornerDetector.wallsTouching = 0;  }   `

Observations
------------

The agent uses **vector observations** only (no visual observations).

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   public override void CollectObservations(VectorSensor sensor)  {      Vector3 agentToBall = ball.position - transform.position;      sensor.AddObservation(agentToBall.normalized);      sensor.AddObservation(agentToBall.magnitude);      Vector3 ballToTarget = target.position - ball.position;      sensor.AddObservation(ballToTarget.normalized);      sensor.AddObservation(ballToTarget.magnitude);      sensor.AddObservation(agentRb.velocity);      sensor.AddObservation(agentRb.angularVelocity);      sensor.AddObservation(ballRb.velocity);  }   `

Included information:

*   Agent → ball:
    
    *   normalized direction
        
    *   distance
        
*   Ball → target:
    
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

1.  Move on X-axis (left/right).
    
2.  Move on Z-axis (forward/back).
    
3.  Rotate around Y-axis.
    

### Action Application

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   public override void OnActionReceived(ActionBuffers actions)  {      var move = new Vector3(actions.ContinuousActions[0], 0, actions.ContinuousActions[1]);      var rotate = actions.ContinuousActions[2];      agentRb.AddForce(move * forceMultiplier);      if (agentRb.angularVelocity.magnitude < 1f)          agentRb.AddTorque(Vector3.up * rotate * torqueMultiplier);      // Reward ball progress toward the goal      var currentBallToTargetDist = Vector3.Distance(ball.position, target.position);      var delta = previousBallToTargetDist - currentBallToTargetDist;      previousBallToTargetDist = currentBallToTargetDist;      if (delta > 0f) AddReward(0.1f * delta);      // Step penalty      AddReward(-0.001f);  }   `

### Heuristic Controls

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   public override void Heuristic(in ActionBuffers actionsOut)  {      var c = actionsOut.ContinuousActions;      c[0] = Input.GetAxis("Horizontal");      c[1] = Input.GetAxis("Vertical");      c[2] = Input.GetKey(KeyCode.Q) ? -1f : Input.GetKey(KeyCode.E) ? 1f : 0f;  }   `

Reward Function
---------------

The final reward system used in experiments is **lightly shaped**:

*   Progress reward: ball moving closer to target.
    
*   Collision reward: agent colliding with the ball.
    
*   Step penalty: small negative reward each step.
    
*   Success reward: large positive reward when ball reaches target.
    

### Progress Reward and Step Penalty

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   // Inside OnActionReceived  var currentBallToTargetDist = Vector3.Distance(ball.position, target.position);  var delta = previousBallToTargetDist - currentBallToTargetDist;  previousBallToTargetDist = currentBallToTargetDist;  if (delta > 0f)      AddReward(0.1f * delta);   // reward for progress  AddReward(-0.001f);            // step penalty   `

### Collision Reward

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   private void OnCollisionEnter(Collision collision)  {      if (collision.gameObject.CompareTag("Ball"))      {          AddReward(0.2f);       // reward for hitting the ball      }  }   `

### Success Reward and Logging

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   public void NotifyBallEnteredGoal()  {      ballInTargetZone = true;      SuccessTracker.Add(1);      AddReward(3f);             // main success reward      EndEpisode();      var rate = SuccessTracker.GetRate();      Academy.Instance.StatsRecorder.Add("PushBall/SuccessRate", rate);      Debug.Log($"Success Rate: {rate:P2}");  }   `

Experiment 1 – Network Width Variation
--------------------------------------

### Goal

Evaluate how network width affects learning speed and stability on the PushBall task.

### Shared Settings

*   PPO trainer.
    
*   Same environment, observations, actions, and reward function.
    
*   Same batch size, buffer size, learning rate, and other PPO hyperparameters.
    
*   Same maximum steps and time horizon.
    

### Network Configurations

*   hidden\_units = 64
    
*   hidden\_units = 128
    
*   hidden\_units = 256
    

Each configuration was trained on:

*   MacBook Pro (M3 Max).
    
*   Windows 11 (RTX 4090).
    

### Summary of Findings

*   All three network widths were capable of solving the task.
    
*   hidden\_units = 128 gave the best balance between:
    
    *   convergence speed,
        
    *   stability of the learning curve,
        
    *   and training time.
        
*   hidden\_units = 64 worked but showed more variance.
    
*   hidden\_units = 256 did not provide a significant improvement for this simple environment.
    
*   Windows runs consistently finished faster in wall-clock time due to higher throughput.
    

**Conclusion:** hidden\_units = 128 was selected as the baseline architecture for Experiment 2.

Experiment 2 – Batch Size Variation (Primary Evaluation Task)
-------------------------------------------------------------

### Goal

With the network width fixed to 128, evaluate how **PPO batch size** affects:

*   learning behaviour,
    
*   training stability,
    
*   and hardware performance (Mac vs Windows).
    

### Fixed Configuration

*   PPO trainer.
    
*   hidden\_units = 128, num\_layers = 2.
    
*   Same environment and reward function as in Experiment 1.
    
*   Same:
    
    *   learning rate,
        
    *   buffer size ratio,
        
    *   max steps,
        
    *   time horizon,
        
    *   and other PPO hyperparameters.
        

### Batch Sizes Tested

*   batch\_size = 1024
    
*   batch\_size = 2048
    
*   batch\_size = 4096
    

Each batch size was tested on:

*   MacBook Pro (M3 Max).
    
*   Windows 11 (RTX 4090).
    

Total: **6 runs**.

### Expected Effects of Batch Size

*   Smaller batch size:
    
    *   More frequent updates.
        
    *   Noisier gradients.
        
    *   Faster early learning in wall-clock time.
        
*   Larger batch size:
    
    *   Less frequent updates.
        
    *   Smoother, more stable learning curves.
        
    *   Higher computational and memory cost per update.
        

### Observed Behaviour

#### batch\_size = 1024

*   High update frequency.
    
*   Learning curves more noisy and spiky.
    
*   Faster initial improvement in wall-clock time.
    
*   Lower per-update compute cost on both machines.
    

#### batch\_size = 2048

*   Good trade-off between:
    
    *   stability,
        
    *   convergence speed,
        
    *   and compute cost.
        
*   Becomes a practical “default” choice for this environment.
    

#### batch\_size = 4096

*   Very smooth and stable learning curves.
    
*   Fewer updates per unit time.
    
*   Clearly higher computational load:
    
    *   Windows handles this well (high steps/sec).
        
    *   Mac shows a significant drop in steps/sec and longer time to converge.
        

Hardware Comparison
-------------------

### MacBook Pro (M3 Max)

*   Handles batch\_size = 1024 and 2048 without major issues.
    
*   With batch\_size = 4096:
    
    *   Steps per second drop noticeably.
        
    *   Training time increases significantly.
        
*   Becomes the bottleneck at the largest batch size.
    

### Windows Desktop (Ryzen 9 + RTX 4090)

*   Maintains high throughput for all tested batch sizes.
    
*   Converges faster in wall-clock time across 1024 / 2048 / 4096.
    
*   Large batch sizes are less problematic due to stronger CPU/GPU.
    

Conclusions
-----------

*   **Network width:**
    
    *   hidden\_units = 128 is sufficient for the PushBall task.
        
    *   Larger networks did not significantly improve results.
        
*   **Batch size:**
    
    *   Strongly affects learning dynamics and stability.
        
    *   Smaller batches (1024) → faster but noisier training.
        
    *   Larger batches (4096) → smoother learning but much heavier computation.
        
*   **Hardware:**
    
    *   The Windows machine scales better with larger batch sizes.
        
    *   The MacBook M3 Max becomes a performance bottleneck at high batch sizes.
        

**Best overall configuration for this task:**

*   PPO with:
    
    *   hidden\_units = 128
        
    *   batch\_size = 2048
        

Future Work
-----------

Possible extensions:

*   Vary additional PPO hyperparameters:
    
    *   learning\_rate
        
    *   buffer\_size
        
*   Add static obstacles or additional boxes to increase environment complexity.
    
*   Compare curriculum learning vs no curriculum.
    
*   Repeat the batch size evaluation using **SAC** instead of PPO.

