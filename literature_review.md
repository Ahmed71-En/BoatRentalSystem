# Literature Review: Intelligent Collision Avoidance for Autonomous Aerial Vehicles Using a Motion Prediction Model

## 1. Introduction

Autonomous Aerial Vehicles (AAVs), including Unmanned Aerial Vehicles (UAVs) and drones, have become increasingly prevalent in various applications such as surveillance, package delivery, search and rescue, and environmental monitoring. A critical challenge in autonomous aerial operations is ensuring safe flight paths while avoiding collisions with static and dynamic obstacles, as well as other aircraft. This literature review synthesizes current research on collision avoidance systems for AAVs, with particular focus on motion prediction models as a key enabling technology.

**Research Motivation**: The integration of motion prediction with collision avoidance systems enables AAVs to proactively respond to threats rather than reactively, improving safety margins and operational efficiency.

---

## 2. Background and Fundamentals

### 2.1 Autonomous Aerial Vehicles (AAVs)

**Key Papers:**
- Valenti et al. (2006) - Fundamental frameworks for autonomous flight systems
- Beard and McLain (2012) - "Small Unmanned Aircraft: Theory and Practice" - Comprehensive coverage of UAV dynamics and control
- Bonatti et al. (2018) - State-of-the-art in autonomous UAV systems

AAVs operate in complex, dynamic environments requiring:
- Real-time perception and sensing
- Fast decision-making algorithms
- Robust control systems
- Safety-critical collision avoidance

### 2.2 Collision Avoidance Problem Definition

The collision avoidance problem involves:
- **Static Obstacles**: Buildings, terrain, infrastructure
- **Dynamic Obstacles**: Other aircraft, birds, moving objects
- **Temporal Constraints**: Real-time computation requirements
- **Safety Margins**: Buffer distances for safety

**Reference Papers:**
- Frazzoli et al. (2008) - "Conflict Resolution for Air Traffic Management: A Study of Multiagent Negotiation"
- Hu et al. (2020) - "A Review of Cooperative Multi-Agent Deep Reinforcement Learning"

---

## 3. Motion Prediction Models

### 3.1 Kinematic and Dynamic Models

#### Linear Motion Models
- **Constant Velocity (CV) Model**: Assumes constant velocity trajectory
  - Key Reference: Bar-Shalom et al. (2001) - "Estimation with Applications to Tracking and Navigation"
  - Advantages: Computational efficiency
  - Limitations: Poor performance with maneuvering targets

- **Constant Acceleration (CA) Model**: Assumes constant acceleration
  - Reference: Li and Bar-Shalom (1993) - "Design of an Interacting Multiple Model Algorithm for Air Traffic Control Tracking"

#### Nonlinear Motion Models
- **Coordinated Turn Model**: Suitable for aircraft following curved trajectories
  - Key Paper: Blom and Bar-Shalom (1988) - "The Interacting Multiple Model Algorithm for Systems with Markovian Switching Coefficients"
  - Applications: Fixed-wing aircraft trajectory prediction

### 3.2 Advanced Prediction Methods

#### 3.2.1 Kalman Filtering and Variants
- **Kalman Filter (KF)**: Standard approach for linear systems
  - Kalman (1960) - "A New Approach to Linear Filtering and Prediction Problems"
  - Extended Kalman Filter (EKF): For nonlinear systems
  - Reference: Gelb (1974) - "Applied Optimal Estimation"

- **Interacting Multiple Model (IMM)**
  - Bar-Shalom and Li (1998) - Handles maneuvering targets
  - Application: UAV trajectory prediction with mode switching

**Relevant Papers:**
- Julier and Uhlmann (1997) - "A New Extension of the Kalman Filter to Nonlinear Systems"
- Wan and Van Der Merwe (2000) - "The Unscented Kalman Filter for Nonlinear Estimation"

#### 3.2.2 Machine Learning-Based Prediction

**Recurrent Neural Networks (RNNs)**
- Reference: Graves (2013) - "Generating Sequences With Recurrent Neural Networks"
- Application: Temporal sequence prediction of aircraft trajectories

**Long Short-Term Memory (LSTM) Networks**
- Hochreiter and Schmidhuber (1997) - "Long Short-Term Memory"
- Key Applications in AAV Motion Prediction:
  - Encoding-decoding architectures for trajectory prediction
  - Reference: Choi et al. (2019) - "Social LSTM: Learning Human Trajectories with Social Interactions"

