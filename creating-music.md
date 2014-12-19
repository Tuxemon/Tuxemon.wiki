# Creating Music
Tuxemon's music is stored in the [Ogg Vorbis](https://en.wikipedia.org/wiki/Ogg) format. This is similar to the MP3 format, only it is completely free. All music shipped with the game can be found in the music folder in `resources/music`. Tuxemon will only accept music that is licensed under [Creative Commons](https://creativecommons.org/).

# Using your music in Tuxemon
You can use your music in Tuxemon by placing it in the `resources/music` directory and [creating an action](map-editor-events) with the action type "play_music" on the map of your choice using [Tiled](http://www.mapeditor.org). Then set the "parameters" of the action to your music file name.

![Screenshot from 2014-08-25 11:44:33](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/6e871f408d/Screenshot_from_2014-08-25_11_44_33.png)
