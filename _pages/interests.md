---
layout: page
title: interests
permalink: /interests/
description: Research interests and areas of focus.
nav: true
nav_order: 2
---

For what I read outside of research, see my [bookshelf](/books/).

### Research Interests

My research interests lie in making AI systems more trustworthy and useful for real-world decision making. Modern AI systems are very powerful, as evidenced by their successes, yet remain limited in where we can safely apply them. As we move toward using AI as autonomous agents that can plan and act by themselves, or as human-in-the-loop systems, I would like to study a few important questions:

1. How do we know when a model does not know? How can an AI component communicate its uncertainty to downstream systems or human experts in the loop?
2. How should an agent act if it is uncertain? When is it the right time to collect additional data to be more certain, and when is it appropriate to relinquish control to a human in the loop?

Below is a non-exhaustive list of topics that grow out of these questions:

#### Uncertainty Quantification in Deep Learning

This stems from my earlier work on interpretability and confidence calibration. I believe AI systems should be transparent in their reasoning and epistemically aware—they should know what they don't know, and be able to communicate it. A lack of this awareness and interpretability stifles adoption in areas where human-AI collaboration could genuinely help. I am particularly interested in probabilistic and Bayesian approaches for quantifying uncertainty in deep neural networks (not just LLMs), and in how a user can actually tell when a model is uncertain.

#### Decision Making Under Uncertainty

For sequential decision-making agents, knowing you are uncertain is only half the problem. The next question is what to do about it. Once an agent is uncertain about its understanding of the world, what is the best way to act? This naturally touches on the explore–exploit framework and reinforcement learning. Additionally, we can view LLM agents in this framework. Abstention and tool calls are then framed as decisions made when the agent is uncertain. I am interested in how these decisions can weigh the cost of additional resources against the expected information gain. Maybe one way to look at this would be through the lens of reinforcement learning (not RLHF or RLVR, but the good old RL when agents used to play games).

#### Grounded Synthesis & Factuality in LLMs

When it comes to reducing hallucinations in language models, self-verification of facts before answering is a reasonable starting point, at least when an answer can be broken down into atomic claims that can be verified independently. What interests me more is open-ended synthesis: parts of the answer may be directly checkable, but how do we also make sure that the inferences and causal links stay grounded in verifiable facts?

#### Human Inductive Biases & Sample Efficiency

Finally, I am very interested in how humans perceive and reason about the world. Deep learning is very powerful, yet it struggles with things humans do effortlessly—causal reasoning, understanding how the world works, and learning in few-shot or zero-shot settings. My hypothesis is that this stems from inductive biases in how we learn. I am interested in identifying these biases and the learning mechanisms behind them, exploring whether they transfer to deep neural networks, and seeing if they can lead to better sample efficiency and stronger priors.
