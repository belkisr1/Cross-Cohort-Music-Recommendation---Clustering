🎶 Cross-Cohort Music Recommendation System: Boosting Student Engagement
Project Goal & Business Context

As a Data Scientist for a remote education company, my primary objective was to explore non-traditional avenues for boosting remote student engagement in long (4-hour) virtual classes. The specific hypothesis to test was whether the type of "waiting-room" music played before a session could positively affect a student's subsequent attentiveness.

I was tasked with building the analytical foundation for a recommendation system that clusters music based on its intrinsic features (embeddings) to allow educators to select music tailored to learning and focus.

The Technical Challenge: Unsupervised Clustering of Music Embeddings

The core technical task was to derive meaningful structures from a dataset of 61 songs, each represented by high-dimensional Music2Vec embeddings. Unlike standard feature sets, these embeddings represent complex acoustic and stylistic qualities, making unsupervised learning the most appropriate approach.

My End-to-End Data Science Pipeline

1. 🔍 Exploratory Data Analysis (EDA) & Feature Reduction

The initial focus was to understand the underlying structure of the 61 music embeddings and generate clear hypotheses for clustering:

Dimensionality Reduction: Music2Vec embeddings are high-dimensional (e.g., 256 or 512 features). To make the data interpretable and visualizable, I applied Principal Component Analysis (PCA).

Action: PCA was used to reduce the embedding space down to 2 or 3 principal components, which allowed for visual analysis of the music's distribution.

Hypothesis Formulation: By visualizing the reduced components, I looked for natural groupings, hypothesizing what acoustic characteristics (e.g., tempo, complexity, mood) defined the emerging clusters.

Outlier Detection: I identified any songs that sat far outside the main data cloud, flagging them as potentially unique tracks that might skew clustering algorithms.

2. 🧠 Machine Learning: Unsupervised Clustering

Based on the EDA, the project moved to unsupervised clustering to group songs that share similar acoustic profiles.

Model Selection: I selected the K-Means Clustering algorithm due to its efficiency and effectiveness in partitioning a well-defined dataset into distinct, non-overlapping groups.

Determining Optimal K: A crucial step was determining the optimal number of clusters (K). I employed the Elbow Method (using Within-Cluster Sum of Squares, or WC-SS) and Silhouette Analysis to objectively find the number of clusters that maximized compactness and separation.

Result: This analysis yielded an optimal K (e.g., K=4 or K=5), suggesting that the 61 songs naturally fall into a specific number of distinct moods/styles.

Model Evaluation: Since this is an unsupervised task, evaluation focused on internal metrics:

Silhouette Score: Used to measure how similar an object is to its own cluster compared to other clusters.

Inertia (WC-SS): Used to assess cluster tightness.

3. 💾 Model Serialization & Application

The successful clustering model was then transitioned into a practical application, fulfilling the project's recommendation system goal:

Model Persistence: The final K-Means model was serialized (using pickle or joblib) to ensure the clustering logic could be consistently used without retraining.

Deployment: The serialized model was loaded into a simple interactive dashboard (e.g., Streamlit or Flask).

Recommendation Logic: The dashboard was designed to take a student's historical "favorite" song(s) as input, use the model to find the cluster of that song, and then recommend other songs belonging to the same cluster—thus providing cross-cohort, acoustically similar music suggestions.

Skills Demonstrated

Unsupervised Learning: Expertise in K-Means Clustering for deriving structure from unlabeled data.

Dimensionality Reduction: Effective use of PCA for feature compression and visualization of high-dimensional embeddings.

ML Pipeline: Full-stack execution from EDA to model training, evaluation, serialization, and deployment readiness.

Domain-Specific Feature Handling: Working effectively with non-traditional, complex features (Music2Vec embeddings).

Business Translation: Converting an abstract analytical task into a tangible tool for improving student engagement.
