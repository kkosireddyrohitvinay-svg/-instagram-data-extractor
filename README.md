# Instagram Data Extractor

A Python/Jupyter notebook project that parses raw Instagram profile data (scraped as plain text) into clean, structured records and runs basic analysis on them — such as finding the account with the most posts.

## What it does

- Reads raw Instagram profile blocks from a `.txt` file (username, post count, follower count, following count, bio, etc.)
- Splits and cleans the raw text into individual profile "chunks"
- Parses each chunk into a structured dictionary (handles formatted numbers like `1,946` and `681K`)
- Converts the parsed data into JSON
- Runs simple analysis on the dataset, e.g. identifying the profile with the maximum number of posts

## Project structure

```
instagram-data-extractor/
├── instagram_data_extractor.ipynb   # Main notebook: parsing + analysis
├── sample_raw_data.txt              # Sample raw Instagram profile data
├── final_raw_data.txt               # Additional raw Instagram profile data
└── README.md
```

## Data format

Each profile in the raw `.txt` files follows this pattern:

```
username
1,234 posts
5.6K followers
100 following
Display Name
Category
Bio text...
website.com
```

Profiles are separated by blank lines.

## Getting started

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone https://github.com/<your-username>/instagram-data-extractor.git
cd instagram-data-extractor
pip install jupyter
```

### Usage

1. Open the notebook:
   ```bash
   jupyter notebook instagram_data_extractor.ipynb
   ```
2. Run the cells in order. The notebook will:
   - Load the raw text data
   - Split it into individual profile chunks
   - Parse each chunk into a structured record
   - Convert all records to JSON
   - Find and print the profile with the maximum number of posts

## Example output

```python
{
    "username": "hsr_startup_stories",
    "no_of_posts": 980,
    "no_of_followers": 22.4,
    ...
}
```

## Possible next steps

- Extend parsing to handle more edge cases in raw data formatting
- Add more analysis functions (e.g. top N by followers, average engagement)
- Export results to CSV/Excel
- Add visualizations (e.g. bar charts of top accounts)

## License

This project is for personal/educational use.
