# Bash scripting

Filtered Ping scripts

`#!/bin/bash

 for i in $(seq 1 10);

    do

    ping -c1 192.168.4.$i 2>&1 >/dev/null (could also be 1>/dev/null 2>/dev/null)

    SUCCESS=$?

    if [ $SUCCESS -eq 0 ]

    then ping -c1 192.168.4.$i

    else echo "faliure"

    fi

 done`


# Important shit `$?` refers to the exit status of the last command it will evaluate to 0 if it was successful and 1 if it failed

useful:

https://www.linuxquestions.org/questions/linux-newbie-8/check-if-ping-is-successful-4175605959/

https://unix.stackexchange.com/questions/7704/what-is-the-meaning-of-in-a-shell-script