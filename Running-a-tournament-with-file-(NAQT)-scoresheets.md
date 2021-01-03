## Running the tournament (file scoresheets)

1. Create your tournament server
2. Invite the bot by clicking on [this link](https://discordapp.com/oauth2/authorize?client_id=469025702885326849&scope=bot)
3. Add a role for the bot that gives it the following permissions:
    * Read Text Channels & See Voice Messages
    * Attach Files
    * Embed Links
    * Send Messages
    * Mute Members
4. Create the team roles. The roles must have a prefix in common, like *Team A*, *Team B*, etc.
5. Have the server admin run `!setTeamRolePrefix *prefix*`. For example, if our teams are *Team A*, *Team B*, we would run `!setTeamRolePrefix Team`
6. Assign players to these team roles
7. If you are using bonuses, have the server admin run `!enableBonusesByDefault`. This makes every game use bonuses in the server.
8. For each game
    1. The reader types in `!read` to make the bot start scorekeeping
    2. Follow the instructions in [[Gameplay]] to keep score
    3. When you are ready to create the scoresheet, run `!exportToFile`. The bot will send a message with the scoresheet attached. Download the attachment to get the scoresheet

## Limitations

The scoresheet has the following limitations:
* It will only track up to 28 tossups, and only 24 bonuses. It will currently fail to export if you have read more than 28 questions.
    * You can !undo until you get to tossup 28, then export it
* It will only work for up to 2 teams.
* It will only work as long as each team has 6 players or less.
* Users and servers have a daily export limit. At the time of this writing, users can export 50 scoresheets a day, and 1000 scoresheets can be exported from a server.