Commands in GalaxiEngine work mostly how you would expect them to, but you have more power than you may know. This page goes over the syntax for creating advanced commands.

## Escapes
The first thing you probably are wanting to know is how to escape special characters. As is standard in many places, the escape character here is the humble backslash (`\`).

### Characters that always need to be escaped
`\\` is the escape for a backslash (`\`)<br>
`\"` is the escape for a double quote (`"`)<br>
`\'` is the escape for a single quote (`'`)<br>
`\ `&nbsp;is the escape for a space<br>

### Characters that might need to be escaped
**When the [`PARSE_CONSOLE_VARIABLES` option](https://github.com/ME1312/GalaxiEngine/wiki/Options#parse_console_variables) is enabled:**<br>
`\$` is the escape for the dollar sign (`$`)<br>
`\%` is the escape for the percent sign (`%`)<br>

### Characters that you can obtain through escapes
`\` followed by 3 numbers is an escape for an ASCII character ([More info](https://mathiasbynens.be/notes/javascript-escapes#octal))<br>
`\b` is the escape for the backspace character<br>
`\n` is the escape for the newline character<br>
`\t` is the escape for a tab<br>
`\r` is the escape for the carriage return character<br>
`\f` is the escape for the form feed character<br>
`\u` followed by a 4-character hex code is the legacy escape for a Unicode character ([More info](https://mathiasbynens.be/notes/javascript-escapes#unicode))<br>
`\u{...}` populated with a hex code is the new escape for a Unicode character ([More info](https://mathiasbynens.be/notes/javascript-escapes#unicode-code-point))<br>

**Examples:**<br>
`\176` translates to `~`<br>
`\u00A7` translates to `§`<br>
`\u{A7}` also translates to `§`<br>

## Quotes
If you don't fancy typing escapes all the time just to submit some text, then quoting is your friend, as two different quote types are reserved to solve that problem.

### Single Quotes: Literal String
Single quotes (`'`) signify that the content within should be taken at face value, or treated literally. This means that a literal string cannot use any of the formatting described on this page because no parsing is happening. The only valid escape sequence is a custom one for the single quote itself, which is `''`. Also, white-space is preserved in literal strings.

### Double Quotes: Preserve White-space
Double quotes (`"`), by contrast, only signify that the white-space within should be preserved. In other words, this means that all spaces inside will literally instead of as argument separators, without the need to escape them. All formatting on this page is still fair game inside double quotes; even using single quotes. In addition, a custom escape sequence for the double quote itself is also available here: `""`.

### Syntax & Examples
**Standard quote usage:**<br>
Most of the time when using quotes, you will end up with something like this because an argument with special characters came along.<br>
`/example add 'that one time' 54` *results in the following argument(s):*<br>
**`args[0]`:** `add`<br>
**`args[1]`:** `that one time`<br>
**`args[2]`:** `54`<br><br>

**Quotes inside other quotes:**<br>
As mentioned before, single quotes may be used inside double quotes.<br>
`/example "double inside '\u{A7}ingle' quote\u{A7}"` *results in the following argument(s):*<br>
**`args[0]`:** `double inside \u{A7}ingle quote§`<br>

However, double quotes may not be used inside single quotes.<br>
`/example 'single inside "\u{A7}double" quotes\u{A7}'` *results in the following argument(s):*<br>
**`args[0]`:** `single inside "\u{A7}double" quotes\u{A7}`<br><br>

**Quotes beside other quotes:**<br>
Quotes may sit immediately beside other content if needed. This, of course, includes other quote types.<br>
`/example '"single" quotes '"beside double quote\u{A7}"` *results in the following argument(s):*<br>
**`args[0]`:** `"single" quotes beside double quote§`<br>

This can be useful if you are in need of the abilities of both quote types in the same argument. You should be careful to not place two quotes of the same type next to each other, though. If you make that mistake, they will instead be interpreted as an escape sequence. For example:<br>
`/example "double quote\u{A7} ""beside double quote\u{A7}"` *results in the following argument(s):*<br>
**`args[0]`:** `double quote§ "beside double quote§`<br><br>

**Open-ended quotes:**<br>
Quotes that are not closed result in the rest of the command being parsed with those rules.<br>
`/example "the '"example" command i\u{A7} pretty cool` *results in the following argument(s):*<br>
**`args[0]`:** `the "example" command i\u{A7} pretty cool`<br>

Here `\u{A7}` was not parsed because the single quotes were never closed.<br>
Perhaps this is what they were trying to do:<br>
`/example "the '"example"' command i\u{A7} pretty cool` *results in the following argument(s):*<br>
**`args[0]`:** `the "example" command i§ pretty cool`<br>

Notice that this still resulted in a single argument. That's because the double quotes at the beginning were also never closed. For the most part, we recommend that you close all of your quotes so that you don't end up confusing yourself. It's just a *best practice* sort of thing.<br><br>

## Variables
Lastly, when the [`PARSE_CONSOLE_VARIABLES` option](https://github.com/ME1312/GalaxiEngine/wiki/Options#parse_console_variables) is enabled, you can make use of system variables in your commands. Two additional characters are reserved for batch-style variable parsing while in this mode.

### Supported variable types
`%example%` for environment variables<br>
`$example$` for java system properties<br>

### Using Variables
To make use of a variable, surround it's name with the appropriate symbol as in the above examples. Variable names are taken literally, so there is never a need to escape the characters within them.<br>
`/example "Hello, my name is $os.name$."` *could result in the following argument(s):*<br>
**`args[0]`:** `Hello, my name is Windows 10.`<br>

<br><br>