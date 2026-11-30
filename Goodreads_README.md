# Goodreads Book Reviews Dashboard

An interactive Power BI dashboard that explores popularity, genres, authors and reader behaviour in a sample of Goodreads reviews.

!\[Popularity \& Controversy](screenshots/popularity.png)

## Project Overview

* **Total ratings analysed:** 932K
* **Sampled reviews:** 961K
* **Average helpful votes per review:** 1.13
* **Pages:** Popularity \& Controversy, Genres, Authors \& Time, Reviews

> \\\*\\\*Data note:\\\*\\\* The data is a sample of reviews, not all Goodreads ratings. Reviews with no matching book (about 3%) are excluded from the book-level pages.

## Business Questions \& Answers

### 1\. What are the most popular books and authors? What about the most controversial?

**Most popular authors (total ratings):**

|Author|Total Ratings|
|-|-|
|Sarah J. Maas|11,441|
|Cassandra Clare|9,286|
|J.K. Rowling|8,257|
|Rick Riordan|8,243|
|Richelle Mead|7,926|

**Most popular books (total ratings):** The Fault in Our Stars (2,660), Divergent (2,648), The Hunger Games (2,271), Fangirl (2,052), Harry Potter and the Cursed Child, Parts One and Two (2,009).

**Most controversial:** Controversy is measured with *rating spread* (how much ratings for a book differ). The books with the highest spread all have small samples, such as *The Book of Ebenezer Le Page* (1.73, 4 ratings) and *Love Slave for Two* (1.71, 15 ratings). Among the highest-spread books, *The Black Witch* (1.67) has the largest sample at 65 ratings, so it is the most reliable example of a divided book. The scatter plot also shows that spread tends to be wider for books with lower average ratings.

### 2\. Which genres have the highest reader engagement? What are their most popular books?

* **Highest engagement (avg helpful votes per review):** poetry (1.62), fantasy (1.27), comics (1.26), romance (1.26), mystery (1.07), young-adult (1.03), fiction (1.02).
* **Highest volume (total ratings):** fantasy (275K), young-adult (238K), fiction (188K), romance (122K).
* **Most-rated books:** Divergent, Fangirl, Harry Potter and the Cursed Child, The Fault in Our Stars, The Hunger Games.

### 3\. Who are the highest-rated authors? How have their works trended by publication year?

**Highest weighted average rating:** J.K. Rowling (4.5), Marissa Meyer (4.3), Sarah J. Maas (4.3), then Colleen Hoover, Leigh Bardugo, Brandon Sanderson, Jennifer L. Armentrout, Rick Riordan and Cassandra Clare (4.2 each).

**Trend by publication year:** \[Add 1-2 sentences describing what the "Weighted Avg Rating by Publication Year" line chart shows.]

### 4\. Do longer reviews get more "helpful" votes? What about extreme ratings (1 or 5 stars)?

**Yes, longer reviews get more helpful votes.** Average helpful votes by review length:

|Review length|Extreme (1 or 5 stars)|Moderate (2-4 stars)|
|-|-|-|
|Short|1.00|0.68|
|Medium|1.06|0.73|
|Long|1.45|1.05|
|Very long|2.23|1.72|

Extreme ratings earn more helpful votes than moderate ones at every length. By star rating, helpful votes are 1.0 (1 star), 0.8 (2), 0.9 (3), 1.1 (4) and 1.4 (5 stars), so 5-star reviews get the most.

## Key Insights

* Sarah J. Maas leads in total ratings, while J.K. Rowling has the highest average rating.
* Fantasy and young-adult dominate in volume, but poetry readers engage most per review.
* Very long reviews with extreme ratings get more than twice the helpful votes of short ones (2.23 vs 1.00).

## Tools Used

* Power BI Desktop
* Power BI Desktop, DAX, Power Query, Data Modeling, CSV/Excel

## Author

Mohammad Asrafuzzaman Yazdani Razu







## 

