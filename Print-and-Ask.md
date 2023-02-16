These are the simplest commands of Viper.

viper_print() prints a string.
viper_ask() prints a string and allows the user to input something. The result is saved in the instance viper_ask(), as if it was a variable.

For example, this:
    # echo.py, i guess
    viper_print(viper_ask("You hear echoes... "))

will result in this:
    You hear echoes... your text
    your text

    ...Program finished with exit code 0