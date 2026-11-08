# Reinforcement Learning with Pacman

A comprehensive course on reinforcement learning, from bandits and Markov decision processes to
deep RL, planning, offline RL, multi-agent RL and RLHF. The Pacman game of this repository is the
running example: DQN, A2C/PPO, look-ahead search and expert iteration are explained with
excerpts of its code, and the results quoted were obtained with it.

**[Read the course (PDF)](https://github.com/CL-BZH/Pacman/blob/main/Course/rl_with_pacman.pdf)**
· [LaTeX sources](https://github.com/CL-BZH/Pacman/tree/main/Course)

## Contents

1. **Introduction: Pacman as an RL problem** — What RL is and where it is used; a map of the methods; the agent–environment loop; the rules, rewards and observations of games v1 and v2.
2. **Multi-armed bandits** — Regret, ε-greedy, UCB1 (with proof), Lai–Robbins bound, Thompson sampling, gradient bandits, LinUCB.
3. **Markov decision processes** — Returns, value functions, Bellman equations, contractions, optimal policies, other criteria.
4. **Dynamic programming** — Policy and value iteration, asynchronous DP, linear programming; a reduced Pacman game solved exactly.
5. **Monte Carlo and temporal-difference learning** — MC, TD(0), n-step and λ-returns, eligibility traces, SARSA, expected SARSA, Q-learning, off-policy MC.
6. **Value function approximation** — Linear TD and its fixed point, error bound, LSTD, Baird's counterexample, gradient TD.
7. **Deep Q-networks** — Deadly triad, replay, target network, double DQN, dueling, n-step; Rainbow, distributional RL.
8. **Policy gradients and actor-critic methods** — Policy gradient theorem, baselines, GAE, A2C, Gaussian policies, natural gradient.
9. **Trust regions: TRPO and PPO** — Performance difference lemma, TRPO bound, clipped objective; results on Pacman.
10. **Continuous actions** — Deterministic policy gradient, DDPG, TD3, soft actor-critic.
11. **Model-based RL and planning** — Dyna, simulation lemma, MCTS/UCT, AlphaZero, MuZero; Pacman's look-ahead search and expert iteration.
12. **Imitation learning and offline RL** — Behaviour cloning and compounding errors, DAgger, max-ent IRL, GAIL, extrapolation error, TD3+BC, CQL, IQL.
13. **Exploration** — Why dithering fails, R-max and bonuses, pseudo-counts, RND, curiosity, Go-Explore, posterior sampling.
14. **Multi-agent RL** — Markov games, Shapley's theorem, minimax-Q, self-play, CTDE (MADDPG, MAPPO), VDN/QMIX.
15. **RL from human feedback** — Bradley–Terry reward models, KL-regularised PPO, GRPO, DPO (with derivation), RLAIF.

## Prerequisites

Elementary probability (conditional expectation, Markov chains), linear algebra, and the basics
of neural networks and gradient descent. All proofs are given in full.