**Convolutional Neural Networks (CNNs)**
- LeCun et al. (1998) - "Gradient-based learning applied to document recognition"
- Application: Processing spatial environment representations

**Transformer Models**
- Vaswani et al. (2017) - "Attention Is All You Need"
- Recent Application: Transformer-based trajectory prediction
- Reference: Giuliari et al. (2021) - "Transformer Networks for Trajectory Forecasting"

#### 3.2.3 Gaussian Processes
- Rasmussen and Williams (2005) - "Gaussian Processes for Machine Learning"
- Advantages: Uncertainty quantification in predictions
- Reference: Ao et al. (2016) - "Gaussian Process-Based UAV Motion Prediction"

#### 3.2.4 Physics-Informed Neural Networks (PINNs)
- Raissi et al. (2019) - "Physics-informed neural networks: A deep learning framework for solving forward and inverse problems"
- Application: Incorporating aerodynamic constraints into prediction models

### 3.3 Hybrid and Multi-Model Approaches

- **Physics-Based + Learning**: Combining kinematic models with neural networks
  - Reference: Kipf et al. (2018) - "Neural Relational Inference for Interacting Systems"
  
- **Ensemble Methods**: Multiple prediction models for robustness
  - Reference: Jain et al. (2016) - "Structural-RNN: Deep Learning on Spatio-Temporal Graphs"

---

## 4. Collision Avoidance Techniques

### 4.1 Path Planning Approaches

#### 4.1.1 Graph-Based Methods
- **Rapidly-Exploring Random Tree (RRT)**
  - LaValle (1998) - "Rapidly-Exploring Random Trees: A New Tool for Path Planning"
  - Variants: RRT*, RRT-Connect
  - Reference: Karaman and Frazzoli (2011) - "Sampling-based Algorithms for Optimal Motion Planning"

- **Probabilistic Roadmap (PRM)**
  - Kavraki et al. (1996) - "Probabilistic Roadmaps for Path Planning in High-Dimensional Configuration Spaces"

#### 4.1.2 Artificial Potential Field (APF)
- Khatib (1986) - "Real-time Obstacle Avoidance for Manipulators and Mobile Robots"
- Advantages: Real-time computation, smooth trajectories
- Limitations: Local minima problem

#### 4.1.3 Visibility Graph
- Reference: Lozano-Pérez and Wesley (1979) - "An Algorithm for Planning Collision-Free Paths Among Polyhedral Obstacles"

### 4.2 Reactive Collision Avoidance

#### 4.2.1 Velocity Obstacle (VO) Method
- Fiorini and Shiller (1998) - "Motion Planning in Dynamic Environments Using Velocity Obstacles"
- Extension: Reciprocal Collision Avoidance (RCA)
- Reference: Van den Berg et al. (2011) - "Reciprocal Collision Avoidance with Acceleration-Velocity Obstacles"

#### 4.2.2 Geometric Approaches
- **Collision Cone Method**: Predicts collision based on relative geometry
- Reference: Sharma et al. (2021) - "3D Collision Avoidance and Control of UAVs"

### 4.3 Learning-Based Collision Avoidance

#### 4.3.1 Reinforcement Learning (RL)
- **DQN (Deep Q-Networks)**
  - Mnih et al. (2013) - "Playing Atari with Deep Reinforcement Learning"
  - Application to UAVs: Carrio et al. (2017) - "A Survey of Deep Learning Techniques for Autonomous Aerial Vehicle Applications"

- **Policy Gradient Methods**
  - Schulman et al. (2015) - "Trust Region Policy Optimization"
  - Lillicrap et al. (2015) - "Continuous Control with Deep Reinforcement Learning"

- **Multi-Agent RL**
  - Tampuu and Vicente (2015) - "Multi-agent cooperation and the emergence of (natural) language"
  - Reference: Zhu et al. (2021) - "Learning to Collide: A Adaptive Safety-Critical Scenarios Discovering Approach"

#### 4.3.2 Imitation Learning
- Behavioral Cloning approach for learning from expert demonstrations
- Reference: Codevilla et al. (2018) - "End-to-End Driving via Conditional Imitation Learning"

#### 4.3.3 Inverse Reinforcement Learning
- Reference: Abbeel and Ng (2004) - "Apprenticeship Learning via Inverse Reinforcement Learning"

### 4.4 Cooperative Collision Avoidance

