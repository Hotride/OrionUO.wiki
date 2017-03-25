#A group of commands for interactions with other scripts for Orion Assistant 2.0.

Command format:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.Wait('delay');

Wait delay (milliseconds).

In addition, the value can take in the parameter string constants: moveitemdelay, waittargetdelay, useitemdelay, keepcorpsedelay.

***

- int Orion.Now();

Result: the current time in milliseconds.

***

- void Orion.LoadScript('filePath');

Load the script file.

***

- void Orion.Exec('functionName', [oneScriptRunning=false], [argumentsList]);

Start the function.

- - functionName - The name of the function to start.

- - oneScriptRunning - Check for a running instance of the function with the same name and prevent re-execution.

- - argumentsList - List of function parameters.

***

- void Orion.Terminate('functionName', ['functionsSave']);

Terminate the script. The function name register is important !!!

- - functionName - The name of the function to be terminated. Ends all functions with that name. If 'all' is specified - exits all functions except those that were specified in functionsSave.

- - functionsSave - Functions that do not need to be terminated are indicated by '|' ; For example, Orion.Terminate ('all', 'Heal | Loot | CheckMana') - terminates all working functions except Heal, Loot, CheckMana.

***

- bool Orion.ScriptRunning('functionName');

Check if the script is already running.

Result: true if the script is running.
