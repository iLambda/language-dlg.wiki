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
```
Hello !
Nice to meet you !
```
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

We will see in the following sections how to actually use the values of the variables you've set.

# String literals



# Flow control & conditions


# Expressions

# Display options

# Game interactivity

# Type checking
