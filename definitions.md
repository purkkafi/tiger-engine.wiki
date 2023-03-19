# definitions.tef

**definitions.tef** is the file containing definitions for assets and other aspects of the game. It is located at `res://assets/definitions.tef` and is assumed to exist (what are you even doing otherwise?) Every definition associates an _id_ with something for use in other game files.


## Structure

The file consists of a single `definitions` tag with each definition inside.

    \definitions{
        Definitions here...
    }

## Note on paths

Many definitions refer to an external file. Paths are usually given relative to the specific folder where the engine expects them to be stored. Two special prefixes are supported:

* A path that starts with `assets:` is resolved relative to the assets folder (`res://assets/`)
* A path that starts with `lang:` is resolved relative to the current language folder (`res://assets/lang/<lang id>/`). This can be used to localize assets, allowing each language to provide its own file.

## Available definitions

### Color

<pre><code>\color{&lt;<b><i>color id</i></b>&gt;}{&lt;<b><i>HTML color code</i></b>&gt;}
</pre></code>

Whenever the game files ask for a color, it may be given as the id of a color definition or inline as the HTML color code.

#### Examples

    \color{red}{#FF0000}
    \color{transparent_black}{#00000080}

### Image

<pre><code>\img{&lt;<b><i>image id</i></b>&gt;}{&lt;<b><i>path to image</i></b>&gt;}
</pre></code>

Defines an image relative to the folder `res://assets/img/`. Image definitions are, most notably, used as backgrounds and foregrounds.

Image files supported by Godot are supported. An image may also be a `.tscn` file, in which case the scene is loaded and instantiated at runtime. This can be used to create, for instance, animated backgrounds or foreground overlays (like weather effects).

#### Examples

    Refers to the file res://assets/img/cool_bg.png
    \img{cool_bg}{cool_bg.png}
    
    Refers to the file res://assets/img/animated/cool_scene.tscn
    \img{cool_scene}{animated/cool_scene.tscn}

### Music tracks & sound effects

<pre><code>\song{&lt;<b><i>song id</i></b>&gt;}{&lt;<b><i>path to song</i></b>&gt;}
</pre></code>

<pre><code>\sound{&lt;<b><i>sound id</i></b>&gt;}{&lt;<b><i>path to sound</i></b>&gt;}
</pre></code>

Music tracks are stored in the folder `res://assets/music/` and looped continuously after being played; sound effects are found in `res://assets/sound/` and played once.

#### Examples

    Refers to the file res://assets/music/cool_song.ogg
    \song{cool_song}{cool_song.ogg}
    
    Refers to the file res://assets/sound/cool_sfx.ogg
    \sound{cool_sfx}{cool_sfx.ogg}

### Transition

<pre><code>\trans{&lt;<b><i>transition id</i></b>&gt;}{&lt;<b><i>duration</i></b>&gt; | &lt;<b><i>trans_type ease_type duration</i></b>&gt;}
</pre></code>

Transitions may be specified everywhere by transition id or inline. Two forms are supported: with just duration (ending with `s` for seconds), defaulting to a linear transition, or also with transition type and ease type constants as defined in Godot's [Tween](https://docs.godotengine.org/en/stable/classes/class_tween.html) class.

#### Examples

    A linear transition that lasts for 2 seconds.
    \trans{linear}{2s}
    
    A transition that lasts for 1 second, defined with Godot's constants.
    \trans{quadratic}{QUAD EASE_IN_OUT 1s}

### Unlockables

TODO

### Speakers

TODO