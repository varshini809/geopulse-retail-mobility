# GeoPulse: Review Q&A Notes (Power BI and Team Lead)

Owner: Varshini (team lead, Power BI)
Short answers in simple English, based on my real work.
If I do not know an answer I will say: "I am not sure. I will check and reply."

## Power BI
**Q: How did you get the hour of the day?**
A: I made a column with the HOUR function on the timestamp column.

**Q: How did you make the part of the day?**
A: I used a SWITCH formula on the hour. 5 AM to 12 PM is Morning, 12 to 5 PM
is Afternoon, and the rest is Evening / Night.

**Q: What is Total Unique Devices?**
A: It counts each device id once, with DISTINCTCOUNT. It is 2,000.

**Q: How is Average Pings per Device calculated?**
A: Total pings divided by unique devices, with the DIVIDE function.
50,000 divided by 2,000 is 25.

**Q: How did you find the Peak Hour?**
A: A measure picks the hour with the highest ping count, using TOPN.
The result is 8, so 8 AM.

**Q: What is the Overlap Share of A?**
A: Devices near both stores divided by all devices near STORE_A.
It shows how many STORE_A visitors are also near STORE_B.

**Q: Why did you use a dark theme?**
A: It makes the cards and charts easy to read, and the accent colours show
the peak hours clearly.

## Data and results
**Q: Why mock data?**
A: Real phone location data is private, so our team created fake data.

**Q: What is the main finding?**
A: Traffic peaks at 8 to 9 AM and at 5 PM. STORE_A and STORE_B are about
354 m apart, so their areas overlap a lot.

**Q: Does this prove the new store will take customers?**
A: No. Overlap of visitors is not proof of lost sales. It is one input for
the decision.

**Q: What are the limits?**
A: The data is mock and covers one day. The 500 m area is a straight-line
distance, so it is approximate.

## Team lead
**Q: What did you do as team lead?**
A: I created the repository and branches, split the tasks with due dates,
asked for status, checked commits, and built the dashboard.

**Q: What was your challenge?**
A: I was on leave for some days. I restarted on 21 Nov and gave the team new
due dates.

**Q: What is pending?**
A: Items still open in our task list. I will name them clearly and honestly.
