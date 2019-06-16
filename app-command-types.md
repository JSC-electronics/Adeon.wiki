# Command types

Mobile app uses two different kinds of commands – standard text type and parameter/value type.

## Standard-text type commands

This format is intended for use with commercial GSM gates and devices. Each manufacturer uses different format of SMS commands/messages so standard-text type command gives user a freedom of defining a specific message (according to GSM device documentation) with no restrictions except from maximum text length of 160 characters.
User can also define a specific name for each command.

### Example of defining a standard-text type command for RTU5024 GSM relay

Our goal is to switch on the GSM relay for 30 seconds. According to RTU5024 documentation, the command should looks like this:

```text
General command:                        <password>GOT<time>#
Specific command with password "1234":  1234GOT30#
```

In Adeon app, user can define command e.g. like this:

```text
Command description: Switch relay for 30 seconds
Text:                1234GOT30#
```

## Parameter-value type commands

This format is intended for developers to use with embedded systems. User can define parameter name and its value with given restrictions:

- Maximum parameter name length is 16 characters
- Parameter name can contain only letters (upper and lower case) and numbers without whitespaces
- Value is number in range 0–65535 (unsigned int).

ADEON app uses specific formatting of SMS message when parameter-value type command is selected:

- First part contains last 5 characters of md5 hash, colon and space: "xxxxx: ". Hash is computed from formated text of part #2 to part #N, where part #N contains last value of last parameter of given SMS message.
- Second part contains parameter #1 name, space, equal sign and space: "parameter1name = "
- Third part contains value of parameter #1 and semicolon: "value1;"
- Fourth part (if more than one command is sent) contains parameter #2 name, space, equal sign and space: "parameter2name = "
- Fifth part contains value of parameter #2 and semicolon: "value2;"
- N-1th part contains parameter #N name, space, equal sign and space: "parameterNname = "
- Nth part contains value of parameter #N and semicolon: "valueN;"

| Part #1       | Part #2       | Part #3  | Part #4  | Part #5  | Part #N-1  | Part #N  |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
|last 5 chars of md5 hash: |parameter1name = |value1;| parameter2name = |value2;|parameterName = |valueN;|

### Example of created SMS message with two parameter-value commands

For parName1 = 125 and parName176 = 65000 the SMS message would look like this:

```text
e8938: parName1 = 125;parName176 = 65000;
```
