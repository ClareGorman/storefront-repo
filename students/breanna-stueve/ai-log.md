AI Log: MN Corn - Should there be an increase in storage before the next harvest?

AI Tool Used: Claude AI Prompt 1: Build one self-contained HTML file that answers this question for a Minnesota agriculture supply chain, for my digital supply chain class: [Should our grain supply co-op increase its corn storage capacity for next harvest, based on how Minnesota corn production has trended in recent years?]. Use this data source: [quickstats.nass.usda.govquickstats.nass.usda.gov]. The fields I need are: [county/year/commodity/value/state]. Add a dropdown or slider to filter by [Year] and a chart that updates when I change it. Add comments that explain, in plain English, where the data comes from and where it is stored.

How I checked:

The AI went outside the scope of sources to use, and went to a radio station's site to receive more information. I had to cross reference data and information to ensure accuracy.
Cross reference my CSV insert and the spreadsheets AI pulled to add to the information and summary side of MN corn.

What went wrong:

I first downloaded the wrong dataset. My CSV was a Crop Progress report (week ending Nov 1, 2026), which only shows what percent of the crop is harvested. It doesn't show how much corn was produced, so it couldn't answer my storage question.
Instead of loading my CSV, the AI typed the production numbers directly into the code, copied from NASS PDF reports. Three of the years (2021, 2022, 2024) are rounded to the nearest 10 million bushels. The assignment warns that round numbers can mean made-up data, so I had to check them against NASS myself.
The first version didn't meet the requirement to load from a saved copy of the data, so I downloaded the county production CSV and had the AI change the page to load it.
AI Log: Final Project (Deliver Pillar)

AI tool used: Claude AI
Project: Gucci Gang storefront for a Minnesota corn supplier (Source link). My pillar is Deliver.
Note: When I asked for small wording changes several times in a row (simpler, shorter, less formal), I grouped those into one line instead of listing each one.

Checkpoint A: Capability and Metric (Nov 24–30)

Prompt 1: I asked for help drafting Checkpoint A: my SCOR pillar, one metric, a real company that improved that metric with a digital system, and the source URL.

AI response: A draft using the Plan pillar, forecast accuracy, and Danone with ToolsGroup software.
What I did: Rejected it. My pillar is Deliver, not Plan, and the Danone source was ToolsGroup's own marketing page.

Prompt 2: I asked for an agriculture example, then a Deliver example, then a Minnesota company.

AI response: Church Brothers Farms (ThroughPut AI), Emami Agrotech (SAP), Farmers Business Network (Supply Chain Dive), and Cargill (FourKites).
What I did: Chose Farmers Business Network (FBN). Supply Chain Dive is an independent news site, and the article reports a delivery result. I rejected the others because their sources were vendor pages, and the Cargill page didn't show an improved metric.

Prompt 3: I asked for help writing my Checkpoint A answers and how to open a pull request.

