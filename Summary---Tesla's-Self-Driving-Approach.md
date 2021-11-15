Tesla has spent huge amounts of resources into developing a self-driving car.
They do sophisticated AI research, develop their own AI training chip and
run their own GAN-empowered simulator to train in a synthetic world.
Following information is taken from a presentation held on 20th August 2021,
available on YouTube (takes ~1h).

## Sensors
- 8 cameras surrounding the car
- each camera provides a 1280x960 resolution (12-bit pixels) at 36 fps
- nothing else

## Model: HydraNet
- image preprocessing into feature vectors
- task-related processing on those features to fulfill self-driving tasks
- HydraNet:
  - task-related processes share the same preprocessed feature vectors as input
  - preprocessing = body of the hydra
  - task-related processing = heads of the hydra

## Image Preprocessing
- image rectification as signal normalization
- convolution with several RegNets containing residual blocks
  <br>-> signal processing at different scales and precisions
- following signal outputs after each block:
  - preproc: 160x120x64
  - block 1: 80x60x128
  - block 2: 40x30x256
  - block 3: 20x15x512
- feature processing with multi-scale BiFPN (bidirectional feature pyramid networks)
- output: set of features to be processed

## Object Detection
- fuse all camera signals into a single vector-space (map view)
- goal: predict for each pixel whether it's part of an object
- general approach:
  - create a key-value store for label bookkeeping
  - encode image patches into sin() / cos() parts -> estimate distances
  - estimate whether the patch is part of an object, and for instance which type of object
  - distill objects by interfering the signal labels of different camera signals (predict + search)
  - use a transformer to predict the output vector-space by processing the features
- refinement for memorization issue:
  - contextual information needs to be memorized (e.g. which direction a lane goes)
  - e.g. objects are hidden behind others, but they are still crucial for decision making
  - solution:
    - use a time-based and a space-based object cache in addition to the live signal
      <br>note: only time-based caches would vanish when e.g. waiting at a crossroad
    - process this information with RNNs into a context
    - consider the confidence of each information source

## Planning
- combination of discrete search and continuous optimization
- basic approach:
  - shrink signal into a convex corridor using discrete search
  - refine the search into a smooth trajectory by continuous optimization
- multi-object planning:
  - other vehicles make their own driving decisions
  - need to be simulated by the planning as well to predict possible outcomes
- trajectory prediction and obstacle avoidance:
  - Monte-Carlo tree search (reinforcement learning)
  - like an Atari game: walking the agent to the goal

## Training Datasets and Labeling
- datasets:
  - real driving data collection using a fleet of cars
  - synthetic world simulation using GANs to render features
  - real world reconstructions of failures using the simulator
- labeling:
  - label objects in 4D vector space (video data)
    <br>-> helps at not having to label each object for each frame
  - done either manually or automatically

## References
- [Tesla AI Day 2021](https://youtu.be/j0z4FweCy4M?t=2827) (~1h watch time)
- [RegNet paper](https://arxiv.org/pdf/2101.00590.pdf)
- [BiFPN paper](https://arxiv.org/pdf/1911.09070v7.pdf)
- [Multi-scale BiFPN paper](https://openreview.net/references/pdf?id=KglEqeXPE0)
- [GANs paper](https://arxiv.org/pdf/1906.01529.pdf)
- [Reinforcement learning paper](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf)
