For translating Minigalaxy [Poedit](https://poedit.net/) can be used.

The process of translation contains the following steps:

1. Install [Poedit](https://poedit.net/)

2. Fork the [git repository](https://github.com/sharkwouter/minigalaxy) (it's the button on the top right)

3. Clone your git repository with:
```sh
git clone https://github.com/YOURUSERNAME/minigalaxy
```
Replace YOURUSERNAME with your GitHub username.

4. Generate the base translation file by running the the following commands in the same terminal:
```sh
cd minigalaxy
scripts/update-translation-files.sh
```

5. Open ``minigalaxy/data/po/minigalaxy.pot`` with Poedit

6. Select your language

7. Make the translation by filling out all the fields

8. Click save and save the translation with the suggested filename

9. Run the script to compile the translation:
```
scripts/compile-translations.sh
```
This should be done on in the terminal inside the Minigalaxy directory

10. Start Minigalaxy with the following command:
```
bin/minigalaxy
```
This should be done on in the terminal inside the Minigalaxy directory. Make sure your system's language is set to the one of the translation.

11. Commit your changes with the following commands:
```
git add data/po/youtranslation.po
git commit -m "Added translation"
git push
```
Replace ``yourtranslation.po`` with the filename for your translation here. This should be done on in the terminal inside the Minigalaxy directory.

12. Create a pull request. This can be done by going to https://github.com/YOURUSERNAME/minigalaxy and clicking the "new pull request" button. Replace YOURUSERNAME with your GitHub username.

That's it, you have now proposed your translation to the project. Only thing left is to wait for it to be accepted or for some feedback.