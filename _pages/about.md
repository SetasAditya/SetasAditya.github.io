---
layout: research-home
permalink: /
redirect_from:
  - /about/
  - /about.html
---

<section class="hero" id="about-me">
<div>
<p class="role">Computer Science Ph.D. student · UT Austin</p>
<h1>Aditya Sai<br>Ellendula</h1>
<p class="lead">I study how robots can carry out everyday requests in the spaces people already use.</p>
<p>At UT Austin, I work with <a href="https://www.joydeepb.com/">Joydeep Biswas</a>, <a href="https://www.cs.utexas.edu/~pstone/">Peter Stone</a>, and <a href="https://oden.utexas.edu/people/directory/chandrajit--bajaj/">Chandrajit Bajaj</a>. My research brings navigation and manipulation together on wheeled robots and humanoids. I’m especially interested in how a robot decides where to stand, how to reach, and how to adapt a skill when someone asks for a different approach.</p>
<div class="links"><a href="mailto:adityase@utexas.edu">Email</a><a href="https://scholar.google.com/citations?user=rPH5C1wAAAAJ&amp;hl=en">Google Scholar</a><a href="https://github.com/SetasAditya">GitHub</a><a href="https://amrl.cs.utexas.edu/">AMRL</a></div>
</div>
<figure class="portrait"><img src="/assets/research/aditya-t2.jpg" alt="Aditya and the Booster T2 humanoid posing with matching bent arms in the lab"><figcaption>With the Booster T2 in the lab.</figcaption></figure>
</section>

<section class="section" id="research">
<h2>Selected research</h2>
<article class="project" id="humanoid">
<figure><a href="/assets/research/floor-transfer.jpg"><img src="/assets/research/floor-transfer.jpg" alt="Three simulated humanoid poses show a floor pickup and placement" loading="lazy"></a><figcaption>Whole-body floor transfer · simulation</figcaption></figure>
<div><p class="meta">Task and motion planning · RSS 2027 submission</p><h3>Where should a humanoid step to manipulate an object?</h3>
<p>A stance that works for picking up an object can leave the robot unable to place it. In <em>Humanoid Task and Motion Planning with Integrated Footstep Planning</em>, we study how to choose footsteps and manipulation actions together, including steps taken while carrying an object.</p>
<div class="links"><a href="/assets/research/t2-transfer.mp4">Watch the simulated transfer</a></div></div>
</article>
<article class="project" id="cobot">
<figure><a href="/assets/research/cobot.jpg"><img src="/assets/research/cobot.jpg" alt="Physical CoBot with its Kinova arm beside a table in the lab" loading="lazy"></a><figcaption>CoBot in the lab · hardware demonstration</figcaption></figure>
<div><p class="meta">Mobile manipulation</p><h3>Taking a task across the room</h3>
<p>I work on coordinating CoBot’s mobile base and arm. In a simulated apartment, CoBot picks up a mustard bottle, carries it across the room, and places it at a target. I also contributed the fixed-base Kinova Gen3 and Robotiq gripper integration to NVIDIA RoboLab.</p>
<div class="links"><a href="/assets/research/cobot-demo.gif">View the hardware demo sequence</a><a href="https://github.com/NVlabs/RoboLab/pull/23">RoboLab contribution</a></div></div>
</article>
<article class="project" id="stream">
<figure><a href="/assets/research/stream-overview.jpg"><img src="/assets/research/stream-overview.jpg" alt="STREAM overview showing training on human trajectories, crowd simulation, and planned robot evaluations" loading="lazy"></a><figcaption>STREAM training and evaluation · Figure 1 from the draft</figcaption></figure>
<div><p class="meta">Social navigation · RSS 2027 submission</p><h3>STREAM: Learning Reactive Multi-Agent Pedestrian Motion Models for Social Navigation</h3>
<p>Can a robot learn to navigate a crowd from recordings of people walking among one another? We train a graph-based model to predict how pedestrians move together. In simulation, each pedestrian updates their motion as the robot moves. We study whether navigation policies trained in these reactive crowds transfer to new settings.</p>
<div class="links"><a href="/assets/research/stream-overview.jpg">View the model overview</a></div></div>
</article>
<article class="project" id="grl-snam">
<figure><a href="https://cvc-lab.github.io/projects/grl-snam/"><img src="https://cvc-lab.github.io/static/982f55a1370c86115c2bd19d1bd08aae/9b204/hero.png" alt="GRL-SNAM trajectory through a cluttered environment" loading="lazy"></a><figcaption>Deformable robot trajectory · GRL-SNAM</figcaption></figure>
<div><p class="meta">ICLR 2026</p><h3>How much of a room does a robot need to map?</h3>
<p>In GRL-SNAM, a deformable robot learns an energy landscape from local observations. It uses that landscape to steer, decide where to sense, and change shape to squeeze through narrow passages.</p>
<div class="links"><a href="https://openreview.net/forum?id=KcC5mwfGf0">Paper</a><a href="https://cvc-lab.github.io/projects/grl-snam/">Project</a><a href="https://github.com/CVC-Lab/GRL-SNAM">Code</a></div></div>
</article>
<article class="project" id="expertmuon">
<div><p class="meta">Language model optimization · ICLR 2027 submission</p><h3>ExpertMuon-Compass</h3></div>
<div><p>In a mixture-of-experts language model, each expert sees a different stream of tokens. Should every expert take the same size training step? Compass adjusts each expert’s step size according to how closely its proposed update aligns with its current gradient. It preserves Muon’s update direction. We found the adjustment especially helpful when the training data shifted, for example when languages arrived in separate blocks.</p>
<div class="links"><a href="https://arxiv.org/abs/2610.04140">Preprint</a><a href="https://openreview.net/forum?id=TZhaKP3ihm">OpenReview</a></div></div>
</article>
</section>

