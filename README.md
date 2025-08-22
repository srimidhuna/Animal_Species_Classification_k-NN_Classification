🐾 Animal Species Classification — k-NN
📌 Task

Classify animal species (cat, dog, rabbit) based on physical measurements using the k-Nearest Neighbors (k-NN) algorithm.

📊 Dataset

File: animal_features.csv
Columns:

weight_kg → Weight of the animal (kg)

height_cm → Height (cm)

tail_length_cm → Tail length (cm)

ear_length_cm → Ear length (cm)

species → Target label (cat, dog, rabbit)

⚙️ Methodology

Preprocessing

Split dataset into training (80%) and test (20%).

Standardize features (zero mean, unit variance) since k-NN uses distance.

Model Selection

Train KNeighborsClassifier with different k values from {1,3,…,21}.

Use 5-fold cross-validation on training data to evaluate each k.

Select best_k = k with highest mean CV accuracy.

Evaluation

Train final k-NN model using best_k.

Evaluate on the held-out test set.

Report:

    Best k from CV

    CV accuracy

    Test accuracy

    Confusion matrix
    
🔍 Interpretation

If CV score ≈ Test accuracy and both are high (>80%) → features are sufficient to separate species.

If accuracy is low (<60%) → features may be overlapping (e.g., cats & rabbits having similar sizes), and additional features (like fur type, color, behavior) would improve classification.

✅ Deliverables

Best k

Cross-validation accuracy

Test accuracy

Confusion matrix

Comment on whether current features are enough for reliable classification