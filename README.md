# Movie_recommendation_system
Dataset
Source: MovieLens 100K Dataset (Kaggle – prajitdatta)
Files Used:
u.data → User ratings (userId, movieId, rating, timestamp)
u.item → Movie metadata (movieId, title, …)
Dataset path on Kaggle:
/kaggle/input/movielens-100k-dataset/ml-100k

Project Workflow
1. Data Loading & Preprocessing
Load ratings and movie metadata.
Create a User-Item Matrix with ratings.
2. User-Based Collaborative Filtering
Compute cosine similarity between users.
Recommend top unseen movies for a user based on similar users.
3. Item-Based Collaborative Filtering (Bonus)
Compute similarity between movies instead of users.
Recommend movies similar to what a user has liked.
4. Matrix Factorization (SVD) (Bonus)
Apply Truncated SVD for dimensionality reduction.
Predict missing ratings and generate recommendations.
5. Evaluation
Evaluate recommendation quality using Precision@K.

Models Implemented
User-Based Collaborative Filtering (UBCF)
Recommends movies by finding similar users.
Item-Based Collaborative Filtering (IBCF)
Recommends movies by finding similar items.
Matrix Factorization (SVD)
Learns latent features of users and movies for better predictions.
Tools & Libraries
Python: pandas, numpy
Scikit-learn: cosine_similarity, TruncatedSVD
Evaluation: precision@k

Results & Insights
User-based CF works well but can be sparse with limited overlaps.
Item-based CF is more stable since movies are rated by many users.
SVD provides smoother predictions and captures hidden user–item relationships.
Future Improvements
Add content-based features (e.g., genres, tags).
Implement hybrid models (mix collaborative + content).
Explore deep learning approaches for recommendation.
Author
Developed by [Tehseen ullah saif] 