<section class="section" id="-news">
<h2>News</h2>
<ul class="news">
<li><time datetime="2026-12">Dec 2026</time><span>We submitted two papers to Robotics: Science and Systems (RSS 2027), one on <a href="#humanoid">humanoid task and motion planning with integrated footsteps</a> and one on <a href="#stream">reactive pedestrian motion modeling for social navigation</a>.</span></li>
<li><time datetime="2026-09">Sep 2026</time><span>We submitted <a href="#expertmuon">ExpertMuon-Compass</a>, our work on choosing step sizes for individual experts in mixture-of-experts training, to ICLR 2027.</span></li>
<li><time datetime="2026-08">Aug 2026</time><span>I started my Ph.D. in Computer Science at UT Austin.</span></li>
<li><time datetime="2026-05">May 2026</time><span>I completed my M.S. in Computer Science at UT Austin.</span></li>
<li><time datetime="2026">2026</time><span>Our paper <a href="#grl-snam">GRL-SNAM</a> was published at ICLR.</span></li>
<li><time datetime="2025-05">May 2025</time><span>Our work on dynamic metric space data maintenance was accepted to ECML PKDD.</span></li>
</ul></section>

<section class="section" id="-publications">
<h2>Publications &amp; preprints</h2>
<ul class="pubs">
<li><a href="https://arxiv.org/abs/2610.04140">ExpertMuon-Compass: Alignment-Guided Step Sizes for Mixture-of-Experts Training</a><small>Omatharv Bharat Vaidya, Ashwin Vinod, Pedram Akbarian, Aditya Sai Ellendula, Connor Thomas Jerzak, Nhat Ho · Preprint, 2026 · Submitted to ICLR 2027</small></li>
<li><a href="https://openreview.net/forum?id=KcC5mwfGf0">GRL-SNAM: Geometric Reinforcement Learning with Differential Hamiltonians for Navigation and Mapping in Unknown Environments</a><small>Aditya Sai Ellendula, Yi Wang, Minh Nguyen, Chandrajit Bajaj · ICLR 2026</small></li>
<li><a href="https://arxiv.org/abs/2504.18003">Self-Balancing, Memory Efficient, Dynamic Metric Space Data Maintenance, for Rapid Multi-Kernel Estimation</a><small>Aditya S Ellendula, Chandrajit Bajaj · ECML PKDD 2025</small></li>
<li><a href="https://arxiv.org/abs/2503.18668">Geometric Preference Elicitation for Minimax Regret Optimization in Uncertainty Matroids</a><small>Aditya S Ellendula, A K Pujari, V Kumar, V R Kagita</small></li>
<li><a href="https://arxiv.org/abs/2411.16995">Curvature Informed Furthest Point Sampling</a><small>S Bhardwaj, A Vinod, S Bhattacharya, A Koganti, Aditya S Ellendula, B Reddy</small></li>
<li><a href="https://ieeexplore.ieee.org/abstract/document/10704171">Neural Architecture Search Applied to Autoencoders Trained on Noisy Industrial Data: Single and Multi-objective Investigations</a><small>Aditya S Ellendula, A Anand, A K Bhattacharya</small></li>
<li><a href="https://arxiv.org/abs/2311.15028">Mathematical Modelling and a Numerical Solution for High Precision Satellite Ephemeris Determination</a><small>A Gundakaram, A Sangala, Aditya S Ellendula, P Kansal, L Lakshitaa, … · International Conference and Exhibition on Satellite and Space Missions, 2023</small></li>
</ul></section>

<section class="section" id="-educations">
<h2>Background</h2>
<p>I earned my M.S. in Computer Science at UT Austin in 2026 and my B.Tech in Computer Science and Engineering at Mahindra University in 2024.</p>
<details id="-internships"><summary>Earlier experience and honors</summary>
<p>Before my Ph.D., I did research at UT Austin and held positions at the Indian Statistical Institute, Hewlett Packard Enterprise, the National University of Singapore, and the Indian Space Research Organisation.</p>
<p id="-honors-and-awards">At Mahindra University, I received an academic excellence scholarship for three consecutive years. I also served as an NVIDIA NLP Student Ambassador and worked on the vision team for our Singapore AUV Challenge entry.</p>
</details></section>
