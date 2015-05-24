Adapted from [WebKit Coding Style](https://www.webkit.org/coding/coding-style.html).

#### TL;DR

We use **[K&R style](http://en.wikipedia.org/wiki/Indent_style#K.26R_style)** with **[camelCase](http://en.wikipedia.org/wiki/CamelCase)** in our AWK code.

#### §1. Naming

**1.** Use CamelCase.

***✓ Right:***
```awk
BuildPath = "build/"
```
***✗ Wrong:***
```awk
build_path = "build/"
buildpath = "build/"
```

**2.** A *global variable* always starts with an *uppercase* letter. A *function* or a *local variable* always starts with a *lowercase* letter.

***✓ Right:***
```awk
function init() {
}
```
***✗ Wrong:***
```awk
function Init() {
}
```

**3.** Local variables must be explicitly declared, after the actual function arguments and separated with 4 spaces or a line of 4 hash characters (`####`).

***✓ Right:***
```awk
function init(    i) {
    for (i = 0; i < 10; i++) {
    }
}

function init(####
              i) {
    for (i = 0; i < 10; i++) {
    }
}
```
***✗ Wrong:***
```awk
function init() {
    for (i = 0; i < 10; i++) {
    }
}
```

#### §2. Indentation

**1.** Use spaces, not tabs.

**2.** The indent size is 4 spaces.

***✓ Right:***
```awk
BEGIN {
    print $0
}
```
***✗ Wrong:***
```awk
BEGIN {
  print $0
}
```

**3.** A case label should line up with its switch statement. The case statement is indented.

***✓ Right:***
```c
switch (i) {
case 0:
    return "red"
case 1:
    return "green"
case 2:
    return "blue"
default:
    return "default"
}
```
***✗ Wrong:***
```c
switch (i) {
    case 0:
    return "red"
    case 1:
    return "green"
    case 2:
    return "blue"
    default:
    return "default"
}
```

#### §3. Spacing

**1.** *Do not* place spaces around unary operators.

***✓ Right:***
```awk
++i
```
***✗ Wrong:***
```awk
++ i
```

**2.** *Do* place spaces around binary and ternary operators.

***✓ Right:***
```awk
isDef = s == "default" ? 1 : 0
getline line < file
```
***✗ Wrong:***
```awk
isDef=s=="default"? 1:0
getline line<file
```

**3.** *Do* place spaces between variable names and literals.

***✓ Right:***
```awk
script = script "\n" line
```
***✗ Wrong:***
```awk
script = script"\n"line
```

**4.** *Do not* place spaces before comma and semicolon.

***✓ Right:***
```awk
for (i = 0; i < 10; i++) {
}
```
***✗ Wrong:***
```awk
for (i = 0 ; i < 10 ; i++) {
}
```

**5.** *Do* place spaces between control statements and their parentheses.

***✓ Right:***
```awk
for (i = 0; i < 10; i++) {
}
```
***✗ Wrong:***
```awk
for(i = 0; i < 10; i++) {
}
```

**6.** *Do not* place spaces between a function and its parentheses, or between a parenthesis and its content.

***✓ Right:***
```awk
f(a, b)
```
***✗ Wrong:***
```awk
f (a, b)
f( a, b )
```

#### §4. Line breaking

**1.** In principle, each statement should get its own line; however, short statements with similar structures can be put into one line.

***✓ Right:***
```awk
i++; j++

i = 0
r = r ","
```
***✗ Wrong:***
```awk
i = 0; r = r ","
```

**2.** An else statement should go on the same line as a preceding close brace if one is present, else it should line up with the if statement.

***✓ Right:***
```awk
if (cond) {
    doSomething()
} else {
    doSomethingElse()
}

if (cond)
    doSomething()
else
    doSomethingElse()
```
***✗ Wrong:***
```awk
if (cond) {
    doSomething()
}
else {
    doSomethingElse()
}
```

**3.** An else if statement should be written as an if statement when the prior if concludes with a return statement.

***✓ Right:***
```awk
if (cond)
    return someValue
if (cond)
    doSomething()
```
***✗ Wrong:***
```awk
if (cond)
    return someValue
else if (cond)
    doSomething()
```

#### §5. Braces

**1.** Always place the open brace on the line preceding the code block; place the close brace on its own line.

***✓ Right:***
```awk
function main() {
}
```
***✗ Wrong:***
```awk
function main()
{
}
```

#### §6. Parentheses

**1.** Place braces before pipes.

***✓ Right:***
```awk
("subprogram " parameterize(args)) | getline
```
***✗ Wrong:***
```awk
"subprogram " parameterize(args) | getline
```
