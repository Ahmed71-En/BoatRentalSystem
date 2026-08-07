# Literature Review: Intelligent Collision Avoidance for Autonomous Aerial Vehicles Using a Mathematical Motion Prediction Model

## 1. Introduction

Autonomous Aerial Vehicles (AAVs) have become increasingly used in various applications such as surveillance, package delivery, search and rescue, and environmental monitoring. A critical challenge[...]

**Research Motivation**: The integration of motion prediction with collision avoidance systems enables AAVs to proactively respond to threats rather than reactively, improving safety margins and op[...]

Note: In this thesis the prediction model implemented and evaluated is a mathematical (analytical / physics-based) motion prediction model rather than a machine learning model. The review below covers both analytic and data-driven approaches for completeness, but the thesis contribution uses an explicit mathematical predictor.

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
- **Time Constraints**: Real-time computation requirements
- **Safety Margins**: Buffer distances for safety

**Reference Papers:**
- Frazzoli et al. (2008) - "Conflict Resolution for Air Traffic Management: A Study of Multiagent Negotiation" (Frazzoli et al., 2008)
- Hu et al. (2020) - "A Review of Cooperative Multi-Agent Deep Reinforcement Learning" (Hu et al., 2020)

---

## 3. Motion Prediction Models

This section lists common motion prediction models used to forecast the future states of agents (position, velocity, heading) and provides short descriptions, strengths and limitations for each.

This review covers a range of prediction approaches, from analytic kinematic/dynamic models and classical filters to modern data-driven methods. For the present work, the prediction model is an analytical/mathematical model (see Section 3.4), and references to "the prediction model" in this document should be read in that context unless otherwise noted.

### 3.1 Kinematic and Dynamic Models

