Command format:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - the return value of the function (void - the function returns nothing);

- NameSpace - the scope of the function;

- name - the name of the function;

- requiredParameters - required parameters;

- optionalParameters - optional parameters, the default value is indicated after the = sign

***

# String findList.Name();

Result: The name of the search list.

***

- FindListItemObjectList findList.Items();

Result: A list of items to search for, objects of type FindListItemObject.

***

# void findList.SetName('value');

Change the name of the search list to value.

***

- void findList.SetItems(findListItemObjectList);

Change the list of items to search for findListItemObjectList.