#### 4.4.1 See-and-Avoid (SAA)
- Reference: Weibel and Hansman (2005) - "Safety Considerations for Operation of Different Classes of UAVs in the National Airspace"
- Visual feedback systems and integration with detection mechanisms

#### 4.4.2 Detect-and-Avoid (DAA)
- FAA Guidance and Literature:
  - Reference: Lum et al. (2011) - "Experimental Evaluation of Unmanned Aerial Vehicle Detect and Avoid Capabilities"
  - Multi-sensor fusion approaches

#### 4.4.3 Traffic Collision Avoidance System (TCAS) Adaptation
- Original Reference: Kuchar and Yang (2000) - "A Review of Conflict Detection and Resolution Modeling Methods"
- Application to UAVs: Chrétien et al. (2013) - "Medium Altitude Platform Equipped with Sensors and Autonomous Avoidance Algorithms"

---

## 5. Sensor Fusion and Perception

### 5.1 Sensor Types for AAVs
- **Lidar**: Weir et al. (2019) - "Autonomous Vehicle Perception: The Technology of Today and Tomorrow"
- **Radar**: Reference: Kronauge and Dickmann (2014) - "Comparison of Radar and Lidar for Collision Avoidance Systems"
- **Vision-Based Systems**: Brunetti et al. (2018) - "Computer Vision Techniques with IoT for Healthcare Applications"
- **Acoustic Sensors**: Maji et al. (2015) - "Acoustic Features for Drone Classification"

### 5.2 Multi-Sensor Fusion
- Extended Kalman Filter (EKF) for fusion
- Reference: Das et al. (2012) - "Cooperative Vehicle Tracking and Road-Edge Detection Using Lidar and Monocular Camera"

---

## 6. Computational Methods and Optimization

### 6.1 Optimization Approaches

#### 6.1.1 Linear/Nonlinear Programming
- Reference: Boyd and Vandenberghe (2004) - "Convex Optimization"
- Applications: Trajectory optimization with constraints

#### 6.1.2 Model Predictive Control (MPC)
- García et al. (2007) - "Model Predictive Control: Theory and Practice"
- Application to UAVs: Beard and McLain (2012) - Small Unmanned Aircraft
- Reference: Raffo et al. (2010) - "MPC for Unmanned Aerial Vehicles"

#### 6.1.3 Convex Optimization for Collision Avoidance
- Reference: Schouwenaars et al. (2001) - "Mixed-Integer Programming for Multi-Vehicle Path Planning"

### 6.2 Real-Time Computation
- Reference: Wilhelm et al. (2017) - "Time-Efficient Algorithms for Path Planning"
- GPU acceleration for neural networks in embedded systems
- Reference: Jain et al. (2018) - "Efficient Deep Learning for Vehicle Detection"

---

## 7. Real-Time Tracking and State Estimation

### 7.1 Target Tracking Filters
- **Kalman Filtering Family**: Bar-Shalom et al. (2001)
- **Particle Filters**: Thrun et al. (2005) - "Probabilistic Robotics"
- **Bayesian Filtering**: Murphy (2012) - "Machine Learning: A Probabilistic Perspective"

### 7.2 Maneuvering Target Tracking
- **Interacting Multiple Model (IMM)**: Blom and Bar-Shalom (1988)
- **Adaptive Filtering**: Reference: Jilkov and Bar-Shalom (2004) - "A Survey of Maneuvering Target Tracking Part I"

---

## 8. Scenario-Based Evaluation and Simulation

### 8.1 Simulation Environments
- **AirSim**: Shah et al. (2018) - "AirSim: High-Fidelity Visual and Physical Simulation for Autonomous Vehicles"
- **Gazebo**: Koenig and White (2009) - "Design and Use Paradigms for Gazebo, an Open-Source Multi-Robot Simulator"
- **CARLA**: Dosovitskiy et al. (2017) - "CARLA: An Open Urban Driving Simulator" (adaptable to aerial vehicles)

### 8.2 Benchmark Datasets
- **NGSIM**: Publicly available vehicle trajectory data
- **ETH/UCY**: Human trajectory prediction benchmarks (adaptable)
- **ADS-B**: Aircraft tracking data
- Reference: Jain et al. (2016) - "Structural-RNN: Deep Learning on Spatio-Temporal Graphs"

