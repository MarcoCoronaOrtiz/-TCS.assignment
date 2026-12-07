Marketing Executive Summary Dashboard (Tableau)

My recreation of the Executive Summary page from the TCS dashboard challenge. I built it in Tableau on a dummy dataset for 2023.

Executive Summary quickview
<img width="1600" height="900" alt="Executive Summary" src="https://github.com/user-attachments/assets/135ca90b-69b0-4b3b-84fb-edefc2e3f02b" />

Video walkthrough: https://drive.google.com/file/d/1nx0sWOXlOPn84CvWIdJY-nfVFiLTkvJb/view?usp=drive_link

What's in this repo
`Marketing_Dashboard.twbx` is the packaged Tableau workbook, with the data inside. It opens in Tableau Public (free) or Tableau Desktop.
`dashboard.png` and `dashboard.pdf` are exports, in case you don't have Tableau installed.
`marketing_dashboard_data_2023.csv` is the dummy data.
`generate_data.py` is the Python script that produced the data.
I could not publish to Tableau Public (it asked me to upgrade), which is why the workbook file is here instead of a live link.

What the dashboard shows
Eight KPI cards: spend, CPM, CTR, CPC, video views, impressions, conversions and conversion rate. Each has the full-year total, a monthly trend line and the change from Q3 to Q4.
Three tables (channel, data source, campaign) with impressions, CTR and the quarter-over-quarter change for each.
A line chart with monthly impressions for each channel.
Five filters at the top (ad set, data source, channel, campaign, date) that control every sheet.

The data
The original screenshot only gave me numbers to copy, and they did not agree with each other. The card says 89K impressions, but the line chart peaks at 12.5M, and a CPM of $405K is not realistic. So I made the data coherent on purpose.
I used an AI assistant to help write a Python script that generates the dataset. It makes one table with a row per day, data source, campaign and ad set:
`date, channel, data_source, campaign, ad_set, spend, impressions, clicks, video_views, conversions`
That is 16,790 rows (365 days, 4 channels, 9 data sources, 10 campaigns, 2 ad sets). Every row starts from impressions, then applies a CTR to get clicks, a conversion rate to get conversions and a CPM to get spend. That is why the numbers match across all the widgets.
I also built a few stories into the data so there was something to analyze: a Paid Search spike in July and August, a Paid Social push in June, StackAdapt's CTR slowly dropping through the year (ad fatigue), and LinkedIn being expensive with low volume.
The first run of the script was off. Small values were being rounded down to zero (Organic had almost no conversions) and Paid Search clicks were far too cheap. The script was fixed (random rounding, a higher search CPM) before I used the data.

What I did in Tableau
Loaded the CSV and checked that `date` was read as a date (16,790 rows).
Created CTR, CPC, CPM and conversion rate as calculated fields (sum divided by sum), so they stay correct at any level. Averaging row-level ratios would weight small rows too much.
Built the KPI totals with an `EXCLUDE` calculation, so the big number in each card is the true total and still responds to the filters.
Compared Q4 with Q3 for the change figures. The data only covers one year, so there is no previous year to compare with. The red and green arrows come from two small text fields per card, and I flipped the colors for CPM and CPC because a cost going down is good.
Built the tables with Measure Names and Measure Values, then combined everything on one dashboard.

Problems I ran into
Month names showed up in Spanish because of my computer's locale. I made an English month label field instead.
The last week of the year has a single day, so the weekly trend line crashed at the end. I switched the trend lines to months, which also looks cleaner.
Ratio fields show as AGG in Tableau, and mixing them with raw sums gives errors. I had to build each Q3 and Q4 comparison from raw sums.
The text fields for the arrows came out as counts at first, so a stray "0" showed up in the cards. I fixed it by changing how the field was aggregated.
The impressions column lost its number format and showed decimals in the tables.
I tried to shade the Impressions and CTR columns like the original, but could not get it working in time, so the tables are plain.

What the data says
The data is generated, so these patterns were designed in. I read them the way I would read real data.
Conversions are down 26.3% from Q3 to Q4, while impressions are down only 8.4%. Paid Search impressions fell 33.6%, and all three Paid Search campaigns, Google Search Ads 360 and Bing show the same drop of about a third. Paid Search converts better than the other channels, so losing volume there hurts more.
CPM (down 17.5%) and CTR (down 16.9%) both fell, but inside each channel CTR barely moved (Paid Search -0.5%, Paid Social +0.9%, Programmatic -2.8%). The blended figures fell because the mix shifted away from Paid Search, not because the ads got worse.
CPC is flat at about $1.33 (down 0.8%), so clicks did not get more expensive.
StackAdapt's CTR is down 9.6%, the biggest fall in any data source. That is where I would look at creative first.
LinkedIn Ads has only 4.2M impressions and a 0.72% CTR, so it is expensive for what it delivers.

What I would do with more time
Shade the Impressions and CTR columns, and use a dark purple frame like the original.
Compare against a real previous period instead of Q3 against Q4.
Add a note on each card explaining what the arrow compares.
