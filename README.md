# Salman Ahmad

Full-stack developer in Calgary, Alberta. I run [AHMXD Technologies](https://ahmxdtechnologies.ca/), where I build web applications for clients. I also run a Linux home lab and document the failures I learn from.

[Portfolio & engineering notes](https://portfolio.ahmxd.net/) · [LinkedIn](https://www.linkedin.com/in/salman-ahmad-6788811b6/)

## Selected work

**[Nitor](https://github.com/InfamousMorningstar/Nitor) · TypeScript, PostgreSQL, Supabase**  
A habit tracker with a database design that keeps each user’s records separate. I used a composite foreign key so a log can only refer to a habit owned by the same user. The repository includes a script to verify that isolation.

**[CDN DayZ](https://www.cdndayz.com/) · Next.js, TypeScript**  
I built a dashboard that helps players decide where and when to join. It combines live server status with historical population trends, forecasts and the mods required to connect.

**[Inter-Freight Auto Sales](https://portfolio.ahmxd.net/) · Next.js, Supabase**  
I built a public vehicle catalogue and an admin portal so dealership staff can manage inventory without editing the website’s code.

## From the home lab

I’m building **LEDGER** to trace network traffic across Docker services. During a 72-hour test, the download totals from two sources differed by 8 GB. The missing bytes matched the data 13 new transfers had already downloaded before the first poll. That finding changed how I account for new transfers between samples.