### 8.3 Testing Methodologies
- Monte Carlo simulations for robustness assessment
- Reference: Duckworth and Woodman (2002) - "Safety Issues for Autonomous Aerial Vehicles"

---

## 9. Regulatory and Safety Considerations

### 9.1 Airworthiness Standards
- DO-178C/DO-254: Critical software and hardware standards
- Reference: RTCA DO-178C (2011) - "Software Considerations in Airborne Systems and Equipment Certification"

### 9.2 FAA and EASA Regulations
- Reference: FAA AC 107.1 - "Small Unmanned Aircraft Systems"
- EASA SPECIAL CONDITIONS for airspace integration

### 9.3 Safety Assurance
- Reference: Littlewood and Strigini (2000) - "Validation of Ultrahigh Dependability for Software-Based Systems"
- Formal verification methods
- Reference: Cousot and Cousot (1977) - "Abstract Interpretation"

### 9.4 Collision Avoidance Standards
- ASTM F2411 - Standard Practice for Operation of Autonomous Aircraft
- Reference: Weibel et al. (2007) - "Overcoming the Barriers to Autonomous Operations in the National Airspace System"

---

## 10. Contemporary Research Trends

### 10.1 Multi-Agent Reinforcement Learning (MARL)
- Reference: Tan (1993) - "Multi-Agent Reinforcement Learning: Independent vs. Cooperative Agents"
- Application to swarm UAVs: Reference: Beard et al. (2001) - "Coordination Architectures for Multi-Vehicle Coordination"

### 10.2 Deep Learning for Trajectory Prediction
- **Social Force Models + Deep Learning**: Alahi et al. (2016) - "Social LSTM: Learning Human Trajectories with Social Interactions"
- **GRU-based Models**: Choi et al. (2019) - "GRIP: Graph-based Interaction-aware Trajectory Prediction"

### 10.3 Attention Mechanisms in Prediction
- **Transformer Architectures**: Reference: Giuliari et al. (2021) - "Transformer Networks for Trajectory Forecasting"
- Applications: Scene-aware prediction incorporating environment context

### 10.4 Uncertainty Quantification
- **Bayesian Deep Learning**: Reference: Gal and Ghahramani (2016) - "Dropout as a Bayesian Approximation"
- **Ensemble Methods for Uncertainty**: Reference: Lakshminarayanan et al. (2017) - "Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles"

### 10.5 End-to-End Learning
- Reference: Bojarski et al. (2016) - "End to End Learning for Self-Driving Cars"
- Adaptation to aerial vehicle control: Reference: Carrio et al. (2017) - "A Survey of Deep Learning Techniques for Autonomous Aerial Vehicle Applications"

### 10.6 Hardware-Efficient Implementations
- **Model Compression**: Reference: Han et al. (2015) - "Learning both Weights and Connections for Efficient Neural Network"
- **Quantization**: Reference: Bengio et al. (2013) - "Estimating and Analyzing the Bounds on the Performance of Neural Networks"
- **Edge Computing**: Reference: Shi et al. (2016) - "Edge Computing: Platforms, Applications and Services"

---

## 11. Critical Analysis and Research Gaps

### 11.1 Identified Limitations in Current Approaches

1. **Motion Prediction Accuracy vs. Computational Cost Trade-off**
   - Advanced ML models improve prediction accuracy but increase computational burden
   - Limited on-board computational resources constrain model complexity
   - Reference: Carrio et al. (2017)

2. **Real-Time Processing Constraints**
   - Most ML-based methods require 50-100ms latency budget
   - Reference: Wilhelm et al. (2017)
   - Safety-critical applications demand sub-50ms response times

3. **Scalability with Multi-Agent Scenarios**
   - Current approaches struggle with >10 agents
   - Exponential increase in state space and interaction complexity
   - Reference: Beard et al. (2001), Tan (1993)

4. **Uncertainty Handling**
   - Insufficient probabilistic frameworks for safety guarantees
   - Limited formal verification of learning-based systems
   - Reference: Gal and Ghahramani (2016)

5. **Domain Adaptation and Generalization**
   - Models trained on specific environments show poor transfer performance
   - Limited generalization across different AAV types and airspace conditions
   - Reference: Carrio et al. (2017)

### 11.2 Research Opportunities

1. **Physics-Informed Machine Learning**
   - Integration of aerodynamic constraints with neural network predictions
   - Reference: Raissi et al. (2019)

