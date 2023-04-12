## Problem
I want to keep the GitHub actions runner idle (running), but it stops every time I close the SSH session.

## Solution
When you run `run.sh`, append an ampersand `&`.

```sh
./run.sh &
```

That's it.

## Update
The above code didn't work, but the below worked. Use `nohup`.

```sh
nohup ./run.sh &
```