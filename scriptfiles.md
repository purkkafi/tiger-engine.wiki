# Scriptfile reference

**Scriptfiles** contain scripts, which are series of instructions that define the structure and behaviour of the game. Each is a `.tef` file located in the `assets/scripts` folder; the part of the filename before the extension is referred to as the *scriptfile id*.

## Structure

Each scriptfile contains one or more `\script` tags with 1) the *script id* of the script 2) the instructions. For example:

    \script{script_one}{
        Instructions here...
    }
    
    \script{script_two}{
        More instructions here...
    }

## Execution order

Each instruction is either *blocking* or *non-blocking*. The effects of consecutive non-blocking instructions (such as visual transitions) are executed simultaneously between blocking instructions. For example, in this script, the `\bg` instructions are separated by the blocking `\pause` instruction, which causes `img1` to fade in, followed by the pause, followed by `img2` fading in.

    \bg{img1}{fade_normal}
    \pause{1s}
    \bg{img2}{fade_normal}

If the `\pause` instruction is removed, the engine attempts to execute both `\bg` instructions simultaneously, causing an error (since the background is a distinct, singular object and cannot be switched to two different states at the same time).

Through this simple execution model, transitions can be made to occur simultaneously (by not placing blocking instructions between them) and consecutively (by doing so) as desired.

## Misc. blocking instructions

### block

<pre><code>\block{<b><i>&lt;blockfile id&gt;</i></b>:<b><i>&lt;block id&gt;</i></b>}
</pre></code>

Gives the current View a block of text to show, loading the block corresponding to the block id from the blockfile corresponding to the blockfile id. See [blockfile reference](blockfiles).

### break

<pre><code>\break
</pre></code>

Does nothing. Can be used to insert artificial breaks between non-blocking instructions (see the explanation of the execution order above) if executing them consecutively instead of simultaneously is desired.

### pause

<pre><code>\pause{<b><i>&lt;seconds&gt;</i></b>s}
</pre></code>

Pauses the game for the given duration in seconds.

## View instructions (blocking)

<pre><code>\adv
\nvl{<b><i>&lt;options&gt;</i></b>}
\choice{<b><i>&lt;options&gt;</i></b>}
\input{<b><i>&lt;options&gt;</i></b>}
</pre></code>

Each View has a corresponding blocking instruction used to spawn it. See [default views](default-views) for more info about the default views and a list of their available options.

## Control flow instructions (blocking)

### if

<pre><code>\if{{ <b><i>&lt;condition&gt;</i></b> }}{
    <b><i>&lt;instructions&gt;</i></b>
}
</pre></code>

The internal instructions are executed if the condition control tag resolves to `true`; nothing happens if it resolves to `false`. It is an error if the given condition does not resolve to a boolean.

### match

<pre><code>\match{{ <b><i>&lt;match expression&gt;</i></b> }}{
    
    \case{{ <b><i>&lt;case expression&gt;</i></b>}}{
        <b><i>&lt;instructions&gt;</i></b>
    }

    [/default{
        <b><i>&lt;instructions&gt;</i></b>
    }]
}
</pre></code>

The given match expression is matched against the given case expressions in order. If they are equal, the corresponding instructions are executed and the script proceeds. An optional default branch may be specified; if none of the case expressions match the match expression, its instructions are executed instead.

Matches are decided by whether the control tag <code>(&lt;match expression&gt;) == (&lt;case expression&gt;)</code> resolves to `true`.

## Audio instructions (non-blocking)

Note that unlike instructions that cause a visual transition, audio instructions do not cause the execution of the game to pause until the transition is finished. A manual `\pause` instruction can be used if this is desired.

### playsong

<pre><code>\playsong{<b><i>&lt;song id&gt;</i></b> | \clear}{<b><i>&lt;transition id&gt;</i></b>}
</pre></code>

Fades in the given song with the given transition. If the transition has a duration of 0, the song starts playing immediately. A special value `\clear` may be used to stop the current song without playing a new one.

### playsound

<pre><code>\playsound{<b><i>&lt;sound id&gt;</i></b>}
</pre></code>

Plays the given sound, replacing the previous one (if any).

## Stage instructions (non-blocking)

Stage instructions are used to manipulate the *stage*, which shows the background, the foreground, and the sprites. If the stage is modified with a transition, the game waits for it to finish before moving on. As explained above (see execution order), transitions generally occur simultaneously.

### bg

<pre><code>\bg{<b><i>&lt;image id&gt;</i></b> | <b><i>&lt;color id&gt;</i></b>}{<b><i>&lt;transition id&gt;</i></b>}
</pre></code>

