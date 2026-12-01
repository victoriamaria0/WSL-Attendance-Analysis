# What Drives Attendance in the Women's Super League? (2023-24 to 2025-26)

## Question
This project identifies which factors link to bigger crowds at WSL matches. It analyses whether crowd attendance is influenced by matches being played at a club's main stadium compared to smaller grounds, which clubs draw the biggest crowds and whether clubs get more fans at their main stadium. Also, this project explores which day of the week gets the biggest crowds and the growth of each club's attendance between 2023-24 and 2025-26.

## Data
- **Source:** FBref, Women's Super League Scores & Fixtures
- **Seasons:** 2023-24, 2024-25 and 2025-26
- **Number of matches:** 396
- **Clubs:** 14
- **Venues:** 30
- **Tool:** Google Sheets ([view the spreadsheet](https://docs.google.com/spreadsheets/d/1-0v5qcu6cpU762y_8zDBBqZTbhZSP1Am-yoEawRm-14/edit?usp=sharing))

## Cleaning steps
- Added a Season column to label each match before combining.
- Combined three seasons into one table.
- Removed repeated header rows and empty rows, and deleted the empty Notes column after checking it for postponed matches.
- Checked that team names are consistent.
- Checked that attendance has no blanks and is stored as numbers.
- Fixed a venue spelled two ways (The American Express Stadium).
- Created a Venues lookup table and labelled each match as Main or Smaller stadium using a VLOOKUP formula.
- Kept the original season tabs unchanged as a raw-data backup.

## Analysis
The pivot tables:
- **Stadium Analysis:** This pivot table compares the average attendance at main stadiums vs smaller stadiums.
- **Club Analysis:** This pivot table compares each club's average attendance at main vs smaller stadiums.
- **Day Analysis:** This pivot table compares average attendance by day of the week, split by the type of stadium. I added a Day Number column, so the days appear in order from Monday to Sunday.
- **Growth Analysis:** This pivot table shows each club's average attendance per season. I calculated growth % from 2023-24 to 2025-26 and ranked clubs with the RANK function. Only the 11 clubs present in all three seasons were included.
- **Charts:** A column chart comparing main and smaller stadiums, and a sorted diverging bar chart showing each club's attendance growth.

## Key findings
- **Main vs smaller stadiums:** Matches at main stadiums averaged 13,841 fans compared with 2,969 at smaller stadiums, about 4.7 times as many.
- **Club differences:** Arsenal Women played 26 out of 33 home games at the Emirates Stadium, averaging 38,215, about 10 times their smaller stadium crowds (3,595). Leicester City Women, on the other hand, played 32 of 33 home games at the King Power Stadium but averaged only 2,848. This shows that a big stadium on its own does not guarantee big crowds, and a club also needs an established fanbase to fill it.
- **Growth and ranking:** Everton Women's average attendance between 2023-24 and 2025-26 grew 144%, which is the biggest rise across all clubs in the Women's Super League, whereas Manchester United had the biggest fall (-43.6%). Although Everton Women improved their attendance, the league's attendance stayed flat overall, from 7,397 in 2023-24 to 7,372 in 2025-26.
- **Day of the week:** Sunday had the most matches across the three seasons (283 of 396). However, Saturday matches at main stadiums had the biggest crowds, averaging 18,720 compared with 11,900 at main stadiums on Sundays. This suggests that clubs could consider scheduling bigger games on Saturdays.

## Charts

![Main vs Smaller stadiums](WSL_Main_vs_Smaller_stadiums.png)

**Main vs Smaller column chart:** This chart compares the average attendance at Women's Super League matches played at main stadiums vs smaller stadiums, across all three seasons (2023-24 to 2025-26).

<img width="600" height="371" alt="WSL_Attendance_Growth_by_club png" src="https://github.com/user-attachments/assets/8008ede3-fe06-414b-b017-91d0c1fa8cec" />

**Attendance growth by club diverging bar chart:** This chart illustrates each club's change in average home attendance between 2023-24 and 2025-26. The clubs are sorted from biggest rise to biggest fall, with green for growth and grey for decline.

## Who could use this?
Clubs and league organisers could use these findings by moving high-profile matches, such as Arsenal vs Chelsea or derbies like Everton vs Liverpool and Manchester United vs Manchester City, to their main stadiums. Playing these matches on Saturdays could also boost attendance in the WSL. However, clubs should build their fanbase before moving to a big stadium full-time, as Leicester City Women's low crowds at the King Power Stadium show.

## Limitations
- **Small samples:** Some averages come from only 1-2 matches, such as London City Lionesses at a main stadium (1 match) and Leicester City Women at a smaller ground (1 match). The averages for Monday, Tuesday and Thursday also come from 1-2 matches each. This means these averages may not be reliable.
- **Big fixtures moved to main stadiums:** Clubs often move their biggest games, such as derbies or matches against Arsenal or Chelsea, to their main stadium. This means part of the attendance gap may be due to which matches are played there, not just the stadium itself.
- **Clubs not in all three seasons:** Growth is based only on the clubs present in all three seasons (11 of 14) and compares only the first and last seasons.
- **Days left out of the chart:** I did not create a chart for the day of the week because most days had too few matches to compare fairly. Instead, the day finding focuses on Saturday and Sunday, which had the most matches.

## Next steps
To take this project further, I could:
- Test the confounding factor by comparing main stadium crowds for big opponents vs other opponents.
- Add more data by including the 2026-27 season.
- Redo the analysis in SQL.
