This section explains the DLG language syntax.

There are different constructs in the language that are explained in the following subsections :
* [[Expressions|Language#Expressions]]
* [[String literals|Language#String literals]]
* [[Messages & choices|Language#Messages & choices]]
* [[Flow control & conditions|Language#Flow control & conditions]]
* [[Variables|Language#Variables]]
* [[Display options|Language#Display options]]
* [[Game interactivity|Language#Game interactivity]]
* [[Type checking|Language#Type checking]]


# Messages & choices

## Print a message

To print a message, simply type your message between **double quotes**.
```dlg
"Hello ! Nice to meet you !"
```

You can use special characters (**escape characters**) in your message. For instance :
```dlg
"Hello !\nNice to meet you !"
```
Will print :

![](img/msg_ex0.gif)

Escape characters are :
* `\\` : a backslash
* `\"` : double quotes
* `\n` : line break
* `\t` : tabulations
* `\b` : backspace
* `\r` : carriage return

If you do not wish to use the `\n` character, you can just add a line break in the message, like this :
```dlg
"Hello !
Nice to meet you !"
```

### Comments

Sometimes, in your dialog, you will want to indicate what you're doing (this is very recommended, especially if you're going to share your dialog with other team members). You can add comments (that is, text that don't do anything and is just there for explanations) in a DLG script just by adding a semicolon (`;`) in front of some text. For instance :

```dlg
; say hello to the player
"Hello !
Nice to meet you !"
; say the name of the NPC
"My name is Jane."
```

### Message options

You can specify options after a message in order to have a different behaviour.

* the **noack** keyword

Usually, when two messages are one after the other, the game waits for the player to press the enter key to go to the next message. With the **noack** (=no acknowledge) keyword, you can be more precise with this behaviour. For instance, with the following code :
```dlg
"Aaaaaaaaaaaaaaaaaaaaaaaah !  " noack
"Oh, it's you. You scared me."
```

The game will display :

![](img/msg_noack.gif)

Notice how at the end of the first message (the scream), the game directly read the next message (you scared me). This is done by putting a *noack* keyword right after the message.

* the **norush** keyword

Usually, when a message is being printed letter by letter, the user can press the enter key to have the totality of the message printed at once (like in the Pokémon games). You can cancel this behaviour and force the user to wait for the full message being printed in order continue with the keyword **norush**. For instance, with the following code :
```dlg
"So, as i was saying, I-"
"*yaaaaaaaaaaaaaaawn*" norush
"I'm sorry for that."
```

The game will display :

![](img/msg_norush.gif)

As you can see, the first message can be skipped by pressing enter while it is printing. But the second message (the yawn) cannot be speeded up by pressing the enter key. This is done by putting a *norush* keyword right after the message.

## Ask for a choice

In your game, you will probably want to ask your player something. This can be done in a DLG script by using the **choice** instruction.

Let's take an example. The following script :

```dlg
"Do you prefer chocolate ? Or peanut butter ?"
?
  ->"Peanut butter for the win !!"
    "Ohhhh, yeah, peanut butter is also my favorite !!"
  ->"I'm kind of a chocolate person"
    "Ah, it's not my favorite, but I respect that."
```

will display in-game :

![](img/choice_ex0.gif)

Note that **noack** and **norush** (and generally, all message options) can't be used in the messages indicating a choice option (here, `"Peanut butter for the win !!"` and `"I'm kind of a chocolate person"`).

You can have more than two options in a choice. Also, you can put more than one message in each choice option; in fact, you can have a whole program under each choice : you can add more choices and other DLG commands. For instance, the following DLG is a valid program :

```dlg
"So ? Do I take the left ? Or the right ?"
?
  ->"Left !"
    "Perfect."
    "Now where do I go ?"
    ?
      ->"Left again !"
        "Nice, seems like we've reached our destination."
      ->"Right I think."
        "Crap, I think we're lost."
      ->"I don't know"
        "What ? You can't not know ! Now we're lost !!"
      ->"Stop here"
        "Are you serious ? We're in the middle of the road !"
  ->"Right !"
    "I don't think this is the right direction. We should've taken a map."
```

If you want one of a choice to do nothing and skip to the following of the script, you **must** use the `nop` keyword. It is an instruction which does nothing. For instance :
```dlg
"Hand me the screwdriver !"
?
  ->"I can't see it"
    "Heck. Oh, wait, it's just right there !"
  ->"Here !"
    nop
"Great ! Now, to fix this broken device."
```

The two choices will give :

![](img/choice_ex1.gif)
![](img/choice_ex2.gif)

# Variables

In a DLG script, you can create variables : they are values that will be given a name, and can be reused everywhere in your script. Variables can have three different scopes :
* **local** variables are only available in your script. For instance, it could be a counter for the number of times you've reached a choice.
* **global** variables, that are accessible throughout all scripts in your game. For instance, it could be a "friendship counter" increasing when you have a friendly interaction with a character.
* **extern** variables, that are not directly create in scripts, but are tied to an external value in your game. For instance, it could contain the player's name or the total amount of cash they're carrying.

There are two ways to declare a variable : using the **set** keyword, or using the **ifnset** keyword.

When you want to set a variable, you can simply use the following instruction :

```dlg
set local numberOfApplesEaten 0
```

Let's analyse it.
1. `set`, indicates you want to set a variable.
2. `local`, indicates the **scope** of the variable (it could also be `global`, or `extern`, as described above).
3. `numberOfApplesEaten`, is the name you want to give your variable.
4. `0`, is simply the value you want to give your variable.

Sometimes, you want to ensure a variable has a default value before you override its value by using `set`. This can be done by replacing the `set` keyword by the `ifnset` keyword, which will set the variable only if it has not been set. The previous instruction could then be rewritten as :

```dlg
ifnset local numberOfApplesEaten 0
```

The DLG language supports different types of values you can give to your variable :
* **integers**, whole numbers like 1, -1, 0, 1000
* **floats**, which are just decimal numbers, like 3.14 or 0.001
* **booleans**, value that are either *true* or *false* (think of a light switch)
* **strings**, which are just text, but enclosed in *single quotes* (for instance, `'hey'` is a string)
* **2D vectors**, which are a pair of floating points, representing a position in 2D space (for instance `vec2(0.0, 1.0)`)
* **3D vectors**, which are a triplet of floating points, representing a position in 3D space (for instance `vec2(-1.0, 1.0, 0.0)`)
* **enums**, which are a simple way of enumerating things. For instance, a color could be represented as `enum(Color, Blue)`

Note that there exists shorthands to avoid writing the scope of the variable (local, global, extern) every time you set it.
* local variables can also be set by omitting the keyword local
```dlg
set numberOfApplesEaten 0
```
* global variables can also be set by omitting the keyword local and using a hashtag in its place
```dlg
set #myGlobalValue 0
```
* external variables can also be set by omitting the keyword external ; but since they must have a dot in their name, they can't be taken for a local variable
```dlg
set Protagonist.Name "Helen"
```

We will see in the following sections how to actually use the values of the variables you've set.

# String literals

Now you know know how to set variables, let's see how you can use them in your dialog's messages.

The most obvious use is the following : imagine that at the beginning of your game, the user can choose a name for their character. You probably want to use the name they chose eveytime it's needed in a dialog. Imagine the name is stored in an external variable called `Protagonist.Name`.

DLG provides a useful construct to print the value in a message. You can just write :
```dlg
"Hello you ! What's your name again ?
It's $Protagonist.Name$, right ?"
```

In the game (let's assume the protagonist's name is Helen), it will appear as :

![](img/str_ex0.gif)

The `$Protagonist.Name$` in the message is called an **inline expression**. It allows you to print values in messages. Here, we used an external variable containing a string, but you can just about use any variable containing any type of value. For instance :

```dlg
set local numberOfApplesEaten 10

"Wow, you've already eaten $numberOfApplesEaten$ apples ?
You must have been hungry"
```
will appear in the game as

![](img/str_ex1.gif)

You can also do computations (this will be more detailed in  [[another section|Language#Expressions]]) in an inline expression. For instance :

```dlg
set local numberOfPeopleAtParty 10

"So, if I'm doing this right.
There's already $numberOfPeopleAtParty$ people at the party."
"Plus us two, that's $numberOfPeopleAtParty+2$ people total."
```
will appear in the game as

![](img/str_ex2.gif)

# Flow control & conditions

A useful construct of the DLG language are **gotos** and **label**. It allows you to go back to some part of the script in order to create a loop. A goto will indicate a label, and upon reaching the goto, the interpreter will go back to the part you've defined a label of the same name.
For instance, let's take the following script :
```dlg
label monstersInCave
"There's three goblins and an orc in the cave.
We should be able to take them all out."
?
  ->"Understood"
    "Perfect. Let's go !"
  ->"What did you say ?"
    "Alright, let me repeat this."
    goto monstersInCave
```

This will appear in game as :

![](img/flow_ex0.gif)


There is another way to use variables. You can also use them in **conditions**.

Conditions are like choices, except they're done silently without the user seeing. For instance, you might want to display a different message if the charisma score of the character is over or under a certain value. This is what conditions are for.

For instance, for the example presented above, you could write :
```dlg
; the charisma value
set global playerCharisma 10

; tell player
"Hey, you. Let me assert your style."
; charisma test
? playerCharisma
  -> 0
    "You look normal."
  -> c when c > 5
    "You're magnificent."
  -> c when c > 0
    "You have something. You should be working on it."
  -> _
    "You look bland."
```
Let's analyse this script line by line.
* `? playerCharisma` announces that we're going to check a value. Here, we're going to check conditions on the variable `playerCharisma`
* All the lines starting by `->` are called **branches**. They represent cases for the value we're matching in the condition.
  * `->0` is called a **value pattern**. It will check if the matched value (here, `playerCharisma`) is equal to some value. If it is, the program under it will be ran.

  * `->c when c > 5` and `->c when c > 0` are called **binding patterns**. It is useful when you want to check if the matched value has some property : for instance, if a number is bigger or lesser than a threshold, or if a vector has a null x coordinate.
    * The **binding condition**, here `c > 0` or `c > 5` is specified after the keyword `when`, and can be any expression of boolean type.
    * The **binding variable**, here `c`, is set to the current matched value (`playerCharisma`) in the condition (after the `when`) and in the subprogram. It is useful to use the binding variable when the matched value is a complex expression, and you need the result of this complex computation in one of your subprograms. Note that the name of the binding variable must be free, and not in use. For instance, the following program will fail because the binding variable shadows a previously defined variable :
      ```dlg
      ; set x
      set local x 10
      set local matchedValue 5
      ? matchedValue
        ; can't use x as a binding variable; it has already been declared
        -> x when x > 5
          nop
        -> 5
          nop
        -> _
          nop
      ```

    * The **subprogram** (here, the message sent to the user) is what will be ran if the condition matches

  * `->_` is called **wildcard pattern**, and matches everything that has not been matched by previous patterns. For instance, in this example, if the value is not matched by `->0`, `->c when c > 0`, `->c when c > 5`, then the wilcard pattern will match and run the subrogram associated with it.

You can combine this, gotos and variables to generate a more organic dialog. For instance :

```dlg
; the number of times we repeated  
set local repeated 0
label monstersInCave
; say what's in the cave
"There's three goblins and an orc in the cave.
We should be able to take them all out."
?
  ->"Understood"
    "Perfect. Let's go !" ; good, the player got it
  ->"What did you say ?"
    ; check if we already repeated
    ? repeated > 0
      ->true
        "Come on, focus. I've already told you."
    ; we repeated one more time
    set local repeated repeated+1
    ; repeat
    "Alright, let me repeat this." ; repeat
    goto monstersInCave
```

This will appear in game as :

![](img/flow_ex1.gif)

# Expressions



# Display options

# Game interactivity

# Type checking
