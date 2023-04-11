**definitions.tef** is the file containing definitions for assets and other aspects of the game. It is located at `res://assets/definitions.tef` and is assumed to exist (what are you even doing otherwise?) Every definition associates an _id_ with something for use in other game files.


# Structure

The file consists of a single `definitions` tag with each definition inside.

    \definitions{
        Definitions here...
    }

# Note on paths

Many definitions refer to an external file. Paths are usually given relative to the specific folder where the engine expects them to be stored. Two special prefixes are supported:

* A path that starts with `assets:` is resolved relative to the assets folder (`res://assets/`)
* A path that starts with `lang:` is resolved relative to the current language folder (`res://assets/lang/<lang id>/`). This can be used to localize assets, allowing each language to provide its own file.

# Available definitions

## Color

<pre><code>\color{&lt;<b><i>color id</i></b>&gt;}{&lt;<b><i>HTML color code</i></b>&gt;}
</pre></code>

Defines a color. Throughout the engine, colors may be specified by a color id or an inline HTML color code. Colors can be used in place of images, creating a `ColorRect` that fills the screen.

### Examples

    \color{red}{#FF0000}
    \color{transparent_black}{#00000080}

## Image

<pre><code>\img{&lt;<b><i>image id</i></b>&gt;}{&lt;<b><i>path to image</i></b>&gt;}
</pre></code>

Defines an image relative to the folder `res://assets/img/`. Images are, most notably, used as backgrounds and foregrounds.

All image file types supported by Godot are supported. An image may also be a `.tscn` file, in which case the scene is loaded and instantiated at runtime. This can be used to create, for instance, animated backgrounds or foreground overlays (like weather effects).

### Examples

    Refers to the file res://assets/img/cool_bg.png
    \img{cool_bg}{cool_bg.png}
    
    Refers to the file res://assets/img/animated/cool_scene.tscn
    \img{cool_scene}{animated/cool_scene.tscn}

## Music tracks & sound effects

<pre><code>\song{&lt;<b><i>song id</i></b>&gt;}{&lt;<b><i>path to song</i></b>&gt;}
</pre></code>

<pre><code>\sound{&lt;<b><i>sound id</i></b>&gt;}{&lt;<b><i>path to sound</i></b>&gt;}
</pre></code>

Music tracks are stored in the folder `res://assets/music/` and looped continuously after being played; sound effects are found in `res://assets/sound/` and played once.

### Examples

    Refers to the file res://assets/music/cool_song.ogg
    \song{cool_song}{cool_song.ogg}
    
    Refers to the file res://assets/sound/cool_sfx.ogg
    \sound{cool_sfx}{cool_sfx.ogg}

## Transition

<pre><code>\trans{&lt;<b><i>transition id</i></b>&gt;}{&lt;<b><i>duration</i></b>&gt; | &lt;<b><i>trans_type ease_type duration</i></b>&gt;}
</pre></code>

Transitions are used to control all kinds of animations and changes, like a sprite moving or a song fading in. They may be specified by a transition id or inline. Two forms are supported: by just duration (ending with `s` for seconds), which makes the transition linear, or also with transition type and ease type constants as defined in Godot's [Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html) class.

It is good practice to make use of transition ids instead of specifying everything inline because linear transitions look ugly and more complicated ones are cumbersome to type.

### Examples

    A linear transition that lasts for 2 seconds.
    \trans{linear}{2s}

    An instant transition. The other parameters do not matter.
    \trans{instant}{0s}
    
    A transition that lasts for 1 second, defined with Godot's constants.
    \trans{quadratic}{QUAD EASE_IN_OUT 1s}

## Unlockable

<pre><code>\unlockable{&lt;<b><i>unlockable id</i></b>&gt;}{&lt;<b><i>trigger</i></b>&gt;}
</pre></code>

An _unlockable_ is a flag that may be set when playing the game based on its specific trigger. The engine does not assign them any meaning by default, but they can be used to implement features such as galleries and unlockable bonus content. An unlockable id is, by convention, namespaced (`namespace:id`) based on the type of content it unlocks. The engine supports special behaviour for namespaces `song` and `img`.

### Available triggers

    \from_start

The unlockable is unlocked automatically.

    \manual

The unlockable is unlocked manually by the game script.

<pre><code>\by_song{&lt;<b><i>song id</i></b>&gt;}
</pre></code>

The unlockable is unlocked when the given song is played.

<pre><code>\by_img{&lt;<b><i>img id</i></b>&gt;}
</pre></code>

The unlockable is unlocked when the given image is shown.

### Shorthands

A song or an image that unlocks an associated unlockable can be defined with shorthand syntax:

<pre><code>Unlocks the unlockable song:&lt;<b><i>id</i></b>&gt;
\song_unlockable{&lt;<b><i>id</i></b>&gt;}{&lt;<b><i>path to song</i></b>&gt;}</pre></code>
    
<pre><code>Unlocks the unlockable img:&lt;<b><i>id</i></b>&gt;
\img_unlockable{&lt;<b><i>id</i></b>&gt;}{&lt;<b><i>path to image</i></b>&gt;}</pre></code>

This is convenient for implementing galleries, as the respective unlockable of each asset doesn't need to be defined manually.

### Examples

    Bonus content that is unlocked from the start.
    \unlockable{bonus:my_bonus_content}{\from_start}

    Bonus content that is unlocked via script.
    \unlockable{bonus:my_bonus_content2}{\manual}
    
    Defines the song my_song which, when played in-game, unlocks the unlockable song:my_song.
    \song_unlockable{my_song}{my_song.ogg}
    
    You can do this to associate a song with an unlockable that doesn't match its id.
    This may be useful depending on how your gallery is implemented.
    \unlockable{song:the_unlockable}{\by_song{another_song}}

## Speaker

<pre><code>\speaker{\id{&lt;<b><i>speaker id</i></b>&gt;} \name{&lt;<b><i>name</i></b>&gt;} [\bg_color{&lt;<b><i>bg color</i></b>&gt;}] [\name_color{&lt;<b><i>name color</i></b>&gt;}] [\variation{&lt;<b><i>theme type variation</i></b>&gt;}]}
</pre></code>

Defines speakers, which can be used in ADV Mode to show a name box above the dialog box. Each has a *speaker id* which is used as a formatting tag (see [blockfile reference](blockfiles)) and a *name*, which is the string displayed in the box.

Styling may be provided:

* the *name color* sets the font color of the speaker box
* the *bg color* sets the speaker box's background color if it is a StyleBoxFlat
* the *variation* sets the speaker box's theme type variation (the default is `ADVSpeaker`)

## Variable

<pre><code>\var{\id{&lt;<b><i>variable name</i></b>&gt;}{{ &lt;<b><i>default value</i></b>&gt; }}
</pre></code>

In-game variables that may be set and accessed with control tags. By convention, variable names are in upper case.

Every variable is initially set to its default value. This is also done if the variable is not recorded in the save, which can happen if it was not changed in-game or if the save originates from a previous version of the game where the variable was not defined. The implications of this should be kept in mind if save compatibility is desired.