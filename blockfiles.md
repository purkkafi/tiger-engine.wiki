# Blockfile reference

The engine is designed to be multilingual by default; as such, scriptfiles (see [scriptfile reference](scriptfiles)) do not contain prose. It is instead stored in *blockfiles* in the <code>assets/lang/<b><i>&lt;language id&gt;</i></b>/text/</code> folder of every language. The filename of the blockfile, without the extension, is known as the *blockfile id*.

## Structure

Every blockfile consists of block declarations, which map a *block id* to its corresponding text block.

<pre><code>\block{<b><i>&lt;block id&gt;</i></b>}{
   ...
}</code></pre>

Each text block is made of one or more *lines*. Whitespace is handled intelligently; indentation is stripped away, and each sequence of repeated newlines turns into a single line break.

### Available formatting

The engine uses Godot's RichTextBlock internally, and BBCode may be used directly. There is also support for the following tags:

<pre><code>\b{...}
</pre></code>

Bolds text.

<pre><code>\i{...}
</pre></code>

Makes text italic.

<pre><code>\erase{...}
</pre></code>

The text enclosed in the tag is, after being shown, stripped away character by character. This creates the appearance of typed text being erased with the backspace key.

<pre><code>\<b><i>&lt;speaker id&gt;</i></b>{...}
</pre></code>

Displays text as dialog said by the given speaker. Note that not every View supports speakers; out of the default Views, ADV Mode does and NVL Mode doesn't.