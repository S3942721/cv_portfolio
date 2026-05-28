# Samuel Griffiths - Portfolio Draft

This document is a working draft for a future portfolio website. It is intentionally more detailed than the CV and is written to capture project context, technical decisions, and direct areas of ownership.

## Positioning

I am a robotics-focused engineer whose strongest contribution area is programming. Most of my work sits at the intersection of robotics software, distributed systems, perception, and human-robot interaction, with supporting mechanical and electrical skills that let me work effectively across complete robotic systems when a project needs it.

The projects below are ordered to match how I want to be presented professionally:

- HRI and interactive robot systems
- competition robotics and multi-robot software
- autonomous robotics and perception
- mechatronics and embedded systems breadth

## Haku on SoftBank Pepper

**Role:** Casual Researcher, RMIT STEM Centre for Digital Innovation  
**Dates:** Oct 2024 to Nov 2024, then Aug 2025 to Nov 2025  
**Context:** Grant-funded work through the City North Social Innovation Precinct

Haku is an interactive SoftBank Pepper robot system built for public-facing events, demonstrations, and human-robot interaction research. The core challenge was to make an older robot platform feel responsive, expressive, and useful in real settings while keeping as much computation local as possible.

### What I owned

- Led development of the overall system in a small rotating team, taking primary responsibility for architecture, integration, and end-to-end behavior.
- Designed the distributed control stack spanning the robot handler, local web controller, offline LLM service, and speech processing pipeline.
- Implemented the conversational pipeline linking STT/VAD/ASR, LLM inference, and robot-side action execution.
- Built the behavior orchestration layer that let language output trigger curated Pepper animations and behaviors alongside spoken responses.
- Optimized the system around the constraints of an aging SoftBank Pepper platform by pushing heavier compute onto a local workstation while keeping the robot responsive.

### Technical highlights

- Offline and local-first AI stack using an on-prem LLM, local speech pipeline, and robot-side control modules rather than cloud dependence.
- Event-driven robot control architecture coordinating robot speech, gestures, awareness, tablet interactions, and external web control.
- Dynamic action augmentation so the robot could speak and perform context-appropriate behaviors in sync rather than just reading out plain text responses.
- Low-latency design that kept most responses under 200 ms despite the hardware limitations of the platform.
- Reusable deployment structure that supported both event scripting and more open-ended conversational interaction.

### Why it mattered

- Deployed at official RMIT and City North events where the robot acted as a highly interactive public-facing system rather than a lab-only prototype.
- Used in student-facing engagement activities, including work around the viability of robots talking with children about future careers and interests.
- Engaged with thousands of members of the public across multiple deployments.
- Demonstrated that a socially interactive robot can feel significantly more alive when speech and behavior are generated together instead of as separate systems.

### Stack

Python, NAOqi, local LLM tooling, streaming speech processing, web control infrastructure, distributed robotics software, behavior orchestration, Linux, Docker

## RMIT RedbackBots

**Role:** Co-Lead and Robotics Software Contributor  
**Dates:** Jun 2023 to Present

RedbackBots is the most significant long-running robotics software effort I have contributed to. It combines competition pressure, real robot constraints, teamwork, leadership, and a codebase that spans perception, communication, strategy, deployment, and platform support.

### What I contributed

- Led a redesign of the inter-robot event communication pipeline into a custom, dynamically populated compressed event packet system.
- Reduced communication bandwidth usage to under 2% of the previous design while preserving the functional behavior expected by the team.
- Worked on the broader codebase transition toward multi-architecture and multi-robot support as the team moved beyond legacy NAO-only assumptions and toward Booster ROS 2 based infrastructure.
- Contributed across soccer strategy, vision/perception, and broader team software development where needed.
- Continued maintenance and support of Booster robots used in development and competition.

### Competition and technical outcomes

- **RoboCup Bordeaux 2023:** Contributed to RMIT's first RoboCup appearance in 26 years, helping the team place 5th.
- **RoboCup Eindhoven 2024:** Part of the campaign that placed 3rd in Division 2 of the Challenge League.
- **RoboCup Salvador 2025:** Helped deliver 1st place in the Open Research Challenge, the Innovation Award for GameSight, and 3rd place finishes in two technical challenges.
- Worked in a high-pressure environment where software had to survive long days, limited debugging time, and live match conditions.

### Leadership and research

- Co-lead within the team while still contributing directly to technical work.
- Co-authored the RoboCup Symposium paper **GameSight: Augmented Reality Visualisation for the RoboCup Soccer SPL**.
- Served on the RoboCup Standard Platform League Organising Committee from Jul 2024 to Jul 2025.
- Serving on the Humanoid Soccer League Technical Committee from Jul 2025 onward, helping define the merged league structure and ruleset for RoboCup 2026.

### Why it mattered

- RedbackBots shaped how I think about robotics software under real operational constraints: unreliable networking, live robot hardware, tight iteration loops, and team-scale code ownership.
- It also gave me experience balancing deep technical work with leadership, competition logistics, research outputs, and community contribution.

