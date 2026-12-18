---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am currently an assistant professor at the Research Institute of Multiple Agents and Embodied Intelligence, Peng Cheng Laboratory. Before that, I received my PhD at Xi’an Jiaotong University in March 2023, advised by  <a href="https://gr.xjtu.edu.cn/en/web/zhujh">Prof. Jihua Zhu</a>. I was a postdoctoral researcher at <a href="https://mbzuai.ac.ae/">Mohamed bin Zayed University of Artificial Intelligence (MBZUAI)</a>, from 2023 to 2024, working with <a href="https://lemondan.github.io/">Prof. Xiaodan Liang</a>.  I was a Visiting Scholar at Monash University, from 2019 to 2021, working with <a href="https://www.xiaojun.ai/">Prof. Xiaojun Chang</a>.


My current research interests is Embodied AI. 
I did some works on 2D/3D Generation, Multimodal Large Language Model, Image Denoising and Point Set Registration.

## News
- **[12/2026]:** ProWorld is accepted to ICLR 2027.
- **[02/2026]:** One paper is accepted to CVPR 2026.
- **[07/2025]:** One paper is accepted to TNNLS 2025.
- **[09/2024]:** I have been appointed as an Assistant Professor at Peng Cheng Laboratory.
- **[09/2024]:** One paper is accepted to NeurIPS 2024.
- **[07/2024]:** One paper is accepted to ECCV 2024.
- **[12/2023]:** One paper is accepted to AAAI 2024.
- **[03/2023]:** I started my postdoc journey at MBZUAI.
- **[11/2022]:** One paper is accepted to AAAI2023.
- **[10/2022]:** One paper is accepted to TIP.



## Selected Publications

<style>
.selected-pubs .pubs-group + .pubs-group { margin-top: 1.75rem; }
.selected-pubs .pubs-group > h3 {
  margin: 0 0 .8rem; padding: 0 0 .4rem;
  border-bottom: 1px solid rgba(127,127,127,.28); font-size: 1.05em;
}
.selected-pubs .pubs-list { list-style: none; margin: 0; padding: 0; }
.selected-pubs .pubs-entry {
  display: grid; grid-template-columns: min(220px, 32%) minmax(0, 1fr);
  gap: 1rem; align-items: start; margin: 0; padding: .32rem 0;
}
.selected-pubs .pubs-entry + .pubs-entry { margin-top: .72rem; }
.selected-pubs .pubs-thumb { display: block; aspect-ratio: 1.68; }
.selected-pubs .pubs-thumb img {
  display: block; width: 100%; height: 100%; object-fit: contain; object-position: center top;
}
.selected-pubs .pubs-thumb .pubs-crop { object-fit: cover; object-position: left center; }
.selected-pubs .pubs-copy { min-width: 0; overflow-wrap: anywhere; }
.selected-pubs .pubs-title { margin: 0 0 .24rem; font-size: 1em; line-height: 1.3; }
.selected-pubs p { margin: 0; font-size: .86em; line-height: 1.45; }
.selected-pubs .pubs-meta { margin-top: .28rem; }
.selected-pubs .pubs-links a { display: inline-block; margin-left: .25rem; }
@media (max-width: 560px) {
  .selected-pubs .pubs-entry { grid-template-columns: minmax(0,1fr); gap: .5rem; }
  .selected-pubs .pubs-thumb { width: min(100%,220px); }
}
</style>

