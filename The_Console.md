The ipython console allows to introspect and interact with the running client. 

## Invocation

- Start the client (with logs turned off e.g. `pyethapp -l:error run`, if you get distracted by logs in the console)
- Wait three seconds
- hit `CTRL-z`

Now you should see:
```
Entering Console
Tip: use loglevel `-l:error` to avoid logs
>> help(eth)
Python 2.7.9 (default, Jan  1 2015, 17:29:49) 
...
```

At this point the client is still running and interacting with other peers. 

You can leave the console by hitting `CRTL-d`. Note that currently the client will exit after leaving the console.

## The `eth` object

An object called `eth` is in the globals of the ipython session you entered.
Type `help(eth)` for more info. 

 