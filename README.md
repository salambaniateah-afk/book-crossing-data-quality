# Book-Crossing: Data Quality and Big Data Processing

Semester project for CIS 601 Fundamentals of Data Science, University of Tabuk.

The project uses the Book-Crossing dataset in two ways:

- **Track A: Big data processing.** Three jobs (an aggregation, a join and a top-N) written in Hadoop MapReduce, PySpark and pandas, timed on the data at 1x, 5x and 10x its size.
- **Track B: Data quality assessment.** The raw data is scored on five quality dimensions and ten validation rules, then a simple result (mean rating per age group) is recomputed under four cleaning options.

## Data

Three linked tables, collected from the Book-Crossing community in 2004:

| File | Rows | Contents |
|---|---|---|
| `data/Books.zip` | 271,360 | ISBN, title, author, year, publisher |
| `data/Users.zip` | 278,858 | user ID, location, age |
| `data/Ratings.zip` | 1,149,780 | user ID, ISBN, rating from 0 to 10 (0 means no score) |

The files are zipped to fit GitHub's upload limit; pandas reads them directly.

**Source:** [Book Recommendation Dataset on Kaggle](https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset), originally from Ziegler, C.-N., McNee, S. M., Konstan, J. A. and Lausen, G. (2005). *Improving recommendation lists through topic diversification.* Proceedings of WWW 2005.

## How to run

Open the notebook in Google Colab and choose Runtime > Run all. The data is read from this repository, so no setup is needed.
