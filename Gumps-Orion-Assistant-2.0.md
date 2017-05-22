#A group of commands to work with gumps for Orion Assistant 2.0.

Command format:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.HelpGump();

Request for the help menu gump of the server.

***

# Introduced in 2.0.7.0

- void Orion.InfoGump([index=-1]);

Outputs data of a gump by its index. If index equals -1, last gump is taken.