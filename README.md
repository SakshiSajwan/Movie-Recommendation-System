The Movie Recommendation System is a Python-based project that recommends movies to users based on their preferences. It uses machine learning and similarity metrics to suggest movies that match the user’s taste, helping users discover new content efficiently.

Features

Content-based Recommendation: Suggests movies similar to the ones a user likes.

User-friendly Interface: Simple input-based interface for quick recommendations.

Customizable Dataset: Works with any movie dataset in CSV format.

Scalable: Can be extended to include collaborative filtering or hybrid recommendation methods.

Technologies Used

Python 3

Pandas & NumPy – for data manipulation

Scikit-learn – for feature extraction and similarity calculation

Jupyter Notebook – for interactive development

How It Works

Loads a dataset containing movie titles, genres, and descriptions.

Converts textual features into numerical vectors using TF-IDF Vectorizer.

Computes similarity between movies using cosine similarity.

Returns a list of movies similar to the user’s input.

Installation

Clone the repository:

git clone https://github.com/SakshiSajwan/movie-recommendation-system.git


Install dependencies:

pip install -r requirements.txt


Run the notebook or Python script to start generating recommendations.

Usage

Open Movie_Recommendation.ipynb in Jupyter Notebook.

Enter your favorite movie in the input cell.

Run the notebook to see a list of recommended movies.

Dataset

The project uses a CSV file containing movie titles, genres, and other metadata. You can replace the dataset with your own for personalized recommendations.

Future Enhancements

Implement collaborative filtering for improved accuracy.

Build a web or mobile interface for end-users.

Include movie ratings and user reviews for better recommendations.