<div class="selected-pubs">
<section class="pubs-group" aria-labelledby="pub-group-1">
<h3 id="pub-group-1">World Models</h3>
<ul class="pubs-list" role="list">
<li class="pubs-entry">
<a class="pubs-thumb" href="https://zijunwa.github.io/prophy/"><img src="https://zijunwa.github.io/prophy/assets/images/framework.png" alt="ProPhy framework" loading="lazy"></a>
<div class="pubs-copy">
<h4 class="pubs-title">ProPhy: Progressive Physical Alignment for Dynamic World Simulation</h4>
<p class="pubs-authors">Zijun Wang, Panwen Hu, Jing Wang, Terry Jingchen Zhang, Yuhao Cheng, Long Chen, Yiqiang Yan, <strong>Zutao Jiang</strong>, Hanhui Li, Xiaodan Liang</p>
<p class="pubs-meta">CVPR 2026 (Oral) <span class="pubs-links"><a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_ProPhy_Progressive_Physical_Alignment_for_Dynamic_World_Simulation_CVPR_2026_paper.pdf">[Paper]</a> <a href="https://github.com/zijunwa/ProPhy">[Code]</a></span></p>
</div>
</li>
<li class="pubs-entry">
<a class="pubs-thumb" href="https://zijunwa.github.io/proworld/"><img class="pubs-crop" src="https://zijunwa.github.io/proworld/figures/framework_and_multiview.png" alt="ProWorld closed-loop architecture: multi-view video and robot state feed back into the policy" loading="lazy"></a>
<div class="pubs-copy">
<h4 class="pubs-title">ProWorld: Multi-View World Model with Proprioceptive Feedback for Closed-Loop Policy Evaluation</h4>
<p class="pubs-authors">Zijun Wang, Tianyi Yan, Haokun Lin, Panwen Hu, Bohang He, Siyu Ren, Xiaoyu Guo, Weijia Liufu, Shuoshuo Xue, Fengjiao Chen, Zipeng Ye, Xuezhi Cao, <strong>Zutao Jiang</strong>, Hanhui Li, Xiaodan Liang</p>
<p class="pubs-meta">Accepted at ICLR 2027 <span class="pubs-links"><a href="https://arxiv.org/abs/2610.15294">[Paper]</a> <a href="https://zijunwa.github.io/proworld/">[Project]</a></span></p>
</div>
</li>
</ul>
</section>
<section class="pubs-group" aria-labelledby="pub-group-2">
<h3 id="pub-group-2">Multimodal Large Language Model</h3>
<ul class="pubs-list" role="list">
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/pix2code.png" alt="Web2Code" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">Web2Code: A Large-scale Webpage-to-Code Dataset and Evaluation Framework for Multimodal LLMs</h4>
<p class="pubs-authors">Sukmin Yun, Haokun Lin, Rusiru Thushara, Mohammad Qazim Bhat, Yongxin Wang, <strong>Zutao Jiang</strong>, Mingkai Deng, Jinhong Wang, Tianhua Tao, Junbo Li, Haonan Li, Preslav Nakov, Timothy Baldwin, Zhengzhong Liu, Eric P. Xing, Xiaodan Liang, Zhiqiang Shen</p>
<p class="pubs-meta">NeurIPS 2024 <span class="pubs-links"><a href="https://github.com/MBZUAI-LLM/web2code">[Code]</a></span></p>
</div>
</li>
</ul>
</section>
<section class="pubs-group" aria-labelledby="pub-group-3">
<h3 id="pub-group-3">2D Generation</h3>
<ul class="pubs-list" role="list">
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/RealignDiff.png" alt="RealignDiff" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">RealignDiff: Boosting Text-to-Image Diffusion Model with Coarse-to-fine Semantic Re-alignment</h4>
<p class="pubs-authors"><strong>Zutao Jiang</strong>, Guian Fang, Jianhua Han, Guansong Lu, Hang Xu, Shengcai Liao, Xiaojun Chang, Xiaodan Liang</p>
<p class="pubs-meta">TNNLS 2025</p>
</div>
</li>
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/HumanRefiner.png" alt="HumanRefiner" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">HumanRefiner: Benchmarking Abnormal Human Generation and Refining with Coarse-to-fine Pose-Reversible Guidance</h4>
<p class="pubs-authors">Guian Fang, Wenbiao Yan, Yuanfan Guo, Jianhua Han, <strong>Zutao Jiang</strong>, Hang Xu, Shengcai Liao, Xiaodan Liang</p>
<p class="pubs-meta">ECCV 2024 <span class="pubs-links"><a href="https://github.com/Enderfga/HumanRefiner">[Code]</a></span></p>
</div>
</li>
</ul>
</section>
<section class="pubs-group" aria-labelledby="pub-group-4">
<h3 id="pub-group-4">3D Generation</h3>
<ul class="pubs-list" role="list">
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/PTUS.png" alt="PTUS" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">PTUS: Photo-Realistic Talking Upper-Body Synthesis via 3D-Aware Motion Decomposition Warping</h4>
<p class="pubs-authors">Luoyang Lin, <strong>Zutao Jiang</strong>, Xiaodan Liang, Liqian Ma, Michael C. Kampffmeyer, Xiaochun Cao</p>
<p class="pubs-meta">AAAI 2024</p>
</div>
</li>
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/3D-TOGO.png" alt="3D-TOGO" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">3D-TOGO: Towards Text-Guided Cross-Category 3D Object Generation</h4>
<p class="pubs-authors"><strong>Zutao Jiang</strong>, Guansong Lu, Xiaodan Liang, Jihua Zhu, Wei Zhang, Xiaojun Chang, Hang Xu</p>
<p class="pubs-meta">AAAI 2023</p>
</div>
</li>
</ul>
</section>
<section class="pubs-group" aria-labelledby="pub-group-5">
<h3 id="pub-group-5">Image Denoising</h3>
<ul class="pubs-list" role="list">
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/Dynamic.png" alt="Dynamic" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">Dynamic Slimmable Denoising Network</h4>
<p class="pubs-authors"><strong>Zutao Jiang</strong>, Changlin Li, Xiaojun Chang, Ling Chen, Jihua Zhu, Yi Yang</p>
<p class="pubs-meta">TIP 2023</p>
</div>
</li>
</ul>
</section>
<section class="pubs-group" aria-labelledby="pub-group-6">
<h3 id="pub-group-6">Point Set Registration</h3>
<ul class="pubs-list" role="list">
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/diff_grid_map.png" alt="diff_grid_map" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">Merging grid maps in Diverse Resolutions by the Context-based Descriptor</h4>
<p class="pubs-authors">Zhiyang Lin, Jihua Zhu, <strong>Zutao Jiang</strong>, Yujie Li, Yaochen Li, Zhongyu Li</p>
<p class="pubs-meta">ACM Transactions on Internet Technology 2021</p>
</div>
</li>
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/3D_Mapping.png" alt="3D_Mapping" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">3D mapping of outdoor environments by scan matching and motion averaging</h4>
<p class="pubs-authors"><strong>Zutao Jiang</strong>, Jihua Zhu, Zhiyang Lin, Zhongyu Li, Guo Rui</p>
<p class="pubs-meta">Neurocomputing 2020</p>
</div>
</li>
<li class="pubs-entry">
<div class="pubs-thumb"><img src="../images/K-means.png" alt="K-means" loading="lazy"></div>
<div class="pubs-copy">
<h4 class="pubs-title">Efficient registration of multi-view point sets by K-means clustering</h4>
<p class="pubs-authors">Jihua Zhu, <strong>Zutao Jiang</strong>, Georgios D Evangelidis, Changqing Zhang, Shanmin Pang, Zhongyu Li</p>
<p class="pubs-meta">Information Sciences 2019 <span class="pubs-links"><a href="https://github.com/robotzjh/KmeanReg">[Code]</a></span></p>
</div>
</li>
</ul>
</section>
</div>

