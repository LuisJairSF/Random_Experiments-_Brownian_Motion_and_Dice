# Random_Experiments-_Brownian_Motion_and_Dice
A comparative study between physical and statistical chaos. We analyze the displacement of microscopic particles using video tracking and validate the Central Limit Theorem through mass dice rolls, demonstrating how individual randomness converges into predictable mathematical patterns such as the Normal Distribution.

This project explores the nature of randomness from two perspectives: **experimental physics** (particle motion) and **probability theory** (dice rolling). The goal is to visualize how seemingly chaotic events follow fundamental statistical laws.

## 🧬 Part 1: Brownian Motion
We analyzed the erratic motion of particles suspended in a fluid, observed through a microscope.

* **Methodology:** **Tracker** software was used to extract the $(x, y)$ coordinates of the particles frame by frame.

* **Data Analysis:**

* **Mean Squared Displacement (MSD):** We calculated the dispersion of the particles with respect to their initial position.

* **Moving Averages:** We applied smoothing filters to identify trends in noisy trajectories.

* **Histograms:** We visualized the distribution of individual particle steps.

---

## 🎲 Part 2: Dice and the Central Limit Theorem
We model pure randomness by rolling dice to observe statistical convergence.

* **The Experiment:** We recorded the sum of $n$ dice over multiple iterations.

* **Normal Distribution:** We documented how, as the number of dice increases, the histogram of the sums ceases to be uniform and begins to form a perfect **Gaussian Bell Curve**.

* **Validation:** This experiment serves as a practical demonstration of the **Central Limit Theorem**, where the sum of independent random variables tends to a normal distribution.

## 🛠️ Tools Used
* **Tracker:** For video tracking and kinematic data extraction.

* **Python/Excel:** For statistical processing, calculating moving averages, and generating histograms.

* * **Optical Microscopy:** For capturing the actual physical phenomenon.

## 📈 Key Results
1. Brownian motion confirms that diffusion is proportional to time on average.

2. The sum of dice demonstrates that order (normal distribution) emerges from disorder (individual randomness) when the sample is sufficiently large.
