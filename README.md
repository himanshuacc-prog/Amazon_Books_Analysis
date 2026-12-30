# Amazon Top 50 Bestselling Books Analysis (2009-2019)

An analysis the Amazon Top 50 Bestselling Books list from 2009 to 2019 using Python. The goal was to find out what kinds of books made the list, which authors showed up most, and how ratings, reviews, and prices compare.

Dataset: [Kaggle link](https://www.kaggle.com/datasets/sootersaalu/amazon-top-50-bestselling-books-2009-2019)

## Files

```
Amazon_Books_Analysis/
├── Amazon_books.csv   # The dataset
├── analysis.ipynb     # The notebook with all the code
├── README.md
└── .venv/             # Virtual environment (not uploaded to GitHub)
```

## How to Run It

1. Create the virtual environment: `py -m venv .venv`
2. Activate it: `.\.venv\Scripts\Activate.ps1`
3. Install the libraries: `python -m pip install pandas numpy matplotlib seaborn jupyter ipykernel`
4. Open `analysis.ipynb` and select the `.venv` kernel.

## The Data

The file has 550 rows and 7 columns: Name, Author, User Rating, Reviews, Price, Year, and Genre. Each year has 50 books on the list, for 11 years.

## Cleaning the Data

- There were no missing values.
- There were no exact duplicate rows.
- Many books appear in more than one year. I kept these because a book can stay on the list for several years. That leaves 351 different books.
- Three books appeared twice in the same year with different prices: *The Fault in Our Stars* (2014), *The Help* (2011), and *Unbroken* (2014). The file doesn't say why, so I kept the first row for each. That leaves 547 rows. Because I picked the first price arbitrarily, the prices for these three books aren't certain.
- Ratings, reviews, and prices almost never change from year to year for the same book. Only one rating, one review count, and nine prices changed. So this data is a snapshot, not a record of how books changed over time.

## What I Found

- Genre: Non Fiction makes up more of the list. It has 309 of the 547 rows and 191 of the 351 different books. It had the larger share in 10 of the 11 years. Fiction was ahead only in 2014.
- Genre over time: Non Fiction's share went up and down between 42% and 66%, with no clear trend.
- Authors: Jeff Kinney has the most different books on the list (12). Rick Riordan is next with 10.
- Reviews: 'Where the Crawdads Sing' has the most reviews, 87,841. Newer books have had less time to collect reviews, so this isn't a fair comparison for every book.
- Price and rating: There is almost no relationship between them (correlation of -0.035).
- Rating by genre: Fiction averages 4.62 and Non Fiction averages 4.60. That difference is too small to matter.
- Lowest ratings Ratings go from 3.3 to 4.9. The lowest-rated books include 'The Casual Vacancy', 'Go Set a Watchman', and 'Fifty Shades of Grey'.

## Limitations

- Because most books have one fixed rating, review count, and price, I can't tell how most books changed over time.
- The prices for the three double-listed books aren't certain.
- The year-to-year changes in genre are small, and I haven't tested whether they're bigger than chance.
- Reviews are a single snapshot, so older and newer books aren't directly comparable.

## What's Next

- Test whether the genre changes from year to year are bigger than chance.
- Make charts for ratings, reviews, and prices by year.