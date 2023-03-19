# options.tef

**options.tef** is the file located in `res://assets/options.tef`. If it exists, it is loaded on startup and used to set various engine options.

## Structure

The file consists of a single `options` tag containing the option tags.

    \options{
        Options here...
    }

## Available options

### Background color

<pre><code>\background_color{<b><i>&lt;HTML color code&gt;</i></b>}
</pre></code>

Sets the background color of various built-in screens, such as the language choice menu. Defaults to black.

### Shadow color

<pre><code>\shadow_color{<b><i>&lt;HTML color code&gt;</i></b>}
</pre></code>

Sets the color of a shadow that appears behind overlays. Defaults to transparent.

### Title screen

<pre><code>\title_screen{<b><i>&lt;path to scene&gt;</i></b>}
</pre></code>

Uses the given scene as the title screen. If not specified, a dummy scene that can be used to launch a script is used.

### Overlay animations

<pre><code>\animate_overlay_in{<b><i>&lt;path to script&gt;</i></b>}{<b><i>&lt;method name&gt;</i></b>}
</pre></code>

<pre><code>\animate_overlay_out{<b><i>&lt;path to script&gt;</i></b>}{<b><i>&lt;method name&gt;</i></b>}
</pre></code>

Uses the given static method in the given `.gd` file to apply an animation whenever an overlay is spawned. The function takes a `Control` and returns the used `Tween` (for timing purposes).

### Shadow animations

<pre><code>\animate_shadow_in{<b><i>&lt;path to script&gt;</i></b>}{<b><i>&lt;method name&gt;</i></b>}
</pre></code>

<pre><code>\animate_shadow_out{<b><i>&lt;script path&gt;</i></b>}{<b><i>&lt;method name&gt;</i></b>}
</pre></code>

The same for the shadows that appear behind overlays.

### Version callback

<pre><code>\version_callback{<b><i>&lt;path to script&gt;</i></b>}{<b><i>&lt;method name&gt;</i></b>}
</pre></code>

Uses the given static function in the given `.gd` file to get the version of the game, which is a `String` with no format specified. It is displayed in the game window's title and stored in save files to indicate that a save is from a previous version of the game.

## Example

    \options{
        
        \background_color{#000000}
        
        \shadow_color{#00000080}
        
        \title_screen{res://scenes/MyTitleScreen.tscn}
        
        \animate_overlay_in{res://scripts/MyAnimations.gd}{overlay_in}
        \animate_overlay_out{res://scripts/MyAnimations.gd}{overlay_out}
        
        \animate_shadow_in{res://scripts/MyAnimations.gd}{shadow_in}
        \animate_shadow_out{res://scripts/MyAnimations.gd}{shadow_out}
        
        \version_callback{res://scripts/Util.gd}{get_version_string}
    }