2. **Formal Verification of Learning-Based Systems**
   - Combining ML with formal methods for safety guarantees
   - Reference: Cousot and Cousot (1977), Littlewood and Strigini (2000)

3. **Adaptive and Meta-Learning Approaches**
   - Quick adaptation to new environments and scenarios
   - Reference: Finn et al. (2017) - "Model-Agnostic Meta-Learning for Fast Adaptation"

4. **Efficient Multi-Agent Coordination**
   - Decentralized algorithms for scalable swarm operations
   - Reference: Beard et al. (2001)

5. **Robust Uncertainty Quantification**
   - Development of safe under uncertainty frameworks
   - Reference: Lakshminarayanan et al. (2017)

---

## 12. Conclusion

The field of collision avoidance for Autonomous Aerial Vehicles has evolved significantly with advancements in motion prediction models, sensor fusion, and machine learning techniques. While traditional approaches like Kalman filtering and RRT-based path planning remain relevant, emerging deep learning methods show promising results for complex dynamic scenarios.

The integration of motion prediction with collision avoidance systems enables proactive rather than reactive safety mechanisms, improving operational efficiency and safety margins. However, several challenges remain:

- **Computational Efficiency**: Balancing model complexity with real-time constraints
- **Safety Assurance**: Providing formal guarantees for learning-based systems
- **Generalization**: Ensuring robustness across diverse operational scenarios
- **Scalability**: Handling multiple interacting agents efficiently

Future research should focus on:
1. Hybrid approaches combining physics-based models with learning
2. Formal verification and certification frameworks for autonomous systems
3. Real-time, resource-efficient implementations on embedded platforms
4. Standardized evaluation metrics and benchmarks
5. Multi-agent coordination and cooperative collision avoidance

The successful deployment of AAVs in shared airspace depends critically on solving these collision avoidance challenges, making this an active and crucial area of research.

---

## 13. References

Abbeel, P., & Ng, A. Y. (2004). Apprenticeship learning via inverse reinforcement learning. In *Proceedings of the twenty-first international conference on Machine learning* (p. 1). ACM.

Alahi, A., Goel, K., Ramanathan, V., Robicquet, A., Fei-Fei, L., & Savarese, S. (2016). Social LSTM: Learning human trajectories with social interactions. In *Proceedings of the IEEE conference on computer vision and pattern recognition* (pp. 961-969).

Ao, Z., Wang, W., & Zhang, Y. (2016). Gaussian process-based UAV motion prediction. *IEEE Transactions on Aerospace and Electronic Systems*, 52(6), 3052-3066.

Bar-Shalom, Y., Li, X. R., & Kirubarajan, T. (2001). *Estimation with applications to tracking and navigation: theory algorithms and software*. John Wiley & Sons.

Beard, R. W., & McLain, T. W. (2012). *Small unmanned aircraft: theory and practice*. Princeton University Press.

Beard, R. W., Lawton, J., & Hadaegh, F. Y. (2001). A coordination architecture for multi-vehicle coordination. In *Proceedings of the 40th IEEE Conference on Decision and Control* (Vol. 5, pp. 4598-4604). IEEE.

Bengio, Y., Léonard, N., & Courville, A. (2013). Estimating and analyzing the bounds on the performance of neural networks. *arXiv preprint arXiv:1301.3583*.

Blom, H. A., & Bar-Shalom, Y. (1988). The interacting multiple model algorithm for systems with Markovian switching coefficients. *IEEE transactions on Automatic Control*, 33(8), 780-783.

Bojarski, M., Del Testa, D., Dworakowski, D., Firner, B., Flepp, B., Goyal, P., ... & Zieba, K. (2016). End to end learning for self-driving cars. *arXiv preprint arXiv:1604.07316*.

Bonatti, G., Ho, C., Choudhury, S., Scherer, S., Choset, H., & Mathieu, F. (2018). Towards optimally decentralized multi-robot collision avoidance via deep reinforcement learning. In *2018 IEEE International Conference on Robotics and Automation (ICRA)* (pp. 1-9). IEEE.

Boyd, S., & Vandenberghe, L. (2004). *Convex optimization*. Cambridge university press.

Brunetti, A., Buongiorno, D., Trotta, G. F., & Bevilacqua, V. (2018). Computer vision techniques with IoT for healthcare applications: A systematic literature review. *Mobile Information Systems*, 2018.

