<p align="center">
  <img width="100%" src="./assets/banner.svg" alt="Subuktageen Ahmed Farooqi · Fullstack AI Engineer · Computer vision, CAD/CAE and robotics" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/subuktageenfarooqi/"><img src="https://img.shields.io/badge/LinkedIn-2b221b?style=for-the-badge&amp;logo=linkedin&amp;logoColor=d9c3a0" alt="LinkedIn" /></a>
  <a href="mailto:subuk657@gmail.com"><img src="https://img.shields.io/badge/Email-2b221b?style=for-the-badge&amp;logo=gmail&amp;logoColor=d9c3a0" alt="Email" /></a>
  <a href="#user-content-tech-stack"><img src="https://img.shields.io/badge/Tech%20stack-2b221b?style=for-the-badge" alt="Tech stack" /></a>
  <a href="#user-content-featured-projects"><img src="https://img.shields.io/badge/Featured%20projects-2b221b?style=for-the-badge" alt="Featured projects" /></a>
  <a href="#user-content-github-activity"><img src="https://img.shields.io/badge/Activity-2b221b?style=for-the-badge&amp;logo=github&amp;logoColor=d9c3a0" alt="GitHub activity" /></a>
</p>

I’m a **Fullstack AI Engineer** with a background in computer engineering, currently pursuing an MS in Mechanical Engineering at NUST. I build computer vision applications and engineering tools, from searching camera footage by event to generating parametric CAD and validating it with a structural solver.

## Tech stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg" />
  <img width="100%" src="./assets/stack-light.svg" alt="Languages (Python, TypeScript, JavaScript, C++, PHP, SQL). Machine learning &amp; vision (PyTorch, TensorFlow, Keras, scikit-learn, Hugging Face, OpenCV, YOLO, NumPy). Web &amp; streaming (FastAPI, Next.js, React, WordPress, WooCommerce, Three.js, MediaMTX, WebRTC). CAD &amp; structural analysis (CadQuery, FreeCAD, Gmsh, CalculiX). Robotics &amp; simulation (PyBullet, URDF, ROS 2, Evolutionary search). Data &amp; deployment (SQLite, PostgreSQL, Git, Docker, Podman, Modal)." />
</picture>

## Featured projects

### MemTracker

MemTracker makes camera feeds searchable by event. A Next.js dashboard handles camera setup, monitoring, event logs, and chat. MediaMTX bridges RTSP streams to WebRTC for browser playback, while a background FastAPI worker processes frames with OpenCV and YOLO. An event engine tracks how objects move between people and records pickups, handoffs, and objects left unattended as timestamped events in SQLite.

The chat assistant answers from those records and cites the relevant camera and time. In the local demo, asking “When was a bag abandoned?” returns a citation at **00:02:08** that opens the monitoring view with the event evidence. I also tested the event engine against deterministic detection sequences to check the event logic independently of detector accuracy.

### Agentic CAE

Agentic CAE takes a plain-language mechanical design request through to parametric CAD and a finite-element report. A local retrieval step draws on engineering references to help refine the brief. CadQuery generates the model, headless FreeCAD checks the geometry, Gmsh builds the mesh, and CalculiX runs a linear static solve. A Streamlit report brings the geometry, displacement, and reaction-force checks together.

I worked on the core architecture, containerized CAD workers, SQLite workflow state, and local retrieval for the hackathon team. In our cantilever benchmark, the solver predicted **0.09965 mm** of tip displacement against an analytical **0.10000 mm**, a difference of **0.35%**.

### UAV Simulation Lab

The UAV Simulation Lab tests how a simulated drone navigates around obstacles and maintains a safe observation distance with intermittent sensor readings. A Kalman filter estimates motion through simulated detection dropouts, a state machine handles reacquisition, and A* plans routes around obstacles. In the reference run, the estimator recorded **0.482 m RMSE**. The browser console pairs synchronized 2D and 3D replay with telemetry so you can inspect what happened over time.

I separated the simulation from the vision workload. Repeatable scenarios run on CPU, while the perception workspace can run YOLO on images and video using a GPU worker. The console lets you inspect simulation results alongside model evaluation artifacts when labeled results are available.

[Explore the simulation source](https://github.com/Subuktageen-Farooqi/gps-denied-uav-autonomy-lab)

### UGV EvoSim

UGV EvoSim is a PyBullet testbed for exploring how robot body design and locomotion affect multi-terrain traversal. The simulator assembles reusable locomotion modules into URDF robot models from genomes. It runs each candidate across simulated terrain conditions and measures how far it travels, how stable it stays, and whether it completes the course.

An evolutionary loop uses selection, crossover, and mutation to explore new designs. The simulator records fitness in a CSV leaderboard so I can compare candidates across terrain conditions and generations. The aim is to find designs worth prototyping by seeing which configurations transfer across terrain and where they struggle.

I’m preparing browser demos for the projects on **GitHub Pages**, with **Modal** hosting the APIs and running compute on demand.

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph-two.vercel.app/graph?username=Subuktageen-Farooqi&amp;bg_color=00000000&amp;color=a68b64&amp;title_color=e6d9c2&amp;line=d9c3a0&amp;point=e6d9c2&amp;area=true&amp;area_color=6b5644&amp;hide_border=true" />
    <img width="100%" src="https://github-readme-activity-graph-two.vercel.app/graph?username=Subuktageen-Farooqi&amp;bg_color=00000000&amp;color=8a6a45&amp;title_color=2b221b&amp;line=5c4632&amp;point=2b221b&amp;area=true&amp;area_color=bf9f73&amp;hide_border=true" alt="Recent GitHub contribution activity" />
  </picture>
</p>
