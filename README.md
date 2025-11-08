# My "First Principles" ML Skill Tree

This repository is a log of my "first principles" journey through Machine Learning. Instead of just learning to *use* "black box" libraries, this project was an engineering-first curriculum focused on building models from scratch, stress-testing them to find their breaking point, and then learning the advanced techniques required to fix them.

The code in the `notebooks/` folder is the "lab" where I built, trained, and analyzed models for:
* **Classical ML:** `RandomForest`, `KNN`
* **Deep Learning:** `MLPs` (from scratch in NumPy), `CNNs` (in Keras)
* **Reinforcement Learning:** `Q-Learning` (from scratch in NumPy)
* **NLP:** `Transformers` (with Hugging Face)

## The Core Problem
The "Final Boss" of this project was a 100,000-row, noisy (20%), and highly imbalanced dataset. We proved that standard `RandomForest` and `MLP` models *failed* on this data, scoring a 50-51% `Recall` on the rare "Attack" class.

The "Mastery" phase notebooks show the process of fixing this failure by engineering new features, tuning hyperparameters, and (most importantly) using **SMOTE** to balance the data, which *solved* the problem.

## Final Models
The `models/` directory contains the final exported "brains" in the universal `.onnx` format, ready for deployment in a game engine (like Godot) or a web app (like Next.js).