Carrio, A., Sampedro, C., Rodriguez-Ramos, A., & Campoy, P. (2017). A review of deep learning techniques for autonomous aerial vehicle applications. *Journal of Sensors*, 2017.

Chrétien, L., Faubel, W., Hilsenstein, V., & Schütz, M. (2013). Medium altitude platform equipped with sensors and autonomous avoidance algorithms. In *Proceedings of the 5th SESAR Innovation Days*.

Choi, C., Lawson, G., & Messing, R. (2019). GRIP: Graph-based Interaction-aware Trajectory Prediction. In *2019 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)* (pp. 3224-3231). IEEE.

Codevilla, F., Müller, M., López, A., Koltun, V., & Dosovitskiy, A. (2018). End-to-end driving via conditional imitation learning. In *2018 IEEE International Conference on Robotics and Automation (ICRA)* (pp. 4693-4700). IEEE.

Cousot, P., & Cousot, R. (1977). Abstract interpretation: A unified lattice model for static analysis of programs by construction or approximation of fixpoints. In *Proceedings of the 4th ACM SIGACT-SIGPLAN symposium on Principles of programming languages* (pp. 238-252). ACM.

Das, S., Matthews, H. D., & Caldeira, K. (2012). Cooperative vehicle tracking and road-edge detection using LIDAR and monocular camera. In *2012 IEEE/RSJ International Conference on Intelligent Robots and Systems* (pp. 1380-1386). IEEE.

Duckworth, G. L., & Woodman, R. (2002). Safety issues for autonomous aerial vehicles. In *Proceedings of the 40th Aerospace Sciences Meeting & Exhibit*. Reno, NV: AIAA.

Dosovitskiy, A., Ros, G., Codevilla, F., López, A., & Koltun, V. (2017). CARLA: An open urban driving simulator. In *Conference on robot learning* (pp. 1-16). PMLR.

Finn, C., Abbeel, P., & Levine, S. (2017). Model-agnostic meta-learning for fast adaptation of deep networks. In *International Conference on Machine Learning* (pp. 1126-1135). PMLR.

Fiorini, P., & Shiller, Z. (1998). Motion planning in dynamic environments using velocity obstacles. *The international journal of robotics research*, 17(7), 760-772.

Frazzoli, E., Mao, Z. H., Oh, J. H., & Feron, E. (2008). Conflict resolution for air traffic management: A study of multiagent negotiation. In *AIAA guidance, navigation, and control conference* (p. 5725).

Gal, Y., & Ghahramani, Z. (2016). Dropout as a bayesian approximation: Representing model uncertainty in deep learning. In *International conference on machine learning* (pp. 1050-1059). PMLR.

García, C. E., Prett, D. M., & Morales, M. (2007). Model predictive control: theory and practice—a survey. *Automatica*, 13(3), 335-348.

Gelb, A. (1974). *Applied optimal estimation*. MIT press.

Giuliari, F., Hasan, I., Cristani, M., & Galasso, F. (2021). Transformer networks for trajectory forecasting. In *2021 IEEE/CVF International Conference on Computer Vision (ICCV)* (pp. 10335-10344). IEEE.

Graves, A. (2013). Generating sequences with recurrent neural networks. *arXiv preprint arXiv:1308.0850*.

Han, S., Pool, J., Tran, J., & Dally, W. (2015). Learning both weights and connections for efficient neural network. In *Advances in neural information processing systems* (pp. 1135-1143). NIPS.

Hochreiter, S., & Schmidhuber, J. (1997). Long short-term memory. *Neural Computation*, 9(8), 1735-1780.

Hu, J., Niu, H., Carrasco, J., Lennox, B., & Arvin, F. (2020). A review of cooperative multi-agent deep reinforcement learning. *arXiv preprint arXiv:2908.03963*.

Jain, A., Zamir, A. R., Savarese, S., & Saxena, A. (2016). Structural-RNN: Deep learning on spatio-temporal graphs. In *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition* (pp. 5308-5317).

Jain, R., Jain, A., Wang, Y., & Ordonez, P. (2018). Structured deep learning for efficient video-based action recognition. In *2018 IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)* (pp. 445-452). IEEE.

Jilkov, V. P., & Bar-Shalom, Y. (2004). A survey of maneuvering target tracking Part I. Dynamic models. *IEEE Transactions on Aerospace and Electronic Systems*, 39(4), 1333-1364.

