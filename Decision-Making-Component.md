# Our Implementation 
## Finite-state machine for speed control 
Dependent of the state of Traffic Lights, if the Junctions are free and the Target/ Speedlimit the state change to another.  
* States: Stop, Accelerate, Break, Keep_Velocity
## Finite-state machine for Modules 
Activate all Components needed for the states
* States: Left-Turn, Right-Turn, Strait, U-Turn, Overtake

# Possible Decision-Making Components
### Finite State Machine 
A finite-state machine (FSM) or finite-state automaton (FSA, plural: automata), finite automaton, or simply a state machine, is a mathematical model of computation. It is an abstract machine that can be in exactly one of a finite number of states at any given time. The FSM can change from one state to another in response to some inputs; the change from one state to another is called a transition. An FSM is defined by a list of its states, its initial state, and the inputs that trigger each transition. Finite-state machines are of two types—deterministic finite-state machines and non-deterministic finite-state machines. A deterministic finite-state machine can be constructed equivalent to any non-deterministic one. 

    + 
        * easy to implement 
        * can Cover a lot of scenarios 
        * clear definition of states 
        * was used by group1 last year
    -
        * a lot of if/else statements 
        * many states are necessary 
    
### Decision Tree 
A decision tree is a decision support tool that uses a tree-like model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements.
Decision trees are commonly used in operations research, specifically in decision analysis, to help identify a strategy most likely to reach a goal, but are also a popular tool in machine learning. 

    + 
        * easiest implementation
        * 
    -
        * more then one decision tree necessary? 
        * Can't predict based on previous state 
  
                 
### Bayesian Model
A Bayesian network (also known as a Bayes network, Bayes net, belief network, or decision network) is a probabilistic graphical model that represents a set of variables and their conditional dependencies via a directed acyclic graph (DAG). Bayesian networks are ideal for taking an event that occurred and predicting the likelihood that any one of several possible known causes was the contributing factor. For example, a Bayesian network could represent the probabilistic relationships between diseases and symptoms. Given symptoms, the network can be used to compute the probabilities of the presence of various diseases. 

    + 
        * good results if data quality is unclear
        
    - 
        * more data needed 
        * calculation power needed 
        
        
### Deep learning
Deep learning (also known as deep structured learning) is part of a broader family of machine learning methods based on artificial neural networks with representation learning. Learning can be supervised, semi-supervised or unsupervised.
Deep-learning architectures such as deep neural networks, deep belief networks, deep reinforcement learning, recurrent neural networks and convolutional neural networks have been applied to fields including computer vision, speech recognition, natural language processing, machine translation, bioinformatics, drug design, medical image analysis, material inspection and board game programs, where they have produced results comparable to and in some cases surpassing human expert performance.

    +
        * good results are possible
    -
        * harder to implement
        * could perform badly on untrained scenarios
        * not all variables are transparent
        
    
### Game Theory
Game theory is the study of mathematical models of strategic interactions among rational agents. It has applications in all fields of social science, as well as in logic, systems science and computer science. Originally, it addressed two-person zero-sum games, in which each participant's gains or losses are exactly balanced by those of other participants.

    + 
        * predict behavior of other drivers
    -
        * not feasible for our NPCs? 