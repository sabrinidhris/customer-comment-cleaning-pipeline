# customer-comment-cleaning-pipeline
Customer Input Data Cleaning Pipeline

A Python pipeline that turns raw customer comments into clean, analysis-ready text for sentiment analysis or keyword extraction. It reads an Excel/CSV file, cleans the Comment column and saves a cleaned CSV. No machine learning is used, only reliable string operations.

What it does

Each comment goes through eight small, modular functions, in this order:

#	Step	Example
1	Remove HTML tags and decode entities	Good <br /> movie &amp; fun → Good movie & fun
2	Remove URLs and @mentions	@united see http://t.co/x → see
3	Remove emojis	so bad 😡 → so bad
4	Lowercase	GOOD → good
5	Expand contractions	didn't → did not
6	Normalize repeated characters	gooood → good
7	Remove non-alphabetic characters	bad!!! 123 → bad
8	Remove stopwords (NLTK), keeping not, no, nor, never	this is not a good movie → not good movie

Why this order? Contractions are expanded before punctuation is removed (otherwise didn't becomes didn t), HTML is stripped before non-alphabetic characters, and lowercasing comes early so the stopword list matches. Negations are kept so that "not good" never becomes "good".

Output

cleaned_output.csv contains the original columns plus:

Cleaned_Comment: the cleaned text
Clean_Status: Success, Empty after cleaning or Failed
Words_Before / Words_After: word counts
Results

Tested on 5,975 comments (5,000 tweets from Twitter US Airline Sentiment and 1,000 reviews from IMDB 50K Movie Reviews, after removing 25 duplicates):

Processing time: 7.7 seconds (requirement: under 2 minutes)
5,969 cleaned successfully, 6 empty after cleaning, 0 failed
Total words: 321,823 → 166,705 (48.2% reduction)
Example
Before	After
@USAirways over 2 hours and 14 minutes on hold and counting. Thanks for the help! #customerservice #brutal http://t.co/VsKXyAmnom	hours minutes hold counting thanks help customerservice brutal
@AmericanAir that luggage you forgot...#mia.....he just won an oscar😄💝💝💝	luggage forgot mia oscar
@USAirways flight 837 passengers stuck on plane in Philly. Where is the gangway?  We can't hear the pilot	flight passengers stuck plane philly gangway not hear pilot
How to run
bash
pip install -r requirements.txt
jupyter notebook Cleaning_Pipeline.ipynb

Then choose Kernel → Restart & Run All. NLTK downloads its stopword and tokenizer data on the first run.

The data-preparation cell reads the original Kaggle files, which are not included in this repo. To reproduce the sample, download them from Kaggle and update the file paths in that cell, or skip it and use the included raw_comments.xlsx.

Files
File	Description
Cleaning_Pipeline.ipynb	Notebook with all functions, tests, timing and examples
raw_comments.xlsx	Input file (5,975 comments)
cleaned_output.csv	Output with original and cleaned text
Cleaning_Pipeline_Report.docx	Report on the design and logic
requirements.txt	Python libraries needed
Limitations
Repeated letters are not always perfect: sooooo → soo, baaad → baad.
Abbreviations (flt, hrs) are not expanded.
Numbers are removed, so 14 hours becomes hours.
English only.
Data sources
Twitter US Airline Sentiment (Kaggle)
IMDB Dataset of 50K Movie Reviews (Kaggle)

Data belongs to the original dataset authors; see the Kaggle pages for their terms.
