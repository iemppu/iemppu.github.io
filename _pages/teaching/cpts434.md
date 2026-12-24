---
layout: page
title: CPTS 434/534 Neural Network Design and Application
permalink: /teaching/cpts434/
description: Spring 2027 · Washington State University · 3 credits
_styles: |
  .cpts434-links { display: flex; flex-wrap: wrap; gap: .4rem 1.8rem; font-weight: 600; }
  .cpts434-outcomes { margin-bottom: 1.75rem; }
  .cpts434-outcomes summary { color: var(--global-theme-color); cursor: pointer; font-weight: 600; }
  .cpts434-outcomes[open] summary, .cpts434-outcomes li { margin-bottom: .5rem; }
  .cpts434-table { width: 100%; margin: 0 0 1.5rem; border-collapse: collapse; color: var(--global-text-color); }
  .cpts434-table th, .cpts434-table td { padding: .45rem .65rem; border-bottom: 1px solid var(--global-divider-color); vertical-align: top; text-align: left; }
  .cpts434-table thead th { background: var(--global-code-bg-color); }
  .cpts434-table th[scope="rowgroup"] { padding-top: 1rem; color: var(--global-theme-color); }
  .cpts434-table .unit { font-weight: 600; }
  .cpts434-table .date { white-space: nowrap; }
  .cpts434-table .focus { width: 62%; }
  @media (max-width: 650px) {
    .cpts434-table th, .cpts434-table td { padding: .45rem .25rem; font-size: .92rem; }
    .cpts434-table .focus { width: auto; }
    .cpts434-table td { overflow-wrap: anywhere; }
    .cpts434-table .date { white-space: normal; overflow-wrap: normal; }
    .cpts434-hw, .cpts434-hw tbody { display: block; }
    .cpts434-hw thead { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
    .cpts434-hw tr { display: grid; grid-template-columns: auto 1fr 1fr; column-gap: .7rem; border-bottom: 1px solid var(--global-divider-color); padding: .65rem 0; }
    .cpts434-hw th, .cpts434-hw td { border: 0; padding: .12rem 0; }
    .cpts434-hw td:nth-child(2) { grid-area: 2 / 1 / 3 / -1; }
    .cpts434-hw td:nth-child(3)::before { content: "Opens "; }
    .cpts434-hw td:nth-child(4)::before { content: "Due "; }
    .cpts434-hw td:last-child { grid-column: 1 / -1; }
  }
---

## Syllabus and Schedule

<p class="cpts434-links">
  <a href="https://drive.google.com/file/d/1yOUrKl_7MIksnkSWTsi5lHLdeEbtpLpw/view?usp=sharing">Course Syllabus (PDF)</a>
  <a href="https://docs.google.com/spreadsheets/d/1llI2D6NvD5KCkrjiCJa5J4RjUSluHWD_y2BbzcgPgeI/edit?usp=sharing">Course Schedule (Google Sheets)</a>
</p>

**Class meetings** Tuesdays and Thursdays, 7:45 AM to 9:00 AM PT, Jan 12 to Apr 29.<br>
**Classrooms** Pullman, SPRK 335 · Tri-Cities, TFLO 210 · Everett, EVRT 358 · Vancouver, VECS 120<br>
**Instructor** Yan Yan, EME 123<br>
**Office hours** Tuesdays, 11:30 AM to 12:30 PM PT, Jan 19 to Apr 30. [Book an office hour](https://calendly.com/yanyan-tju/yan-s-office-hour)

## Course Overview

How do language models generate text, diffusion models turn noise into images, and AI agents decide when to use a tool? We study the neural networks behind these systems, starting with how models learn from data and generalize to new examples.

You will implement and debug neural networks in PyTorch, compare architectures for images, sequences and graphs, and investigate how pretraining, scaling and adaptation affect performance. After studying generative models, reinforcement learning and inference, you will use calibration and conformal prediction to evaluate how reliable model predictions are when the data change.

<details class="cpts434-outcomes">
  <summary>Learning Outcomes</summary>
  <p>By the end of the course, you should be able to do the following.</p>
  <ol>
    <li>Understand the <strong>foundations of machine learning</strong>, including learning problem formulations, generalization, and the roles of statistical, optimization, and computational considerations.</li>
    <li>Understand neural networks as a general framework for <strong>representation learning</strong>, and analyze how architectural design choices affect learning and generalization. Explain what each layer learns from the data.</li>
    <li>Understand the structures, inductive biases, and design principles of major <strong>neural network architectures</strong>, including multilayer perceptrons (MLPs), convolutional neural networks (CNNs), recurrent neural networks (RNNs), graph neural networks (GNNs), and Transformer-based models.</li>
    <li>Understand modern <strong>generative models</strong>, including autoregressive models, generative adversarial networks (GANs), variational autoencoders (VAEs), diffusion models, and flow matching models.</li>
    <li>Apply neural networks to <strong>different data modalities</strong>, including images, sequences, and graphs, through implementation, experimentation, and evaluation. Justify the choice of architecture for each task.</li>
    <li>Develop practical skills for <strong>training and debugging neural networks</strong>, including model implementation, optimization, regularization, and empirical evaluation using modern machine learning toolchains.</li>
    <li>Analyze the development of <strong>modern AI systems</strong>, including pretraining, scaling, adaptation, reinforcement learning, and inference, and evaluate the tradeoffs among predictive performance, computational efficiency, and reliability. Assess calibration and coverage under distribution shift.</li>
    <li>Read, analyze, and <strong>critically evaluate contemporary research papers</strong> in deep learning, and articulate the problem settings, assumptions, and core ideas behind proposed methods.</li>
    <li>Design, execute, and communicate a <strong>research-oriented course project</strong>, including problem formulation, model design, experimental analysis, and presentation of research findings.</li>
  </ol>
  <p><strong>Additional learning objective for graduate students</strong></p>
  <p>Formulate research hypotheses, derive and analyze learning algorithms, <strong>implement and test their core steps in PyTorch</strong>, design controlled experiments, and critically evaluate theoretical and empirical claims in contemporary neural network research.</p>
</details>

## Lecture Schedule

The 27 lectures are organized into six stages and 14 units. Class 0 covers course logistics and notebook setup. All dates are in 2027.

<table class="cpts434-table" aria-label="Spring 2027 lecture schedule">
  <thead>
    <tr><th scope="col">Date</th><th scope="col">Class</th><th scope="col" class="focus">Unit and topic</th><th scope="col">Slides</th></tr>
  </thead>
  <tbody>
    <tr><td class="date">Jan 12</td><th scope="row">0</th><td>Syllabus, course overview and notebook setup</td><td></td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="4" scope="rowgroup">I. Learning Foundations</th></tr>
    <tr><td class="date">Jan 14</td><th scope="row">1</th><td><span class="unit" title="Machine Learning and Generalization">[ML]</span> Learning problems, loss functions, ERM and MLE</td><td></td></tr>
    <tr><td class="date">Jan 19</td><th scope="row">2</th><td><span class="unit" title="Machine Learning and Generalization">[ML]</span> Generalization, PAC learning and model selection</td><td></td></tr>
    <tr><td class="date">Jan 21</td><th scope="row">3</th><td><span class="unit" title="Neural Networks and Backpropagation">[NN]</span> Neural networks, representations and MLPs</td><td></td></tr>
    <tr><td class="date">Jan 26</td><th scope="row">4</th><td><span class="unit" title="Neural Networks and Backpropagation">[NN]</span> Backpropagation and automatic differentiation</td><td></td></tr>
    <tr><td class="date">Jan 28</td><th scope="row">5</th><td><span class="unit" title="Optimization and Training Dynamics">[Train]</span> SGD, momentum, Adam and learning rates</td><td></td></tr>
    <tr><td class="date">Feb 2</td><th scope="row">6</th><td><span class="unit" title="Optimization and Training Dynamics">[Train]</span> Initialization, normalization and training diagnosis</td><td></td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="4" scope="rowgroup">II. Architecture and Inductive Bias</th></tr>
    <tr><td class="date">Feb 4</td><th scope="row">7</th><td><span class="unit" title="Convolutional Neural Networks">[CNN]</span> Convolution, weight sharing and equivariance</td><td></td></tr>
    <tr><td class="date">Feb 9</td><th scope="row">8</th><td><span class="unit" title="Convolutional Neural Networks">[CNN]</span> Hierarchical representations, receptive fields and ResNets</td><td></td></tr>
    <tr><td class="date">Feb 11</td><th scope="row">9</th><td><span class="unit" title="Sequence Modeling and Attention">[Seq]</span> Sequential data, RNNs and BPTT</td><td></td></tr>
    <tr><td class="date">Feb 16</td><th scope="row">10</th><td><span class="unit" title="Sequence Modeling and Attention">[Seq]</span> Attention and Transformers</td><td></td></tr>
    <tr><td class="date">Feb 18</td><th scope="row">11</th><td><span class="unit" title="Graph Neural Networks">[Graph]</span> Graph representations and message passing</td><td></td></tr>
    <tr><td class="date">Feb 23</td><th scope="row">12</th><td><span class="unit" title="Graph Neural Networks">[Graph]</span> Graph convolution and graph attention</td><td></td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="4" scope="rowgroup">III. Pretraining and Scaling</th></tr>
    <tr><td class="date">Feb 25</td><th scope="row">13</th><td><span class="unit" title="Pretraining and Data">[Pretrain]</span> Self-supervised pretraining</td><td></td></tr>
    <tr><td class="date">Mar 2</td><th scope="row">14</th><td><span class="unit" title="Pretraining and Data">[Pretrain]</span> Data quality and representation transfer</td><td></td></tr>
    <tr><td class="date">Mar 4</td><th scope="row">15</th><td><span class="unit" title="ML Systems and Scaling Laws">[Systems]</span> ML systems and training efficiency</td><td></td></tr>
    <tr><td class="date">Mar 9</td><th scope="row">16</th><td><span class="unit" title="ML Systems and Scaling Laws">[Systems]</span> Scaling laws and compute allocation</td><td></td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="4" scope="rowgroup">IV. Generative Modeling</th></tr>
    <tr><td class="date">Mar 11</td><th scope="row">17</th><td><span class="unit" title="Autoregressive and Latent-Variable Models">[GenAI]</span> Autoregressive modeling and sampling</td><td></td></tr>
    <tr><td colspan="2">Mar 15 to 19</td><td><em>Spring break. No classes, assigned work or deadlines.</em></td><td></td></tr>
    <tr><td class="date">Mar 23</td><th scope="row">18</th><td><span class="unit" title="Autoregressive and Latent-Variable Models">[GenAI]</span> Variational autoencoders and adversarial learning</td><td></td></tr>
    <tr><td class="date">Mar 25</td><th scope="row">19</th><td><span class="unit" title="Diffusion and Flow Matching">[Diffusion]</span> Denoising diffusion and score matching</td><td></td></tr>
    <tr><td class="date">Mar 30</td><th scope="row">20</th><td><span class="unit" title="Diffusion and Flow Matching">[Diffusion]</span> Flow matching and efficient generation</td><td></td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="4" scope="rowgroup">V. Adaptation and Inference</th></tr>
    <tr><td class="date">Apr 1</td><th scope="row">21</th><td><span class="unit" title="Fine-Tuning and Preference Learning">[Adapt]</span> Fine-tuning, LoRA and preference learning</td><td></td></tr>
    <tr><td class="date">Apr 6</td><th scope="row">22</th><td><span class="unit" title="Reinforcement Learning and Post-Training">[RL]</span> Reinforcement learning and policy gradients</td><td></td></tr>
    <tr><td class="date">Apr 8</td><th scope="row">23</th><td><span class="unit" title="Reinforcement Learning and Post-Training">[RL]</span> RL post-training, PPO and GRPO</td><td></td></tr>
    <tr><td class="date">Apr 13</td><th scope="row">24</th><td><span class="unit" title="Efficient Inference and Agentic Systems">[Inference]</span> Efficient inference and test-time compute</td><td></td></tr>
    <tr><td class="date">Apr 15</td><th scope="row">25</th><td><span class="unit" title="Efficient Inference and Agentic Systems">[Inference]</span> Retrieval, tool use and agentic systems</td><td></td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="4" scope="rowgroup">VI. Reliable AI</th></tr>
    <tr><td class="date">Apr 20</td><th scope="row">26</th><td><span class="unit" title="Evaluation, Uncertainty and Reliability">[ReliableAI]</span> Evaluation, calibration and distribution shift</td><td></td></tr>
    <tr><td class="date">Apr 22</td><th scope="row">27</th><td><span class="unit" title="Evaluation, Uncertainty and Reliability">[ReliableAI]</span> Conformal prediction and risk control</td><td></td></tr>
  </tbody>
  <tbody>
    <tr><td class="date">Apr 27</td><td></td><td>Final project presentations, session 1</td><td></td></tr>
    <tr><td class="date">Apr 29</td><td></td><td>Final project presentations, session 2</td><td></td></tr>
  </tbody>
</table>

The **online midterm quiz** is on Friday, Feb 26, outside class. There is no final exam.

## Assignment Materials

Submit homework in [Canvas](https://wsu.instructure.com/) by **11:59 PM PT** on the due date. All students complete HW1 to HW3 and Part A of HW4 to HW6. CPTS 534 students also complete Part B of HW4, HW5 and HW6.

<table class="cpts434-table cpts434-hw" aria-label="Spring 2027 homework and materials">
  <thead>
    <tr><th scope="col">HW</th><th scope="col" class="focus">Units and task</th><th scope="col">Opens</th><th scope="col">Due</th><th scope="col">Materials</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">HW1</th><td><strong>[ML] + [NN]</strong><br>Check a hand-coded gradient with autodiff. Compare a small network with a baseline and detect data leakage.</td><td class="date">Jan 14</td><td class="date">Feb 2</td><td></td></tr>
    <tr><th scope="row">HW2</th><td><strong>[Train] + [CNN]</strong><br>Compare convolutional and fully connected networks under a fixed budget. Use training curves to diagnose a failure.</td><td class="date">Jan 28</td><td class="date">Feb 16</td><td></td></tr>
    <tr><th scope="row">HW3</th><td><strong>[Seq]</strong><br>Compare a recurrent model with a Transformer. Check a causal mask and test what happens on longer sequences.</td><td class="date">Feb 9</td><td class="date">Mar 2</td><td></td></tr>
    <tr><th scope="row">HW4</th><td><strong>[Graph] + [Pretrain] + [Systems]</strong><br>Implement message passing. Compare a frozen graph encoder with fine-tuning. Measure accuracy and runtime.</td><td class="date">Feb 23</td><td class="date">Mar 23</td><td></td></tr>
    <tr><th scope="row">HW5</th><td><strong>[GenAI] + [Diffusion]</strong><br>Compare a variational autoencoder with a diffusion or flow model. Identify patterns each model misses.</td><td class="date">Mar 23</td><td class="date">Apr 6</td><td></td></tr>
    <tr><th scope="row">HW6</th><td><strong>[Adapt] + [RL] + [Inference]</strong><br>Start from a small supervised checkpoint. Compare a policy gradient update with further supervised training. Test majority voting at inference.</td><td class="date">Apr 1</td><td class="date">Apr 20</td><td></td></tr>
  </tbody>
</table>

**Course project**

Submit the proposal by Feb 14, the midterm report by Mar 14 and the final report by Apr 18. All three are due at 11:59 PM PT. Each CPTS 534 team presents once, on Apr 27 or Apr 29. Presentations are optional for CPTS 434.