## Experiences
<div style="display:flex; align-items:center;">
  <img src="../images/pengcheng.png" alt="Image" style="width:100px; margin-right:20px;">
  <div>
    <p>Research Intern, Peng Cheng Laboratory</p>
    <p>Oct. 2021 - Mar. 2023</p>
  </div>
</div>


## Selected Awards
<div style="display:flex; justify-content:space-between;">
  <p>First Prize of Shaanxi Higher Education Natural Science Award</p>
  <p style="text-align:right;">2024</p>
</div>

<div style="display:flex; justify-content:space-between;">
  <p>Second Prize of Science and Technology Award of Shaanxi Computer Society</p>
  <p style="text-align:right;">2023</p>
</div>

## Teaching
<div style="display:flex; justify-content:space-between;">
  <p>CV803: Advanced Techniques in Visual Object Recognition and Detection, MBZUAI (Teaching Assistant)</p>
  <p style="text-align:right;">2024</p>
</div>

## Reviewer

<div style="display:flex; justify-content:space-between;">
  <ul style="list-style-type: none; padding-left: 0;">
    <li style="margin-bottom: 10px;"><strong>CVPR 2023-2025</strong></li>
    <li style="margin-bottom: 10px;"><strong>NeurIPS 2023-2025</strong></li>
    <li style="margin-bottom: 10px;"><strong>ECCV 2024-2025</strong></li>
    <li style="margin-bottom: 10px;"><strong>ICLR 2023-2025</strong></li>
    <li style="margin-bottom: 10px;"><strong>ICML 2023-2025</strong></li>
    <li style="margin-bottom: 10px;"><strong>ACM MM 2024-2025</strong></li>
    <li style="margin-bottom: 10px;"><strong>IEEE Transactions on Neural Networks and Learning Systems</strong> (TNNLS)</li>
    <li style="margin-bottom: 10px;"><strong>IEEE Transactions on Circuits and Systems for Video Technology</strong>(TCSVT)</li>
    <li style="margin-bottom: 10px;"><strong>IEEE Transactions on Cybernetics</strong> (TCYB)</li>
    <li style="margin-bottom: 10px;"><strong>IEEE Transactions on Systems, Man, and Cybernetics</strong></li>
    <li style="margin-bottom: 10px;"><strong>ACM Transactions on Multimedia Computing, Communications, and Applications</strong></li>
    <li style="margin-bottom: 10px;"><strong>Neural Networks</strong> </li>
    <li style="margin-bottom: 10px;"><strong>Knowledge-Based Systems</strong> (KBS)</li>
  </ul>
</div>