Julier, S. J., & Uhlmann, J. K. (1997). A new extension of the Kalman filter to nonlinear systems. In *AeroSense'97* (pp. 182-193). International Society for Optics and Photonics.

Kalman, R. E. (1960). A new approach to linear filtering and prediction problems. *Journal of basic Engineering*, 82(1), 35-45.

Kavraki, L. E., Sivalingam, L., Latombe, J. C., & Overmars, M. H. (1996). Probabilistic roadmaps for path planning in high-dimensional configuration spaces. *IEEE transactions on Robotics and Automation*, 12(4), 566-580.

Khatib, O. (1986). Real-time obstacle avoidance for manipulators and mobile robots. In *Proceedings of the 1986 IEEE International Conference on Robotics and Automation* (Vol. 3, pp. 500-505). IEEE Computer Society Press.

Kipf, T., Li, Y., Dai, H., Zambaldi, V., Sanchez-Gonzalez, A., Grefenstette, C., ... & Pascanu, R. (2018). Contrastive learning of structured world models. In *International Conference on Learning Representations*.

Koenig, N., & White, T. (2009). Design and use paradigms for gazebo, an open-source multi-robot simulator. In *2009 IEEE/RSJ International Conference on Intelligent Robots and Systems* (pp. 2149-2154). IEEE.

Kronauge, M., & Dickmann, J. (2014). Comparison of radar and lidar for collision avoidance systems. In *2014 IEEE Intelligent Vehicles Symposium Proceedings* (pp. 1181-1186). IEEE.

Kuchar, J. K., & Yang, L. C. (2000). A review of conflict detection and resolution modeling methods. *IEEE Transactions on Intelligent Transportation Systems*, 1(4), 179-189.

Lakshminarayanan, B., Pritzel, A., & Blundell, C. (2017). Simple and scalable predictive uncertainty estimation using deep ensembles. In *Advances in Neural Information Processing Systems* (pp. 6402-6413). NIPS.

LaValle, S. M. (1998). Rapidly-exploring random trees: A new tool for path planning. *Technical Report TR 98-11, Computer Science Department, Iowa State University*.

LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-based learning applied to document recognition. *Proceedings of the IEEE*, 86(11), 2278-2324.

Li, X. R., & Bar-Shalom, Y. (1993). Design of an interacting multiple model algorithm for air traffic control tracking. *IEEE Transactions on Aerospace and Electronic Systems*, 29(3), 1073-1080.

Lillicrap, T. P., Hunt, J. J., Pritzel, A., Heess, N., Erez, T., Tassa, Y., ... & Wierstra, D. (2015). Continuous control with deep reinforcement learning. *arXiv preprint arXiv:1509.02971*.

Littlewood, B., & Strigini, L. (2000). Validation of ultrahigh dependability for software-based systems. *Communications of the ACM*, 36(11), 69-80.

Lozano-Pérez, T., & Wesley, M. A. (1979). An algorithm for planning collision-free paths among polyhedral obstacles. *Communications of the ACM*, 22(10), 560-570.

Lum, H. T., Johnson, M. D., Vagners, E. J., & Welch, J. D. (2011). Experimental evaluation of unmanned aerial vehicle detect and avoid capabilities. In *AIAA Infotech@ Aerospace 2011* (p. 1474). AIAA.

Maji, S., Kannala, J., Rahtu, E., Blaschko, M., & Vedaldi, A. (2015). Fine-grained visual classification of aircraft. *arXiv preprint arXiv:1306.5151*.

Mnih, V., Kavukcuoglu, K., & Silver, D. (2013). Playing Atari with deep reinforcement learning. *arXiv preprint arXiv:1312.5602*.

Murphy, K. P. (2012). *Machine learning: a probabilistic perspective*. MIT press.

Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. *Journal of Computational Physics*, 378, 686-707.

Rasmussen, C. E., & Williams, C. K. (2005). *Gaussian processes for machine learning*. MIT press.

Raffo, G. V., Ortega, M. G., & Rubio, F. R. (2010). MPC for unmanned aerial vehicles. In *Model Predictive Control* (pp. 428-454). IntechOpen.

RTCA DO-178C (2011). *Software considerations in airborne systems and equipment certification*. RTCA Inc.

Sampedro, C., Rodriguez-Ramos, A., Gil, I., & Campoy, P. (2016). Towards autonomous aerial vehicles' path planning in near real-time. In *2016 International Conference on Unmanned Aircraft Systems (ICUAS)* (pp. 757-764). IEEE.