### Stack

C++, Python, ROS 2, Linux, Docker, multi-robot communication, perception, calibration and kinematics context, competition robotics infrastructure

## Bandit-Guard

**Role:** Capstone team member with primary contribution in 3D reconstruction, perception, and SLAM-related work  
**Platform:** PAL Robotics TIAGo  
**Context:** Autonomous indoor security monitoring

Bandit-Guard was built around a clear robotics problem: autonomously map indoor spaces, revisit them, and flag suspicious changes such as missing or moved objects. The project combined robot navigation, mapping, 3D scene capture, perception, and external compute.

### What I focused on

- Real-time Gaussian Splatting and 3D reconstruction workflow.
- Perception and change-detection related work.
- SLAM-related integration and supporting the end-to-end autonomy pipeline.
- Ongoing support and maintenance of the TIAGo platform used for experimentation and demonstrations.

### Technical highlights

- Combined LIDAR and RGB-D sensing on TIAGo for navigation and environmental capture.
- Used ROS-based control with a high-performance post-processing workstation equipped with an NVIDIA 4090 for 3D environment generation and dashboard hosting.
- Built a system intended to provide live situational awareness to staff through mapped environments and detected scene changes.

### Outcomes

- Formal testing reported 97% autonomous coverage.
- Obstacle avoidance performance was reported as strong on both static and dynamic obstacles.
- The project demonstrated a realistic robotics stack spanning navigation, mapping, sensing, 3D reconstruction, and operator-facing outputs.

### Stack

ROS, TIAGo, LIDAR, RGB-D sensing, SLAM, Gaussian Splatting, computer vision, NVIDIA GPU compute, Linux

## SwitchLINQ / Powercor Project

**Role:** Student Team Lead  
**Status:** Ongoing industry-facing mechatronics project

This project focuses on an autonomous switchgear racking mechanism intended to reduce human exposure to a hazardous maintenance task. The work is strongly mechatronic, but still software-connected through ROS 2, visual servoing, and system integration.

### What I own

- Student team leadership and coordination.
- Most of the mechanical design for the autonomous racking mechanism.
- Design iteration across the motor-to-gearbox interface, actuation layout, and mechanical integration constraints.

### Technical highlights

- System designed around visual servoing, compliant actuation, and safe workflow for high-risk electrical maintenance contexts.
- End-effector architecture targeting 60 Nm torque delivery.
- RS485 based motor control at 4 Mbps with ROS 2 capable compute requirements.
- Strong design emphasis on operator trust, repeatable alignment, and safe recovery behavior.

### Why it matters

- This is one of the clearest examples of me balancing mechanical design, systems integration, and practical engineering constraints in a real application domain.
- It also complements my software-heavy work by showing that I can contribute meaningfully when robotics becomes strongly hardware-constrained.

## CAPtion

**Role:** Team contributor  
**Context:** Wearable speech-to-text assistive device

CAPtion was a broader embedded/mechatronic systems project focused on accessibility. It is not the main story of my portfolio, but it is valuable supporting evidence that I can work across electronics, embedded systems, and product-level integration.

### Key elements

- Signal conditioning and microphone pipeline considerations.
- Embedded systems and PCB-related design work.
- Bluetooth and mobile integration.
- Design-for-manufacture considerations and practical product thinking.

### Why it matters

- CAPtion reinforces that while programming is my strongest area, I can still contribute across the mechanical and electrical layers of a product when needed.

## Ongoing Platform Support and Public Robotics Engagement

Alongside project work, I have ongoing experience maintaining and presenting complex technical systems for live audiences.

- Undergraduate Robotics Researcher in RMIT's VX Lab since Nov 2023.
- Continued maintenance and support of the NOVA simulator, PAL Robotics TIAGo, robotics hardware, networking, and event infrastructure.
- Frequent public-facing demonstrations for schools, university events, science outreach, and hospital visits.
- Experience translating complex robotics systems into tangible and engaging demonstrations for non-technical audiences.

This matters because public robotics work forces a different standard of robustness. A robot that is acceptable in a lab can still fail badly in front of visitors, students, or external stakeholders if the surrounding system is not designed and supported properly.

## Publications and Selected Outputs

- **GameSight: Augmented Reality Visualisation for the RoboCup Soccer SPL** - Co-author, RoboCup Symposium, Aug 2025.
- **RedbackBots Qualification Report RoboCup Soccer SPL, 2023** - Team Description Paper.
- **RedbackBots Qualification Report RoboCup Soccer SPL, 2024** - Team Description Paper.
- **RedbackBots Qualification Report RoboCup Soccer SPL, 2025** - Team Description Paper.

## Closing Positioning

The through-line across these projects is robotics software ownership. Even when I work on mechanical or electrical problems, I tend to contribute best where system behavior, integration complexity, autonomy, interaction, or runtime reliability become the main challenge.

That is the kind of work I want to keep doing: building robots that interact well, perform reliably, and solve real problems in the world.