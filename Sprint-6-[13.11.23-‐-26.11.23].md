## To-do:

- [ ] Add puppeteer functionality to understand who is active speaker in meeting. (WIP) (Jelizaveta) [commit](https://github.com/Marzuh/teamone/commits/5-Add_puppeteer_functionality_to_understand_who_is_active_speaker_in_meeting)
> - Jelizaveta has developed a code that finds a unique identifier for users who are not speaking. Considering this identifier the file with existing users is periodically updated with the microphone status, indicating whether it is muted or not and incorporates information regarding users' speaking and silent intervals. The system now also generates a separate file only with active users, dynamically displaying who of the users is/are speaking. Information about when and for how long a user was active is currently not displayed. Time-5h.

- [ ] Find an opportunity to track events, HTML changes. (WIP) (Kristina) [commit](https://github.com/Marzuh/teamone/pull/22)
> - Kristina is exploring ways to track live HTML dynamic changes. Two variants have been considered, but they have not yet been adapted to the existing code.

- [ ] Scheduler meetings \ multiple meetings record. (WIP) (Aleksei) [commit](https://github.com/Marzuh/teamone/pull/26)
> - Aleksei is working on recording meetings in the background and adding states to them for better management. The goal is to allow scheduling of meetings and recording multiple meetings concurrently.