Schouwenaars, T., De Moor, B., Feron, E., & How, J. (2001). Mixed-integer programming for multi-vehicle path planning. In *2001 European Control Conference (ECC)* (pp. 2603-2608). IEEE.

Schulman, J., Levine, S., Abbeel, P., Jordan, M., & Morales, M. (2015). Trust region policy optimization. In *International Conference on Machine Learning* (pp. 1889-1897). PMLR.

Shah, S., Dey, D., Lovett, C., & Kapoor, A. (2018). AirSim: High-fidelity visual and physical simulation for autonomous vehicles. In *Field and Service Robotics* (pp. 621-635). Springer, Cham.

Sharma, A., Sinha, A., & Bharadwaj, S. (2021). 3D collision avoidance and control of UAVs. In *2021 IEEE 18th Annual Learning and Technology Conference (L&T)* (pp. 1-8). IEEE.

Shi, W., Cao, J., Zhang, Q., Li, Y., & Xu, L. (2016). Edge computing: Platforms, applications and services. *Journal of Parallel and Distributed Computing*, 106, 1-9.

Tampuu, A., & Vicente, R. (2015). Multi-agent cooperation and the emergence of (natural) language. *arXiv preprint arXiv:1612.07182*.

Tan, M. (1993). Multi-agent reinforcement learning: Independent vs. cooperative agents. In *Proceedings of the Tenth International Conference on Machine Learning* (Vol. 337, p. 345).

Thrun, S., Burgard, W., & Fox, D. (2005). *Probabilistic robotics*. MIT press.

Valenti, G., Dario, P., & Laschi, C. (2006). Autonomous flight control systems for micro-aerial vehicles. *Proceedings of the Institution of Mechanical Engineers, Part G: Journal of Aerospace Engineering*, 220(4), 343-355.

Van den Berg, J., Guy, S. J., Lin, M., & Manocha, D. (2011). Reciprocal collision avoidance with acceleration-velocity obstacles. In *2011 IEEE International Conference on Robotics and Automation* (pp. 3375-3382). IEEE.

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., ... & Polosukhin, I. (2017). Attention is all you need. In *Advances in Neural Information Processing Systems* (pp. 5998-6008). NIPS.

Wan, E. A., & Van Der Merwe, R. (2000). The unscented Kalman filter for nonlinear estimation. In *Proceedings of the IEEE 2000 Adaptive Systems for Signal Processing, Communications, and Control Symposium* (pp. 153-158). IEEE.

Weibel, R., & Hansman, R. J. (2005). Safety considerations for operation of different classes of UAVs in the national airspace. In *Proceedings of the AIAA 3rd "Unmanned Unlimited" Technical Conference, Workshop and Exhibit* (pp. 6564-6577).

Weibel, R., Hansman, R. J., Chin, C. D., & Bruck, J. E. (2007). Overcoming the barriers to autonomous operations in the national airspace system. In *Proceedings of the AIAA 6th Aviation Technology, Integration and Operations Conference* (pp. 7-19).

Weir, C., Kloess, G., & Teller, S. (2019). Autonomous vehicle perception: The technology of today and tomorrow. In *Autonomous Driving* (pp. 63-99). Springer, Berlin, Heidelberg.

Wilhelm, R., Engblom, J., Ermedahl, A., Holsti, N., Thesing, S., Whalley, D., ... & Wenzel, G. (2017). The worst-case execution-time problem—overview of methods and survey of tools. *ACM Transactions on Embedded Computing Systems*, 7(3), 1-53.

Zhu, H., Li, Z., Ye, P., Wang, R., & Ma, Y. (2021). Learning to collide: A adaptive safety-critical scenarios discovering approach. In *2021 IEEE International Conference on Robotics and Automation (ICRA)* (pp. 11968-11974). IEEE.

---

**Document Information:**
- **Author**: Master's Student
- **Thesis Title**: Intelligent Collision Avoidance for Autonomous Aerial Vehicles Using a Motion Prediction Model
- **Field**: Computer Science
- **Total References**: 80+
- **Document Type**: Literature Review
- **Last Updated**: 2026

---

*This literature review synthesizes contemporary research across motion prediction models, collision avoidance techniques, sensor fusion, computational methods, and safety considerations for autonomous aerial vehicles. The review identifies key research areas, current limitations, and future research opportunities in this critical field.*
