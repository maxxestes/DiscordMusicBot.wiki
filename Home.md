### Welcome to the DiscordMusicBot wiki!<br>
This program is the codebase for a JavaScript Node-based discord bot that is able to take commands from users to look up and play music from YouTube and Spotify. It has the ability to play and respond on multiple servers at the same time with no degraded quality. This is done by separating server variables and accessing the server object with a map. The key is the Discordjs.guildID which is sent with every user message by default. In addition, worker threads are used to separate the asynchronous work of looking up the songs on YouTube from the music player to prevent hitching and pauses. <br><br>

### Commands<br>

"/search *title*" - search for a video on youtube with this title.<br>
"/play-spotify *Spotify-playlist-link*" - link any public Spotify playlist to add all the songs to the queue.<br>
"/skip" - Skip the current song.<br>
"/pause" - pause the current song.<br>
"/unpause" - unpause the current song.<br>
"/stop" - clears the current queue and disconnects the bot.<br>
"/show-queue" - Prints the current queue.<br>
"/move-to-front *index*" - moves the song at the given index to the front of the queue.<br>