# Group 8: Olympic Medals
 
A data science final project that scrapes Wikipedia's all-time Olympic medal table, cleans the data and visualises it.
 
## Questions we explore
- Which countries have won the most medals in the Summer, Winter and combined Games?
- How does counting historical (precursor) teams change the rankings?
- Which countries most often finished first in the medal table?
 
## Method
1. **Scrape** the tables with `requests` and `BeautifulSoup`.
2. **Clean** the numbers and country names with `pandas`.
3. **Describe** the data with summary statistics.
4. **Visualise** it with `matplotlib` and `seaborn`.
 
## How to run
```bash
pip install -r requirements.txt
jupyter notebook Group8_Finalproject.ipynb
```
Then choose **Restart & Run All**. An internet connection is needed.
 
## Output
Running the notebook creates cleaned CSV files and some chart images in the same folder.
 
## Limitations
- Tables are selected by their position on the page, so changes to Wikipedia may break the scraper.
- The "Factor of Success" heatmap uses a small hand-entered sample and does not show causes of success.
 
## Data source
[All-time Olympic Games medal table, Wikipedia](https://en.wikipedia.org/wiki/All-time_Olympic_Games_medal_table), available under CC BY-SA.
 
## Team
Group 8, AMS Department, Institute of Technology of Cambodia
 
| Name | ID | Responsibility |
| --- | --- | --- | 
|Rith Theary | e20231141 | Lead the project, Coding |
|Roeurn Phannet | e20230799 | Wrote Report on code markdown and Latex, Slide Presentation |
 