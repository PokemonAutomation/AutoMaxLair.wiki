If you haven't yet installed all the requisite software as detailed by the Installation Guide, [head there now](https://github.com/PokemonAutomation/AutoMaxLair/wiki/Installation-Guide).

# Preparing for your first run
Before you run the bot, it needs to know certain things about your hardware setup and about your game. This information needs to be added to a configuration file.
## Manual configuration
1. Open `Config.sample.toml` in Notepad (or similar text editor).
1. Click "File" -> "Save As".
1. Change the name to `Config.toml`. Ensure that the file is saved as a `.toml` file (and not a `.txt` file) by changing "Save as type:" to "All Files (\*.*)".
1. Following the instructions, modify every value that comes **before** the `ADVANCED` section to suit your setup. The bot will hunt the top-most saved legendary path you have by default (although this behaviour can be changed in the `ADVANCED` section).
1. If your game language is not in English, change the `LANGUAGE` value to your game's language. The supported languages are shown in the bottom portion of the file; if you cannot find a section for your language (e.g., `[Spanish]`) then we do not support your language out of the box. You can manually add your language by copying one of the other language's sections and replacing the values with phrases from your language.
## Configuration using the UI (Windows only)
1. Run `AutoMaxLair.exe`.
1. Fill in the fields in the UI with values appropriate for your setup. Check the tooltips for instructions on each field.
1. Press "Save" to save the configuration file, then close the UI.
# Starting your first run
This section details how you should set up your game and computer for your first AutoMaxLair run.
## In-game setup
1. Ensure your text speed is set to "Fast".
1. Turn off battle animations.
1. Ensure the setting for sending Pokemon to a box automatically is on.
1. Stock up on balls. The bot catches every rental Pokemon so it will spend a lot of the `BASE_BALL` especially. We recommend you have at least one Poke ball in your inventory as well, even if you are not using it for any of your catches.
1. Sort your ball bag by first favouriting your `BASE_BALL` and `LEGENDARY_BALL`, then sorting "By type", then sorting by "Favorites first". This sequence should place your chosen balls at the top of your bag with Poke balls directly underneath.
1. Go to the Max Lair and stop in front of the scientist, then disconnect any wireless controllers and plug the Switch into the dock.
## Running the bot
We recommend running AutoMaxLair for the first time in IDLE (or another Python IDE) so any errors are easily noted in the console.
1. Open the main script in IDLE by right-clicking `auto_max_lair.py` and selecting "Edit in IDLE". If that option does not appear, start IDLE and then click "File" -> "Open", then navigate to `auto_max_lair.py` and select it.
1. Select the script window and press F5 on the keyboard to run it.
1. Make note of the messages shown in the Python Shell. Don't be discouraged if an error (indicated by red text) appears! Most users will miss something on their first try. Head to our [troubleshooting](https://github.com/PokemonAutomation/AutoMaxLair/wiki/Troubleshooting) page for help diagnosing your error.

If everything was configured correctly, the bot will run until it finds a shiny legendary or until it runs out of resources. Depending on the boss, it should take a day or two on average if you have the shiny charm (15 minutes per run, variable success rate but usually above 50%, 1/100 shiny chance for the legendary with the Shiny Charm). It will also keep any other shiny Pokemon it finds but will continue running after (when using the default mode). 

If you want to quit the program prematurely, press exit button or the Q key while the focus is on the Output window. The program will quit before the next scheduled action. It is not possible to restart the program mid-way through a run; you will have to finish the run manually or reset your game before starting the bot again. If you do reset the game, note that you must talk to the scientist to clear her dialogue about quitting mid Dynamax Adventure before starting the bot again.
# Advanced operation
In addition to the standard mode which always finishes the Dynamax Adventure without resetting the game, four additional modes can be implemented by updating the appropriate field in `Config.ini`. These modes are summarized in Table 2.

Table 2: Summary of the benefits and drawbacks of using the different operation modes.
Mode|Benefits|Drawbacks
----|--------|---------
Default|Accumulates Dynite Ore.|Lower win rate, especially against difficult bosses. Wastes balls used to catch the legendary.
Strong Boss|Higher win rate. Wastes fewer balls used to catch the legendary.|Can consume Dynite Ore*
Ball Saver|Higher win rate. Wastes no balls used to catch the legendary.|Can rapidly consume Dynite Ore. Ignores non-legendary shiny Pokemon.
Keep Path|Highest win rate if you find a good seed beforehand. Wastes no balls used to catch the legendary.|Rapidly consumes Dynite Ore. Ignores non-legendary shiny Pokemon.
Find Path|Useful for finding a path to use "Keep Path" mode on.|Utility mode that is not needed for general use.

*The strong boss and ball saver modes can be made Dynite Ore-neutral (i.e., neither produces nor consumes) by setting the amount of starting Dynite Ore to zero in Config.ini. Difficult bosses may also cause the bot to lose and break a reset streak, causing ore to accumulate but at a reduced rate.