AI response: Draft answers, a row for the CSV file, and step-by-step GitHub instructions.
What I did: Added my row to dashboard/metrics.csv through my own pull request (#4).
Independent Source Research (Nov 30)

Prompt 4: I asked AI to find a non-vendor source for FBN's delivery result.

AI response: Every source it found traced back to FBN itself (a press release and an interview with an FBN manager).
What I did: Labeled the 3-day number as "company-reported" on my dashboard row and my page.
Checkpoint B: Dashboard Row (Dec 1–2)

Prompt 5: I asked what goes in the incumbent, our value, and target columns, and whether each needs a source.

AI response: An explanation of each column and an APQC benchmark showing about 8 days for companies that process orders mostly by hand.
What I did: Changed my target from 3 days to 5 days. Our home page promised 5 business days, and FBN ships farm supplies, not bulk corn, so 3 days wasn't realistic for us. I also named both limits in my answer: the benchmark covers all industries, and FBN's number is self-reported.

Prompt 6: I asked why our dashboard file showed an error.

AI response: One teammate's row had been pasted twice (19 columns instead of 10).
What I did: Told my teammate, who fixed it.
Session Work (Dec 2–10)

Prompt 7: I asked for help with the AI agent exit slip (three weekly tasks, ranked, and the bottleneck).

AI response: Order replies, truck scheduling, and invoicing. It ranked order replies first and named truck scheduling as the bottleneck.
What I did: Kept the point that the easiest task to automate is not the bottleneck.

Prompt 8: I asked for a credible source on switching costs between companies.

AI response: Four options: Target Canada (MPR News), Hershey's system failure, and two grain data standards articles.
What I did: Chose Target Canada because the reporter interviewed about 30 former employees.

Prompt 9: I asked for a draft of our team's switching-risk notes for the pitch.

AI response: A draft that used Target Canada as an example of a failed switch.
What I did: Removed the Target Canada example because I didn't want our pitch to put down another company. Kept the switching timeline (setup, test order, then regular orders).

Prompt 10: I asked for help with the Session 10 claim check.

AI response: Answers based on the example claim "Our smart factory cut downtime 40%."
What I did: Asked if it sounded like my own writing. AI said it was more polished than a 5-minute class answer and suggested I rewrite it in my own words.
Checkpoint C: Capability Page (Dec 3–13)

Prompt 11: I asked for a draft of my capability page and the HTML code for it.

AI response: An HTML page with the six required sections.
What I did: Asked for simpler wording a few times, then added it to students/breanna-stueve/index.html.

Prompt 12: I asked how to answer the buyer objection from my Session 9 review.

AI response: The main objection was that FBN's 3 days is self-reported and comes from farm supplies, not corn.
What I did: Changed my claim from "every order" to "most orders within 5 days," added a note that harvest delivery dates are confirmed when the order is placed, and added a table that labels FBN's number as company-reported.

Prompt 13: My team said my page didn't match theirs and suggested adding something interactive, so I asked AI to update it.

AI response: A new version in our team's style with a delivery planner that compares 8 days and 5 days for any order date.
What I did: Checked that every number on the page matches my dashboard row (8, 3, and 5).

Prompt 14: I asked for help turning my teammate's capability page from a markdown file into HTML.

AI response: HTML for her page and links to her live pages.
What I did: Opened the links and found her data page link was broken because the file had been renamed, so we used the new name. She found a new Walmart source, and we removed the tracking code from the end of that link.
Pitch Preparation (Dec 13–15)

Prompt 15: I asked for my 2-minute Deliver script, a script for our Ask slide, and possible questions with answers.

AI response: Both scripts, a study guide with screenshots of my page, a printable script with scroll cues, and practice questions.
What I did: Asked for several changes: simpler and less formal wording, no "Monday to Saturday" example, no lines that criticize other suppliers, no "try us out," the full name "American Productivity and Quality Center" instead of APQC, and a shorter script that fits under 2:15.

Prompt 16: I asked AI to quiz me with practice questions.

AI response: Three questions, with feedback after each answer.
What I did: Answered in my own words first. The feedback reminded me that the dispatcher makes the final decision (the system only recommends) and that my early warning signal is the USDA forecasts on my data page.
AI Errors I Caught
It overstated the source. The AI's first claim said "every confirmed corn order delivered within 3 days," but the Supply Chain Dive article says FBN delivered most orders in 3 days or less. How I checked: I compared the claim with the article's wording and changed it to "most orders within 5 days."
It used the wrong percentage. The first pitch script said 5 days was "almost 40 percent" faster than 8 days. How I checked: 8 − 5 = 3, and 3 ÷ 8 = 37.5%, so I changed it to "about 37 percent" to match my page.
It gave the wrong year. The AI wrote that Walmart's mango test was from 2017. How I checked: The case study page says it was announced in October 2016, so we removed the year.
It gave a broken link. A data page link the AI gave returned a 404. How I checked: I opened the link, then compared it with the file names in GitHub.
