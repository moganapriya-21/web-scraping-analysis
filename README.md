# web-scraping-analysis
Web scraping and analysis of two practice sites (books and laptops) using Python, Requests, BeautifulSoup, Pandas and Seaborn

# Web Data Extraction & Analysis
Two scraping projects using Python (Requests, BeautifulSoup, Pandas, Matplotlib, Seaborn).

## 1. Books (books.toscrape.com)
- Scraped 1,000 books across 50 pages (title, price, rating, availability)
- Cleaned prices and ratings, analyzed price distribution and outliers
- [Notebook](books/Web_Scraping_analysis_Books.ipynb) | [Cleaned data](books/books_cleaned.csv)

![Price distribution](books/images/chart1_price_distribution.png)

## 2. Laptops (webscraper.io test site)
- Scraped 117 laptops across 20 pages (title, price, rating, reviews, specs)
- Extracted RAM, storage, screen size and processor from the description text using regex
- Product lines standardized to brands (e.g. ThinkPad to Lenovo); Packard Bell mapped to Acer (assumption)

**Key findings**
- Average price $909, median $1,103; range $296 to $1,799; no IQR outliers
- RAM is the strongest price driver (correlation 0.78): 4GB avg $482, 8GB avg $1,140, 16GB avg $1,496
- Rating and review count show no meaningful relationship with price (-0.10 and 0.08)
- Acer has the most listings (28) with the lowest average among large brands ($615)

**Limitation:** Practice site with few reviews per product; findings demonstrate the method, not real market behavior.

- [Notebook](laptops/Web_Scraping_analysis_Laptops.ipynb) | [Cleaned data](laptops/laptops_cleaned.csv)

![Price distribution](laptops/images/laptop_chart1_price_distribution.png)
![Price by RAM](laptops/images/laptop_chart5_price_by_ram.png)

## Tools
Python, Requests, BeautifulSoup, Pandas, Matplotlib, Seaborn, Google Colab

## Note
Both sites are made for scraping practice, so scraping is permitted.

## Info
More charts are available in the `books/images` and `laptops/images` folders.