#### Linear Motion Models
- **Constant Velocity (CV) Model**
  - Description: Assumes that the tracked object moves with constant velocity; state typically includes position and velocity and process noise captures unmodeled accelerations (Bar-Shalom et al.,[...]
  - Strengths: Very simple, low computational cost, works well for short-term prediction of smooth motion (Bar-Shalom et al., 2001).
  - Limitations: Breaks down for maneuvering targets or when acceleration is significant; prediction error grows quickly over longer horizons (Bar-Shalom et al., 2001).

- **Constant Acceleration (CA) Model**
  - Description: Extends CV by including acceleration in the state; assumes acceleration remains constant over the prediction window (Li & Bar-Shalom, 1993).
  - Strengths: Better captures brief maneuvers than CV; still relatively lightweight (Li & Bar-Shalom, 1993).
  - Limitations: Still a simplistic physics model that cannot represent complicated or abrupt maneuvers and may be sensitive to process-noise tuning (Li & Bar-Shalom, 1993).

#### Nonlinear Motion Models
- **Coordinated Turn Model**
  - Description: Models motion with constant turn rate and speed (useful for aircraft performing coordinated turns); state includes turn rate as a parameter (Blom & Bar-Shalom, 1988).
  - Strengths: Good match for fixed-wing aircraft and vehicles executing smooth turns; improves predictions over linear models for curved paths (Blom & Bar-Shalom, 1988).
  - Limitations: Assumes constant turn rate; performs poorly for varying-turn maneuvers or rapid changes in dynamics (Blom & Bar-Shalom, 1988).

### 3.2 Advanced Prediction Methods

#### 3.2.1 Kalman Filtering and Variants
- **Kalman Filter (KF)**
  - Description: Optimal linear estimator for Gaussian noise; provides state estimate and short-term prediction using a linear process and measurement model (Kalman, 1960).
  - Strengths: Analytically tractable, computationally efficient, widely used for real-time state estimation and short-term prediction (Kalman, 1960; Bar-Shalom et al., 2001).
  - Limitations: Assumes linear dynamics and Gaussian noise; not suitable for strongly nonlinear motion without extension (Kalman, 1960).

- **Extended Kalman Filter (EKF)**
  - Description: Linearizes nonlinear dynamics about the current estimate to apply KF recursion (Gelb, 1974).
  - Strengths: Works for mildly nonlinear systems and is still relatively efficient (Gelb, 1974).
  - Limitations: Linearization errors can cause divergence for highly nonlinear systems or poor initial estimates (Gelb, 1974).

- **Unscented Kalman Filter (UKF)**
  - Description: Uses deterministic sampling (sigma points) to propagate mean and covariance through nonlinear dynamics without explicit linearization (Julier & Uhlmann, 1997; Wan & Van Der Merwe,[...]
  - Strengths: More accurate than EKF for many nonlinear problems; still moderate computational cost (Julier & Uhlmann, 1997).
  - Limitations: Higher cost than EKF; may become expensive in very high-dimensional states (Wan & Van Der Merwe, 2000).

- **Interacting Multiple Model (IMM)**
  - Description: Runs multiple filters (e.g., CV, CA, coordinated turn) in parallel and probabilistically mixes their outputs to handle mode switching (Blom & Bar-Shalom, 1988; Li & Bar-Shalom, 19[...]
  - Strengths: Robust to maneuvering targets and mode transitions; improves tracking in mixed-motion scenarios (Blom & Bar-Shalom, 1988).
  - Limitations: Complexity grows with number of modes; requires careful model set and transition probability tuning (Li & Bar-Shalom, 1993).

#### 3.2.2 Machine Learning-Based Prediction
- **Recurrent Neural Networks (RNNs)**
  - Description: Sequence models that learn temporal dependencies from data; can predict future positions from past trajectories (Graves, 2013).
  - Strengths: Can model complex temporal patterns without explicit physical model; flexible with data (Graves, 2013).
  - Limitations: Training requires significant data; can suffer from vanishing gradients (mitigated by LSTM/GRU); limited uncertainty quantification unless augmented (Graves, 2013).

- **Long Short-Term Memory (LSTM) Networks**
  - Description: RNN variant with gating to maintain long-term dependencies; commonly used in encoder-decoder architectures for trajectory forecasting (Hochreiter & Schmidhuber, 1997; Alahi et al.[...]
  - Strengths: Better at capturing longer temporal dependencies and maneuvers than vanilla RNNs; proven in sequence prediction tasks (Hochreiter & Schmidhuber, 1997; Alahi et al., 2016).
  - Limitations: Data-hungry; computationally heavier; standard LSTMs do not provide calibrated uncertainty estimates without modifications (Hochreiter & Schmidhuber, 1997).

- **Convolutional Neural Networks (CNNs)**
  - Description: Applied to spatial representations (occupancy grids, bird's-eye images) to extract spatial context for prediction (LeCun et al., 1998).
  - Strengths: Effective at learning spatial patterns and environment context; can be combined with temporal modules for spatio-temporal prediction (LeCun et al., 1998).
  - Limitations: Require appropriate spatial encoding; limited by grid resolution and computational cost for high-resolution maps (LeCun et al., 1998).

- **Transformer Models**
  - Description: Attention-based sequence models that learn temporal and cross-agent relationships without recurrence (Vaswani et al., 2017; Giuliari et al., 2021).
  - Strengths: State-of-the-art for many sequence tasks; can capture long-range dependencies and multi-agent interactions effectively (Vaswani et al., 2017; Giuliari et al., 2021).
  - Limitations: High computational and memory cost; require large datasets and careful engineering for real-time embedded use (Vaswani et al., 2017).

These machine learning-based methods are important alternatives and increasingly common in the literature; however, they are not the motion predictor used in this thesis. They are discussed here for completeness and comparison.

#### 3.2.3 Gaussian Processes
- **Gaussian Processes**
  - Description: Non-parametric probabilistic models that produce mean predictions and principled uncertainty estimates for continuous functions (trajectories) (Rasmussen & Williams, 2005; Ao et [...]
  - Strengths: Excellent uncertainty quantification, flexible with small-to-moderate data, interpretable covariance structure (Rasmussen & Williams, 2005).
  - Limitations: Poor scaling to large datasets (cubic complexity), require kernel design, and can be expensive for real-time prediction unless approximations are used (Rasmussen & Williams, 2005[...]

#### 3.2.4 Physics-Informed Neural Networks (PINNs)
- **Physics-Informed Neural Networks**
  - Description: Neural networks trained with loss terms that enforce physical laws (e.g., dynamics, conservation) to improve generalization and physical consistency (Raissi et al., 2019).
  - Strengths: Combine data-driven flexibility with built-in physical constraints; can improve extrapolation and reduce physically implausible predictions (Raissi et al., 2019).
  - Limitations: Require differentiable physics constraints and careful weighting between data and physics losses; training can be complex and slower (Raissi et al., 2019).

### 3.3 Hybrid and Multi-Model Approaches

- **Physics-Based + Learning (Hybrid Models)**
  - Description: Combine analytic kinematic/dynamic models with learned residuals or learned components (e.g., learning to predict acceleration residuals on top of a physics model) (Kipf et al., [...]
  - Strengths: Improves sample efficiency and interpretability; often reduces training data needs while preserving physical consistency (Kipf et al., 2018).
  - Limitations: Integrating both components requires careful interfacing; errors in the physics model can bias learned residuals (Kipf et al., 2018).

- **Ensemble Methods**
  - Description: Combine multiple model predictions (e.g., GP + LSTM + IMM) to improve robustness and capture epistemic uncertainty (Lakshminarayanan et al., 2017; Jain et al., 2016).
  - Strengths: Often more robust than single models; ensembles can provide better calibrated uncertainty estimates (Lakshminarayanan et al., 2017).
  - Limitations: Higher computational and storage cost; ensemble aggregation requires strategy (averaging, stacking) (Lakshminarayanan et al., 2017).

### 3.4 Mathematical Motion Prediction Model (Thesis Model)

- Description: A mathematical (analytical/physics-based) motion prediction model uses explicit kinematic or dynamic equations of motion — possibly simplified or linearized — to propagate the state of an agent forward in time. The model may include known aerodynamic parameters, vehicle-specific dynamics, and bounded process noise to account for unmodeled effects.
- Implementation notes: The model used in this thesis formulates the agent state as [position, velocity, heading, (optional acceleration/turn-rate)] and propagates the state using deterministic dynamics (e.g., constant-acceleration, coordinated-turn, or higher-fidelity dynamics depending on the scenario). Process uncertainties are represented through noise bounds or covariance when integrated with filters or chance-constrained planners.
- Strengths:
  - Interpretable and physically grounded, which simplifies safety analysis and verification.
  - Low computational cost compared with many learning-based predictors, making it suitable for embedded, real-time systems.
  - Easier to integrate with model-based planners and formal methods (MPC, reachability analysis, chance-constrained optimization).
- Limitations:
  - Model mismatch: analytic models can be inaccurate when targets perform complex, unmodeled maneuvers or when agent behavior is driven by unknown intent.
  - May require parameter identification or calibration for different vehicle types or operating regimes.
- Role in this thesis: The mathematical predictor is the primary prediction component used by the collision-avoidance pipeline evaluated in this work. Where beneficial, the thesis discusses how data-driven methods could complement the analytic model (e.g., learned residuals or hybrid architectures), but the core contribution and experiments use the mathematical model described here.

---

## 4. Collision Avoidance Techniques

This section expands the collision avoidance taxonomy by adding proactive, prediction-based methods and giving for each method a brief description, strengths and limitations.

### 4.1 Path Planning Approaches

#### 4.1.1 Graph-Based Methods
- **Rapidly-Exploring Random Tree (RRT)**
  - Description: Sampling-based planner that rapidly explores the state space to find feasible paths; variants (RRT*, RRT-Connect) improve optimality or connectivity (LaValle, 1998; Karaman & Fra[...]
  - Strengths: Handles high-dimensional spaces, easy to implement, probabilistic completeness (LaValle, 1998).
  - Limitations: Not inherently predictive (reactive to current map); naive RRT does not account for dynamic obstacles or uncertainty unless augmented (Karaman & Frazzoli, 2011).

- **Probabilistic Roadmap (PRM)**
  - Description: Constructs a graph of collision-free milestones in configuration space and queries shortest paths on that graph (Kavraki et al., 1996).
  - Strengths: Efficient for static environments and repeated queries (Kavraki et al., 1996).
  - Limitations: Static by design; requires extensions for dynamic or predictive avoidance (Kavraki et al., 1996).

#### 4.1.2 Artificial Potential Field (APF)
- **Artificial Potential Field (APF)**
  - Description: Constructs attractive potentials toward goals and repulsive potentials from obstacles; the agent moves by following negative gradient (Khatib, 1986).
  - Strengths: Very fast, smooth motions, suitable for real-time control (Khatib, 1986).
  - Limitations: Local minima and oscillations in cluttered environments; does not account for predicted future trajectories without augmentation (Khatib, 1986).

#### 4.1.3 Visibility Graph
- **Visibility Graph**
  - Description: Connects obstacle vertices with straight-line edges to find shortest paths in polygonal environments (Lozano-Pérez & Wesley, 1979).
  - Strengths: Produces shortest paths in polygonal environments (Lozano-Pérez & Wesley, 1979).
  - Limitations: Not suitable for dynamic obstacles or for embedding prediction without modification (Lozano-Pérez & Wesley, 1979).

### 4.2 Reactive Collision Avoidance

Reactive methods typically react to current observed states; some reactive methods are extended with prediction to become proactive.

#### 4.2.1 Velocity Obstacle (VO) Method
- **Velocity Obstacle (VO)**
  - Description: Defines set of velocities for the agent that would result in a collision with a moving obstacle; safe velocities are chosen outside this set (Fiorini & Shiller, 1998).
  - Strengths: Geometric clarity, relatively simple computation, widely used in multi-agent scenarios (Fiorini & Shiller, 1998).
  - Limitations: VO uses current velocities and assumes constant motion unless extended; can be overly conservative or unsafe under uncertainty (Fiorini & Shiller, 1998).

- **Predictive Velocity Obstacle (PVO)**
  - Description: Extends VO by using a motion prediction model (e.g., short-term trajectory forecasts) to construct time-parameterized avoidance constraints (Fiorini & Shiller, 1998; Van den Berg[...]
  - Strengths: Proactive avoidance that accounts for expected future motion of other agents; reduces unnecessary evasive actions (Van den Berg et al., 2011).
  - Limitations: Quality depends on prediction accuracy; prediction errors can cause unsafe behavior unless uncertainty is accounted for (Van den Berg et al., 2011).

- **Reciprocal Collision Avoidance (RCA / RVO)**n  - Description: Agents share responsibility for collision avoidance by selecting velocities that avoid mutual collision (reciprocal velocity obstacles) (Van den Berg et al., 2011).
  - Strengths: Decentralized and computationally efficient for multi-agent systems (Van den Berg et al., 2011).
  - Limitations: Assumes cooperative behavior and accurate state/intent of other agents; extensions needed to handle non-cooperative agents or prediction uncertainty (Van den Berg et al., 2011).

#### 4.2.2 Geometric Approaches
- **Collision Cone / Time-to-Collision**
  - Description: Uses relative geometry to detect collision courses (collision cone) and time-to-collision (TTC) metrics to trigger maneuvers (Sharma et al., 2021).
  - Strengths: Fast geometric checks and intuitive safety thresholds (Sharma et al., 2021).
  - Limitations: Assumes simple motion models and does not account for maneuvering targets unless coupled with prediction (Sharma et al., 2021).

### 4.3 Learning-Based Collision Avoidance

#### 4.3.1 Reinforcement Learning (RL)
- **DQN / Policy Gradient Methods / MARL**
  - Description: Learn avoidance policies via interaction or simulation; policies map observations to control commands or high-level maneuvers (Mnih et al., 2013; Schulman et al., 2015; Lillicrap[...]
  - Strengths: Can discover highly effective behaviors in complex environments; adaptable to sensor inputs and complex objectives (Carrio et al., 2017).
  - Limitations: Training requires substantial simulation/real data; safety during learning and generalization are challenging. Integrating explicit prediction models (e.g., a learned trajectory [...]
