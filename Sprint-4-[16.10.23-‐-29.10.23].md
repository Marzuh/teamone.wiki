## To-do:

- [x] Getting User Information and User Count (Done) (Kristina, 2 weeks) [commit](https://github.com/Marzuh/teamone/tree/6-add-puppeteer-functionality-to-scrape-participants-data)
> - Developed the ability to retrieve basic user information like nickname and role, and save it to csv file with some interval (current is 10s) to get overview of users in different moments.

- [x] Test current functionality with real meeting (Aleksei 1day, Jelizaveta 1day, Kristina 1day)
> - We tested our existing functionality like video saving, writing by intervals users list to file. The test was successful. We saved an one hour video and file with users logging.

- [x] Check memory usage and prevent memory leakage when saving 1h+ meetings.(Aleksei 2days)
> - Working on optimizing video recording so that it does not heavily load the processor and memory, and the recorded recording does not take up much space.

- [ ] Add puppeteer functionality to understand who is active speaker in meeting. (WIP) (Jelizaveta 3days, Kristina 3days) [commit](https://github.com/Marzuh/teamone/tree/5-add-puppeteer-functionality-to-understand-who-is-active-speaker-in-meeting)
> - Working on a detection of user speech and periods of silence.

- [x] Fixes(Aleksei 2days, Jelizaveta 1day) [commit](https://github.com/Marzuh/teamone/commits/feature/add-server-part-liza)
> - Fixed the login in to teams meetings (there was a problem in chrome site settings permissions