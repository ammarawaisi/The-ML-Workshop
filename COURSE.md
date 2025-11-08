# The "Engineer's" ML Skill Tree (Our "True" Path)

This curriculum was built "problem-down." We started with a goal, stressed our tools until they broke, and then learned the "first principles" required to build a better tool.

---

### Phase 1: The ML Toolkit (The "Workbench")
*Goal: Master the tools for loading, cleaning, and seeing data.*
* **1.1: Jupyter Notebooks:** The interactive "lab" environment.
* **1.2: NumPy:** The "math" engine.
    * `ndarray` (the core "vector")
    * Array math (element-wise)
    * Indexing, Slicing, and Reshaping
* **1.3: Pandas:** The "data" container.
    * `Series` (a column) & `DataFrame` (a table)
    * `read_csv()`
    * Inspecting: `.head()`, `.info()`, `.describe()`
    * Querying: `.loc[]`, `.iloc[]`, and **Boolean Masking** (our first "pro" tool)
    * Cleaning: `dropna()` and `fillna()` (and the `mean()` fill strategy)
* **1.4: Matplotlib:** The "eyes."
    * The "Why": 4 Key Questions (Distribution, Ranking, Relationship, Proportion)
    * The "How": The "Pro" `fig, ax = plt.subplots()` workflow.
    * The "Plots": `ax.hist()`, `ax.bar()`, `ax.scatter()`, `ax.pie()`
    * The "Advanced": How to *get data back from* a plot (`n, bins = ax.hist()`)
    * The "Accessibility": Using `matplotalt` and custom `alt_text`.

---

### Phase 2: "From Scratch" Linear Models
*Goal: Build the "atom" of all ML—the Perceptron—from scratch in NumPy.*
* **2.1: Core Concepts:**
    * Features ($X$) and Labels ($y$)
    * The "Accuracy Trap" (the "cheater" example)
    * The "Homework" vs. "Exam" (`train_test_split`)
* **2.2: Linear Regression (From Scratch):**
    * The Model: `y = w*x + b`
    * The "Scorecard": Mean Squared Error (MSE)
    * The "Engine": Gradient Descent (the "hiker" analogy)
    * The "Gotcha": **Feature Scaling** (`StandardScaler`) is *required* for this to work.
* **2.3: Logistic Regression (From Scratch):**
    * The "Why": Need to "squash" the line to 0-1.
    * The "Hack": The **Sigmoid** function.
    * The "Scorecard": Binary Cross-Entropy (Log Loss).
    * The "Aha!": The gradient descent formula is *identical* to Linear Regression.

---

### Phase 3: "From Scratch" Neural Networks
*Goal: Build a *real brain* to solve a problem a "single brick" cannot.*
* **3.1: The "Brick":** The `Perceptron` (proving it's just `LogisticRegression`).
* **3.2: The "Unsolvable" Problem:** The `XOR` dataset.
* **3.3: The "Proof of Failure":** Proving our `Perceptron` *cannot* solve `XOR` (50% accuracy).
* **3.4: The "Brain" (MLP):**
    * The "Blueprint": Input Layer, Hidden Layer, Output Layer.
    * The "Forward Pass" (the `predict` method).
* **3.5: The "Engine" (Backpropagation):**
    * The "Science": The "Chain Rule" of "assigning blame" backward.
    * The "Code": Building the *full* `fit` method from scratch in NumPy.
* **3.6: The "Payoff":** Proving our "from scratch" `MLP` *solves* `XOR` with 100% accuracy.

---

### Phase 4: The "Championship" (Stress-Testing `sklearn`)
*Goal: Find the "breaking point" of the "pro" tools.*
* **4.1: The "Ultimate Dataset":** Creating a 100,000-row, 20%-noise, **imbalanced** dataset.
* **4.2: The "Contestants" (The `sklearn` Toolkit):**
    * `DecisionTreeClassifier` (the "flowchart")
    * `RandomForestClassifier` (the "team")
    * `KNeighborsClassifier` (the "voter")
    * `MLPClassifier` (the "shortcut brain")
* **4.3: The "Report Card":**
    * Mastering the `ConfusionMatrix`.
    * Mastering `Precision` (quality) vs. `Recall` (quantity).
* **4.4: The "Grand Failure" (The Conclusion):**
    * **Proving** that *all* models **failed** our "hard" exam.
    * **Diagnosing** the *root cause*: all models "gave up" on the *rare* `Attack` class, scoring **~50% `Attack Recall`**.

---

### Phase 5: The "Mastery" Phase (Fixing Our Failure)
*Goal: Solve the "50% `Attack Recall`" problem.*
* **5.1: The "Feature Fix":** `Feature Engineering` (`risk_ratio`). **Result: Failed.**
* **5.2: The "Tuning Fix":** `Hyperparameter Tuning` (`GridSearchCV`). **Result: Failed.**
* **5.3: The "Data Fix" (The *Real* Solution):**
    * The "Why": The data is "unfair." We must "balance" our "homework."
    * The "Tool": **SMOTE** (Oversampling) to "invent" new, "fake" `Attack` players.
    * **The "Payoff":** Proving that a `RandomForest` trained on `SMOTE` data *solved* the problem, achieving **100% `Attack Recall`**.

---

### Phase 6: "Specialty" Architectures (The "Guns")
*Goal: Learn the models for non-table data.*
* **6.1: Reinforcement Learning (The "Agent"):**
    * The "Science": The `Agent` / `Environment` / `State` / `Action` / `Reward` Loop.
    * The "Engine": **Q-Learning** and the "Bellman" nudge.
    * The "Brain": The `Q-Table` ("cheat sheet").
    * **The "Project":** Building a `Q-Learning` AI from scratch in `NumPy` to solve the `Gymnasium` "FrozenLake" maze.
* **6.2: Computer Vision (The "Eye"):**
    * The "Why": Why an `MLP` is "blind."
    * The "Bricks": `Keras` (`Sequential`), `Conv2D` ("filters"), `MaxPooling2D` ("shrinkers"), `Flatten`, `Dense`, `Dropout`.
    * **The "Project":** Building a "Deep" `CNN` in `Keras` to "see" and "read" handwritten `MNIST` digits with >99% accuracy.
* **6.3: Natural Language Processing (The "Chat"):**
    * The "Why": Why "Bag-of-Words" is "dumb."
    * The "Science": **Transfer Learning** (using a "pre-trained giga-brain").
    * The "Tool": `Hugging Face Transformers` (`pipeline`).
    * **The "Project":** Using a "pre-trained" `BERT` model to *instantly* perform Sentiment Analysis.

---

### Phase 7: The "Bridge" (Deployment)
*Goal: Get our "brains" *out* of Python.*
* **7.1: The "Rosetta Stone":** The **ONNX** file format.
* **7.2: The "Converters":**
    * `skl2onnx` (for `scikit-learn` models)
    * `tf2onnx` (for `Keras/TensorFlow` models)
* **7.3: The "Project":** Successfully exporting our `RandomForest` "NPC brain" to a **`npc_forest_brain.onnx`** file, ready to be loaded in Godot or Next.js.