Changes the background with the given transition. If given an image id, the background is changed to the corresponding image asset; if given a color id, the background is changed to a solid color that fills the screen.

### enter

<pre><code>\enter{<b><i>&lt;sprite id&gt;</i></b> [\as{<b><i>&lt;alternate id&gt;</i></b>}] [\at{<b><i>&lt;position descriptor&gt;</i></b>}] [\with{<b><i>&lt;transition id&gt;</i></b>}]}
</pre></code>

Causes the given sprite to enter the stage. If given, the sprite is later referred to by its alternate id instead of the sprite id of its sprite asset. This can be used to create multiple sprites that use the same asset.

By default, the sprite appears in the middle of the screen. This can be changed by giving a position descriptor; see `\move` for details. The sprite can be faded in with a specific transition.

#### Examples

    spriteA enters the stage with no transition.
    \enter{spriteA}
    
    spriteB enters the stage in the given position and fades in.
    \enter{spriteB \at{0.75} \with{fade_normal}}
    
    A second instance of spriteB enters the stage with a different id.
    \enter{spriteB \as{spriteB2}}

### exit

<pre><code>\exit{<b><i>&lt;sprite id&gt;</i></b> [\with{<b><i>&lt;transition id&gt;</i></b>}]}
</code></pre>

Removes the given sprite from the stage, optionally with a transition.

### fg

<pre><code>\bg{<b><i>&lt;image id&gt;</i></b> | <b><i>&lt;color id&gt;</i></b> | \clear}{<b><i>&lt;transition id&gt;</i></b>}
</pre></code>

Works like `\bg` but modifies the foreground. Instead of an image/color id, the special value `\clear` may be given to clear the foreground.

### move

<pre><code>\move{<b><i>&lt;sprite id&gt;</i></b> \to{<b><i>&lt;position descriptor&gt;</i></b>} [\with{<b><i>&lt;transition id&gt;</i></b>}]}
</pre></code>

Moves the given sprite to the given position, optionally with a transition.

A *position descriptor* may be either:

* a `float` in range [0,1], with `0` referring to the left edge of the stage, `0.5` to the center, and `1` to the right edge
* a string of form <code><b>n</b> of <b>m</b></code>, where `n` is one of `m` points equidistant from each other and the edges of the screen

#### Examples

    Moves spriteA to the center of the screen with the given transition.
    \move{spriteA \to{0.5} \with{move_normal}}
    
    Alternatively:
    \move{spriteA \to{1 of 1} \with{move_normal}}
    
    Moves sprites B, C, and D to three positions equally far away from each other and the edges of the screen.
    \move{spriteB \to{1 of 3} \with{move_normal}}
    \move{spriteC \to{2 of 3} \with{move_normal}}
    \move{spriteD \to{3 of 3} \with{move_normal}}

### show

<pre><code>\show{<b><i>&lt;sprite id&gt;</i></b> \as{<b><i>&lt;show descriptor&gt;</i></b>} [\with{<b><i>&lt;transition id&gt;</i></b>}]}
</code></pre>

Shows the sprite according to a show descriptor; its meaning depends on the sprite object. For instance, if the sprite is a `SimpleSprite`, each valid show descriptor is a string corresponding to a frame the sprite defines.

A transition, if given, causes the new state of the sprite to fade on top of the old one.

## Misc. non-blocking instructions

### hideui

<pre><code>\hideui{<b><i>&lt;transition id&gt;</i></b>}
</pre></code>

Hides the user interface (i.e. the current View but not the stage) with the given transition. Switching the View causes it to be shown again. (TODO: implement corresponding `\showui` instruction)

## Control tags

<pre><code>{{ <b><i>&lt;expression&gt;</i></b> }}
{{ <b><i>&lt;variable&gt;</i></b> := <b><i>&lt;expression&gt;</i></b> }}
</pre></code>

In addition to being used as arguments by some instructions, a control tag may be inserted at instruction level to evaluate it when encountered. Expressions (which are resolved with the help of Godot's Expression class) can contain game variables and special functions.

### Available functions

<pre><code>result()
</code></pre>

Contains the result of a previous View like `ChoiceView` and `InputView`.

### Examples

    Evaluates the expression 4 + 5, which does nothing.
    {{ 4 + 5 }}
    
    Sets a variable.
    {{ VARIABLE := "a value" }}
    
    Sets a variable to the result of a previous View.
    {{ PLAYER_NAME := result() }}
    
    Sets a variable to the length of the string in PLAYER_NAME.
    {{ NAME_LENGTH := len(PLAYER_NAME) }}

