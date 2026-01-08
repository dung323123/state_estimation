# Kalman & Extended Kalman Filtering for Robot Localization

This project implements **probabilistic state estimation** techniques for mobile robotics, focusing on **Kalman Filter (KF)** and **Extended Kalman Filter (EKF)** for localization tasks.

The implementation is based on a simplified TurtleBot motion model and landmark-based sensing, and demonstrates how uncertainty is propagated and reduced through recursive Bayesian filtering.

---

## Problem Overview

The project consists of two main parts:

### 1. Linear Kalman Filter — Landmark Localization
- Objective: Estimate the **global 2D positions of static landmarks**.
- Assumptions:
  - Robot pose is known.
  - Landmarks are stationary.
  - Measurements provide noisy global landmark positions.
- Approach:
  - State vector includes all landmark coordinates.
  - Linear system with identity dynamics and measurement models.
  - Gaussian measurement noise.

### 2. Extended Kalman Filter — Robot Pose Localization
- Objective: Estimate the **robot pose** \((x, y, \theta)\).
- Assumptions:
  - Landmark global positions are known.
  - Robot motion and measurements are nonlinear.
  - Measurements provide **relative landmark positions in the robot frame**.
- Approach:
  - Nonlinear motion and measurement models.
  - Analytical derivation of **state-transition and measurement Jacobians**.
  - Recursive EKF prediction and update steps.

---

## Methods

### Motion Model
- Discrete-time unicycle (TurtleBot-style) kinematics.
- Gaussian process noise applied to robot motion.

### Measurement Model
- Linear (KF): direct observation of global landmark positions.
- Nonlinear (EKF): landmark positions observed in the robot coordinate frame via rotation and translation.

### Estimation Techniques
- Linear Kalman Filter for static landmark estimation.
- Extended Kalman Filter with first-order linearization for robot localization.

---

## Results and Analysis

The performance of both the Kalman Filter and the Extended Kalman Filter was evaluated through time-series plots, 2D trajectory visualization, and covariance ellipses.

### Linear Kalman Filter (Landmark Localization)
- Time-series plots of landmark \(x\) and \(y\) coordinates show that all landmark estimates converge rapidly to their true constant values.
- Initial estimation errors caused by measurement noise are gradually reduced, and the estimates stabilize with small zero-mean fluctuations.
- 2D landmark plots with covariance ellipses demonstrate a clear reduction in uncertainty over time: the ellipses are large at initialization and shrink as more measurements are incorporated.
- The near-circular shape of the covariance ellipses reflects isotropic measurement noise, consistent with the assumed noise model.

### Extended Kalman Filter (Robot Localization)
- Robot pose estimates \((x, y, \theta)\) closely track the ground-truth trajectories over time, with small transient errors during early timesteps.
- The estimated 2D robot trajectory aligns well with the true trajectory, indicating correct handling of nonlinear motion and measurement models.
- Covariance ellipses around the robot pose are initially large, reflecting high initial uncertainty, and progressively contract as landmark observations refine the estimate.
- The orientation estimate remains smooth and stable, showing no signs of divergence or systematic bias, which suggests correct Jacobian derivation and linearization.

Overall, the results confirm that both filters behave as expected theoretically: uncertainty decreases over time, estimates remain stable under noise, and the EKF successfully handles nonlinear dynamics and measurements.

---

## Tools & Technologies
- Python
- NumPy
- Matplotlib

---

## Key Takeaways
- Practical implementation of KF and EKF for robotics applications.
- Explicit derivation and use of Jacobians for nonlinear estimation.
- Visualization-driven validation of estimator performance.
- Foundational concepts relevant to SLAM, sensor fusion, and autonomous navigation systems.

---

## Notes
This project was developed as part of coursework in robot autonomy and state estimation, with an emphasis on mathematical correctness, implementation clarity, and result interpretation.

