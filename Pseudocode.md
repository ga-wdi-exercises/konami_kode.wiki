```
have an array holding all the "desired" keystrokes
have an empty array that will hold all the input keystrokes

when a keystroke happens
    push the keystroke into the input array
    if the array of input keystrokes matches the desired keystrokes
        say "Hooray!"
        empty out the input array
    otherwise if the desired array doesn't contain the input array
        empty out the input array
    otherwise
        do nothing
```