## Structure

<img src="https://user-images.githubusercontent.com/40106220/41192363-87e77952-6c37-11e8-95ef-a1a0e5fba967.png" width="650" height="500">

This program can be divided into two stages: storing and recognizing user utterance voice, and analyzing and storing time expression.

1. The user utters 'Things to remember' in the program.
2. The recording file is created in the app.
3. The recorded file is transferred to the Google server and returned as text.
4. The address of the recording file and th returned text are saved in the database.
5. The time expression analyzed by the regular expression pattern is saved back to the database.
6. 'Things to remember' is registered and user can check it.