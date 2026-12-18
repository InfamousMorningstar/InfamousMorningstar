<img width="100%" src="./assets/summit.svg" alt="Salman Ahmad — Full-stack developer in Calgary, Alberta">

<p align="center">
  <a href="https://portfolio.ahmxd.net/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://ahmxdtechnologies.ca/"><strong>AHMXD Technologies ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/salman-ahmad-6788811b6/"><strong>LinkedIn ↗</strong></a>
</p>

I build software for the people who use it every day. For Inter-Freight Auto Sales, that meant giving staff a way to list cars themselves. For a gaming community, it meant helping players decide **when to join a server**.

### Selected work

**[CDN DayZ](https://www.cdndayz.com/)** &nbsp; · &nbsp; Next.js / TypeScript  
I combined live player counts with historical trends and six-hour forecasts so players can compare servers before joining. [Explore the code →](https://github.com/InfamousMorningstar/CDNdayz)

**[Nitor](https://github.com/InfamousMorningstar/Nitor)** &nbsp; · &nbsp; TypeScript / PostgreSQL / Supabase  
A habit tracker with a database rule that prevents a log from pointing to another person’s habit. I used a composite foreign key and wrote a [test for account isolation](https://github.com/InfamousMorningstar/Nitor/blob/main/scripts/verify-rls.ts).

**[Safe Haven](https://github.com/InfamousMorningstar/SafeHaven)** &nbsp; · &nbsp; Android / Offline storage  
An animal shelter’s front desk can collect signatures without Wi-Fi. The kiosk saves each waiver as a PDF on the tablet, then clears the form for the next visitor.

### Where did 8 GB go?

While building **LEDGER** for my [ARCTURUS home lab](https://github.com/InfamousMorningstar/project-arcturus), I found a gap between two download counters during a 72-hour test.

<details>
<summary><strong>See how I traced all 8,043,383,822 bytes</strong></summary>

The session counter tracked every byte from the start. My per-transfer calculation measured changes between polls. What if a transfer started between polls?

| Measurement | Bytes |
| --- | ---: |
| Session downloads | 52,230,347,746 |
| Sum of per-transfer changes | 44,186,963,924 |
| **Difference** | **8,043,383,822** |
| First readings for 13 new transfers | 8,043,383,822 |

Those 13 transfers had already downloaded data by the time I first saw them. I’d treated each first reading as a baseline, which left those bytes out of the total. That explained the entire download gap in this test.

</details>
