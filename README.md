# California Housing Crisis Reddit Data Collection

##  Assignment Overview:
This project builds a Python application that connects to the Reddit API to collect, process, and store social media data related to the **California housing price crisis**. The goal is to demonstrate the ability to securely manage API credentials, interact with Reddit through the PRAW library, and prepare a clean dataset for future analysis.

##  Objective:
To collect posts discussing housing affordability, home prices, and rental costs across major California subreddits and export them into a structured CSV file.

## How to Run:

## (a) Prerequisites
- Python **3.8+**
- Reddit Developer Account with an API app created at [https://www.reddit.com/prefs/apps](https://www.reddit.com/prefs/apps)
- Installed libraries (praw, python-dotenv, pandas)
## (b) Installation
Install all required dependencies by running:
```bash
pip install -r requirements.txt
```
## (c) Requirements
praw
python-dotenv
pandas
## (d) Configuration
Create a file named `reddit_api.env` in the same directory with your Reddit credentials. This file securely stores your API information.

REDDIT_CLIENT_ID=your_client_id_here
REDDIT_CLIENT_SECRET=your_client_secret_here
REDDIT_USERNAME=your_reddit_username
REDDIT_PASSWORD=your_reddit_password
REDDIT_USER_AGENT=msba212-fall2025/1.0 by your_reddit_username

## (e) Execution
Open `reddit_code.ipynb` in Jupyter Notebook and run all cells.

Alternatively, can run the script directly using:
```bash
python reddit_code.py
```

```python
if __name__ == "__main__":
    subreddits = ["California", "SanFrancisco", "Sacramento"]

    collector = RedditCollector(
        subreddits=subreddits,
        client_id=client_id,
        client_secret=client_secret,
        username=username,
        password=password,
        user_agent=user_agent
    )

    collector.fetch_hot_posts(limit=50)
    collector.search_posts(query="California housing crisis", limit=40)
    collector.save_to_csv("reddit_california_housing.csv")
```

## Output Result:
The final dataset file `reddit_california_housing.csv` contains 269 posts and 14 columns.

| Column | Description |
|--------|--------------|
| title | Full title of the Reddit post |
| score | Net upvotes (upvotes - downvotes) |
| upvote_ratio | Ratio of upvotes to total votes |
| num_comments | Number of comments on the post |
| author | Reddit username of the post’s author |
| subreddit | Subreddit where the post was published |
| url | External URL or media link |
| permalink | Permanent Reddit link |
| created_utc | Timestamp of post creation |
| is_self | True if text-only post |
| selftext | Post body (truncated to 500 characters) |
| flair | Category tag or flair if available |
| domain | Domain name for linked content |
| search_query | Search term used to find the post (if applicable) |

## Summary of collected data:
- Total posts collected: 269
- Subreddits: r/California, r/SanFrancisco, r/Sacramento
- Search keyword: "California housing crisis"
- Duplicates removed: 1
- Output file: reddit_california_housing.csv

## Learning Outcomes
- Connected to Reddit API securely using environment variables.
- Implemented an Object-Oriented Python class for data collection.
- Collected and analyzed Reddit posts related to the California housing crisis.
- Handled missing values and removed duplicates.
- Exported a clean dataset ready for analysis.

## Folder Structure
HW-Reddit API Data-CA-Price Crisis/
│-- reddit_code.ipynb             # Jupyter Notebook
│-- reddit_api.env                # Environment file 
│-- requirements.txt              # List of dependencies
│-- README.md                     # Project documentation
│-- reddit_california_housing.csv # Output dataset

Note: Do not upload reddit_api.env to GitHub; it contains private credentials.
