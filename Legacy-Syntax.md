As Viper is being heavily overhauled, changing the syntax entirely, the former articles for versions 0-1 are being moved here.

Let's get ready!

## Print + Ask ##

These are the simplest commands in Viper.
----
Print prints a string.

Ask prints a string and allows the user to input something. The result is saved in the instance viper_ask(), as if it was a variable.

For example, this:
    viper_print(viper_ask("You hear echoes... "))

will result in this:
    You hear echoes... your text
    your text
    (Exit code 0)