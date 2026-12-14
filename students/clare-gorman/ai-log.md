AI Log – Minnesota Corn Production Dashboard

AI Tool Used: Claude
Prompts
Build a self-contained HTML webpage for my University of St. Thomas supply chain class.

My decision question is: "How has Minnesota corn production changed over time, and how can grain suppliers use this information to plan their inventory?"

Use my downloaded USDA NASS Quick Stats CSV file containing Minnesota corn production measured in bushels.

Create a chart showing corn production by year and a dropdown that lets me select a year. Make the chart update when the selection changes.

Use real values from my CSV, not made-up data. Explain where the data comes from, where it is stored, and how it is filtered. The finished webpage must work using a saved local copy of the data, without contacting USDA.
What Went Wrong

Claude had trouble reading my original Numbers file because it was not in CSV format. It had to extract the data and convert it into a usable CSV file.

How I Checked It
I checked the 2024 final Minnesota corn production figure of 1,345,020,000 bushels against the original USDA data. I also tested the year dropdown in Chrome to make sure the chart and production figures updated correctly.



What I Learned

I learned that AI can help create a webpage, but I still need to check the data and test the webpage to make sure everything works correctly.
## Additional AI Tool Used: ChatGPT

### Prompts
- What else do I need to do for the assignment?
- What do I need to fix about the working webpage and stored data?
- What do I need to change in the code to fix this?
- It ends at line 150 instead of lines 169–173.
- Is this correct?
- What line?

### What Went Wrong
My original webpage used data embedded directly in the HTML instead of loading the saved CSV file. ChatGPT helped me identify this issue. While editing the code, I accidentally left duplicate script tags and two lines that loaded the data, which needed to be removed. The original line numbers also changed as I edited the code.

### How I Fixed It
I updated the HTML to load the saved mn_corn_production.csv file directly from my GitHub folder. I also removed the duplicated code and updated the comments explaining where the data is stored.

### How I Checked It
I committed the updated code to GitHub and opened my published webpage in Chrome. I tested the year dropdown and confirmed that the chart and production figures changed when I selected a different year.

### What I Learned
I learned that just because a webpage displays correctly does not mean it is retrieving its data from the correct location. I also learned how important it is to understand and test AI-generated code instead of assuming it works correctly.

## Additional AI Use – Final RETURN Capability and Team Dashboard

### AI Tool Used: ChatGPT

### Prompts

- How can I develop a capability for the RETURN pillar?
- How can I improve my capability page?
- Why does my dashboard show a nearly invisible green bar?
- Can we fix the percentage and make the dashboard easier to understand?
- Can you rewrite my presentation script and make it sound more like me?
- What else do I need to complete for the final project?

### How I Used AI

I used ChatGPT to help develop my digital lot traceability capability, explain my performance metric, improve my capability page, and prepare my final presentation script. I also used AI to help edit the HTML and JavaScript code for our team dashboard.

### What Went Wrong

One issue was that the original wording made it sound like our firm had already achieved the same traceability performance as Walmart. However, the 2.2-second result came from Walmart's reported mango traceability pilot, not actual performance at our Minnesota corn supply firm.

Another issue was that the dashboard rounded my percentage reduction to negative 100%, and my green performance bar appeared invisible. The numbers were also difficult to understand because they were displayed entirely in minutes.

### How I Fixed It

I revised my capability page to explain that Walmart's results were used as a benchmark and that our two-minute target has not yet been proven at our firm.

I also updated the dashboard to display the incumbent benchmark in days, modeled performance in seconds, and our target in minutes. I added a disclaimer explaining the modeled results and the minimum bar width used for visibility.

### How I Checked It

I compared the dashboard values with the numbers on my capability page and checked the time conversions. I submitted my changes through pull requests #25 and #26, which were reviewed and approved by a teammate before being merged.

I also opened the published dashboard in Chrome and verified that my updated numbers appeared correctly and that my teammates' cards appeared unchanged.

### What I Learned

I learned that AI can help with research, coding, and communicating information, but it can also make results sound more certain than they actually are. It is important to distinguish between real-world examples, modeled performance, and actual company results.

I also learned that presenting accurate data is not enough if the buyer cannot easily understand it. Making the dashboard clearer helped communicate the value of digital traceability without changing the underlying data.
