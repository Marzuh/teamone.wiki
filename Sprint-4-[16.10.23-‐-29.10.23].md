## To-do:

- [x] Getting User Information and User Count (Done)
> - We developed the ability to retrieve basic user information like nickname and role, and save it to csv file with some interval (current is 10s) to get overview of users in different moments.

- [x] Test current functionality with real meeting
> - We tested our existing functionality like video saving, writing by intervals users list to file. Test was succeseful. We saved a one hour video and file with users logging

- [ ] Check memory usage and prevent memory leakage when saving 1h+ meetings. (WIP)
> - We are working on optimizing video recording so that it does not heavily load the processor and memory, and the recorded recording does not take up much space

- [ ] Add puppeteer functionality to understand who is active speaker in meeting. (WIP)
> - We are working on understanding when the user is silent and when he speaks.

- [x] Fixes
> - We fixed the login in to teams meetings (there was a problem in chrome site settings permissions)