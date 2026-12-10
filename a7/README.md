# CS373 - Assignment a7

## Purpose

`OBJ` adds classes and objects to the languages you have built all term, and it
builds them out of things you already know: environments, bindings, and
functions. In this assignment you use `OBJ` the way you would use any
object-oriented language, then explain its behavior in terms of how it is
built: which chain a lookup walks, which part of an object it starts in, and
where it stops.

The skill that matters here is reading an `OBJ` program and saying what it
prints **and why**, without running it first. The questions are short
programs, and in several of them, guessing from Python or Java gives the
wrong answer.

### Reading

From the tthe [course textbook](https://ourplcc.github.io/course-materials-ng/dev/):
[OBJ](https://ourplcc.github.io/course-materials-ng/dev/21-obj/)

Additional materials include:

- **`demo-obj`**: the [demo](../../demos/demo-obj/README.md) we ran in class.
- [**How classes and objects are built**](../../guides/obj-handout-classes/classes-and-objects.pdf).
- [**Reserved words and dynamic dispatch**](../../guides/obj-handout-dispatch/reserved-words-and-dispatch.pdf).

As in the previous assignment, questions here use languages defined in the
language repository. You can clone this repository with the command:

```
git clone https://github.com/ourPLCC/languages-ng.git
```

### What you will be able to do

1. **Use `OBJ`.** Predict what a program with statics, fields, methods,
   inheritance, and overriding prints.

2. **Explain a lookup.** Say which chain a name is looked up in, where the
   lookup starts, and where it stops or fails.

3. **Use the reserved words.** Reach a name that a closer binding hides,
   with `this`, `self`, `super`, `myclass`, `superclass`, or `!@`.

4. **Explain dynamic dispatch.** Say which method a call finds, and change a
   call so a subclass's override is used.

### The core concepts

- **A static belongs to the class.** There is one binding, shared by the class
  and every object of it. **A field belongs to an object.** Each object has
  its own.

- **`<e1>e2` evaluates `e2` in the environment of the class or object that
  `e1` gives.** `<p>x` reads `x` in `p`. `.<p>f()` looks up `f` in `p`, then
  calls it.

- **A class's statics extend its superclass's statics**, making a chain. A
  name used in a static is looked up along that chain, then at the top level.
  A class is never in the chain of a class it does not extend, and an
  enclosing `let` is never in the chain.

- **An object has one part per class in its chain**, plus a root. Each part
  has its own fields and methods, and sees its class's statics. A method sees
  its own part and the parts above it, **never the parts below it**.

- **Each reserved word is a binding** to a class or an object, so `<...>`
  works on it. `this` is the method's own part, `super` the part above it,
  and `self` the bottom part, the whole object. `myclass` is the class's
  statics, `superclass` the superclass's statics, and `!@` the environment
  where the class is written.

- **Which method a call finds depends on where the lookup starts.** A plain
  call, `.f()`, starts in the method's own part. A call through `self`,
  `.<self>f()`, starts at the bottom, so it finds the most specific
  override. That is **dynamic dispatch**.

## How to do this assignment

**Your answers go in this file.** Every question has one or more `ANSWER`
blocks that look like this:

````
```
Replace this line with your answer.
```
````

Replace that line with your answer and leave the fences around it alone.

**Predict first, then run.** Write the prediction down before you run
anything. Then run it and say whether you were right. The prediction is where
the learning is. The run is only the check. A wrong prediction followed by an
honest correction is a complete answer.

**Every program is a file in this directory**, `assignments/a7/`. To run one, go
to `OBJ/python` and give `plcc-rep` the file:

```bash
cd .../languages-ng/src/OBJ/python
plcc-rep .../fall-2026/assignments/a7/q1.obj
```

It prints the result of every line, including the name for each `define`.
A line that fails prints a message such as `no binding for x`, and the run
continues with the next line.

**The solutions are released with this assignment.** Access them ... TBD
Work
each question before you open them. The solutions explain the answers in
terms of the core concepts, and they are most useful once you have an answer
of your own to check.

Scoring uses [grading.md](../../grading.md), three criteria, nine points. This
is the last assignment of the term, so it is graded for completeness: see
*The last assignment of the term* in `grading.md`. There are no drawings in
this assignment.

When you are done, run `save` from anywhere in your repository. **Your work is
not submitted until `save` has run.** It is safe to run as often as you like.


## QUESTION 1 — Using OBJ

Read `q1.obj`. It has a class `Account` and a subclass `Savings`.

**(a)** Predict what each of the last seven lines prints, from `.<a>deposit(20)`
to `.<s>report()`. Then run `q1.obj` and check.

**(b)** For each line you got wrong, say in one sentence what you missed. If
you got them all, explain why `<s>opened` and `<Account>opened` print the same
number but `<a>balance` and `<s>balance` do not.

**(c)** `report` calls `.<self>fee()`. Why do `.<a>report()` and
`.<s>report()` subtract different fees, when `report` is written only once?

### ANSWER — Question 1

```
############
# question 1a #
############
—--
.<a>deposit(20)
CORRECT | Runs method deposit of a, a is a subclass of new Account. Deposit takes the balance plus the input. Balance is initialized as 100 when a new Account is initialized.

RESULT | 120

<a>balance
CORRECT | Prints what the balance is, it is 120 due to 100 initial and 20 deposit

RESULT | 120

—--

<s>balance
CORRECT | Prints what the balance is, it is 50 since savings is extended from account so it has the same class logic as Account but different variable storage, thus the balance is initialized as 50 and the balance returned is 50

RESULT | 50

—--

<Account>opened
CORRECT | opened is static so any changes to it will be global, whenever init is run, opened is added 1 globally, so I think Account opened returns 2 since init is run twice

RESULT | 2

—--

<s>opened
CORRECT | opened is static so any changes to it will be global, whenever init is run, opened is added 1 globally, so I think Account opened returns 2 since init is run twice

RESULT | 2

—--

.<a>report()
CORRECT | a never has method fee called before, thus when report method is called  it returns the balance 120 minus 5 because the fee method of self gets called and self is a in this case.

RESULT | 115

—--

.<s>report()
CORRECT | s never has method fee called before, thus when report method is called  it returns its own balance 50 minus 0 because the fee method of self gets called and self is s in this case.

—--

############
# question 1b #
############

The reason why s opened and Account opened print the same number but a balance and s balance do not is because opened is a static while balance is a field.

Statics are global and read/modified globally by all classes/subclasses.
Fields are specific to a class or subclass using that field. They're read/modified locally unless the field being asked about is missing, in which case the program ascends the class tree to find that field.

############
# question 1c #
############
report calls .self fee() Why do .a report() and .s report() subtract different fees, when report is written only once?

This is because of the self that a fee is being run on. Self for a looks at the fee method in a, while self in s looks at the fee method in s.
```


## QUESTION 2 — How classes and objects are built

Read `q2.obj`. Its last seven lines are lookups whose answers depend on how
`class` and `new` build their chains.

**(a)** Predict what each of the last seven lines prints. Some print
`no binding for ...`. Then run `q2.obj` and check.

**(b)** For each line, say in words which chain the lookup walks and where it
stops. For example: "`<Square>sides` starts in `Square`'s statics and finds
`sides` there, so it never reaches `Shape`'s `sides`."

**(c)** `Triangle` is written inside a `let` that binds `base` to `3`. Why does
`<Triangle>size` not use that `base`?

### ANSWER — Question 2

```
##################
# question 2a and 2b #
##################
—-
<Square>unit 
CORRECT | I think this prints 7 for base because Square can only look upwards to shape not downward to Triangle's environment. Square has no base unit. So it's just  going to use the globally defined base = 7. 

RESULT | 7
—-

<Square>radius set 
CORRECT | I think this results in no binding because radius is only defined in Circle and Square can't look laterally to Square only upward to Shape.

RESULT | no binding for radius
—-

<Square>unit = 10 
WRONG | I think this will change unit = 10 globally and then just return the variable unit

RESULT | This prints 10 because it's changing unit to 10

—-

<Shape>unit 
CORRECT | Returns 10 because that's globally what static unit has been changed to from the previous question

RESULT | 10

—-

<Triangle>size 
WRONG | I think that in this case the base will be different then the globally defined one so the base 3 gets set to size and this returns the size which is 3

RESULT | 7, turns out define makes it so base cannot be messed with even in a let base = 3 environment

—-


<new Square>sides 
CORRECT | This creates a new Square class, that new square class that relies on the static sides, sides has been modified from the Shape class's sides = 0 when the Square class is defined since square class has sides = 4, however Triangle's static sides won't be used because it's in the let. The result will be 4 therefore.

RESULT | 4

—-

.<new Square>getColor() 
CORRECT | getColor as a method is not defined in Square so Square looks upwards to Shape, in shape getColor is defined as shape's color not the self color, so the result will be no binding for color.

RESULT | no binding for color

—-

############
# question 2c #
############

I think this is because base is defined, and you can't modify a define
```


## QUESTION 3 — The reserved words

Each of `q3a.obj` to `q3f.obj` has one line marked by a comment that tells you
how to change it. Each change uses one reserved word, named at the top of the
file. Do not change anything else.

For **each** file:

1. Run it as it is, and record what it prints.
2. Make the change, then predict what it prints now.
3. Run it again, and say whether you were right.
4. Say in one sentence what the reserved word is bound to, and why the plain
   name finds the wrong binding.

Both `q3c.obj` and `q3d.obj` set a field `x` from a parameter `x`. Say why
the two need different reserved words.

### ANSWER — Question 3

```
############
# question 3 #
############

—---
q3a 
—---

Prints
A
B
1

Prediction
A
B
0

Result
Same as prediction

Explained
Static y = x refers to the x within extended B class and not the x within the A class, calling b of y then returns the x which is within B class


—---
q3b 
—---

Prints
A
B
10

Prediction
A
B
6

Result
Same as prediction

Explained
proc(x) makes it so the x in the procs are referring to the x imputed into the proc rather than the class, doing myclass fixes this so that the x can now refer to the x in the class that proc is running in rather than the x in proc

—---
q3c 
—---


Prints
B
C
c
9
nil
3

Prediction
B
C
c
9
9
3

Result
Same as prediction

Explained
We want the code to when method foo is called to change what the field x is for the object B so that object c inherits this. However set x = x is changing the x within the proc not the x field for object B so instead using set this x = x makes it so the x inside the object is changed. What's nice about "this" is that it runs from the class where the foo method is located.

—---
q3d 
—---

Prints
B
C
c
9
nil
3

Prediction
B
C
c
9
3
3

Result
Same as prediction

Explained
We want the code to when method foo is called to change what the field x is for object c. However set x = x is changing the x within the proc not the x field for object B so instead using set self x = x makes it so the x inside the object currently selected is changed. What's nice about "self" is that it runs from the object called.

—---
q3e
—---


Prints
A
B
10


Prediction
A
B
9


Result
Same as prediction

Explained
Using "super" before the method makes it instead go to the method at the higher level parent object. This lets us use the foo which multiplies the x = 3 together to get 9 instead of the foo in the lower class which does 5 + 5 = 10.


—---
q3f
—---


Prints
x
A
B
2


Prediction
x
A
B
12


Result
Same as prediction

Explained
I think !@ is telling the program to look not at where the x currently is but rather at the x that first started in the environment. The original function foo would run using the static x instead which results in 1.
```


## QUESTION 4 — Dynamic dispatch

Read `q4.obj`. Three classes each define `rate`: `Director` extends
`Manager`, which extends `Employee`. `pay`, `double`, and `doubleUp` each call
`rate` a different way.

**(a)** Predict what each of the last five lines prints. Then run `q4.obj` and
check. For each line, say which part of the object the lookup of `rate`
starts in, and which class's `rate` it finds.

### ANSWER — (a)

```
############
# question 4a #
############


Predict
50
20
60
20
20

Reasoning
 d rate() 
Starts from Director then looks at the rate method of Director which is d's first level class

. d pay(2)
Starts from Director then looks for a pay method, there isn't one so it looks up to Manager, no pay method in that so it looks above to the employee. Pay says to take the input and multiply it by the rate. The input is 2 and the rate is the method from the perspective of employee so that's 10. 10 times 2 is 20.

. d double()
Starts from Director. double looks in Director for the method double, finds nothing, looks up a level at Manager, finds double method runs that from the perspective of Manager due to the "this" in method which means its asking for what the method of rate is in Manager level. This returns 30 which gets multiplied by 2.

. d doubleUp()
Starts from Director. doubleUp looks in Director for the method double, finds nothing, looks up a level at Manager, finds doubleUp method runs that from the perspective of Employee due to the "super" in method which means its asking for what the method of rate is in the above Employee level. This returns 10 which gets multiplied by 2.

. m pay(2)
This starts at Manager and looks for the method pay, can't find it so it looks up to Employee for the method pay. Pay says to take the input and multiply it by the rate. The input is 2 and the rate is the method from the perspective of employee so that's 10. 10 times 2 is 20.
```

**(b)** Change only the body of `pay`, as its comment says, so that `pay`
uses the most specific `rate` of whatever object it is called on: `Director`'s
for `d`, `Manager`'s for `m`. Do not change `Manager` or `Director`. Give the
line you wrote, predict what the last five lines print now, and run it.

`double` is written in `Manager` and calls `rate` through `this`. Why does
`.<d>double()` not use `Director`'s `rate`?

### ANSWER — (b)

```
############
# question 4b #
############
Predictions | these are all correct
50
100
60
20
60

—-----------
Reasoning
—-----------
 d rate() 
Starts from Director then looks at the rate method of Director which is d's first level class. I predict this is 50 the rate of Director.

. d pay(2)
Starts from Director then looks for a pay method, there isn't one so it looks up to Manager, no pay method in that so it looks above to the employee. Pay says to take the input and multiply it by the rate. The input is 2 and the rate is self which is the Director rate of 50. Predicted result 100.

. d double()
Starts from Director. double looks in Director for the method double, finds nothing, looks up a level at Manager, finds double method runs that from the perspective of Manager due to the "this" in method which means its asking for what the method of rate is in Manager level. This returns 30 which gets multiplied by 2. I think this is 60.

. d doubleUp()
Starts from Director. doubleUp looks in Director for the method double, finds nothing, looks up a level at Manager, finds doubleUp method runs that from the perspective of Employee due to the "super" in method which means its asking for what the method of rate is in the above Employee level. This is the exact same, 20 is the result because 2 times 10.

. m pay(2)
This starts at Manager and looks for the method pay, can't find it so it looks up to Employee for the method pay. Pay says to take the input and multiply it by the rate. The input is 2 and the rate is the method from the perspective of Manager so that's 30. 30 times 2 is 60.


—------------
Answer to last part
—------------

double is written in Manager and calls rate through this. Why does .<d>double() not use Director's rate?


This is because this runs from the perspective of where the method is running.
```

## Before you run `save`

- [X] Every `ANSWER` block has an answer in it. An unanswered block reads as
      skipped work under **Completeness**.
- [X] Question 3 covers all six files, each with its four pieces.
- [X] `q3a.obj` to `q3f.obj` and `q4.obj` have your changes in them.

`plcc-ng/` directories are build caches. Leaving them in place costs you
nothing.
