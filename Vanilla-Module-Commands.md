Each module will have an associated ID, noted by a message-box flyout adjacent to the module. Where a command starts out of the form `!<id>`, replace `<id>` with the ID of the module.

## Common Module Commands
<table>
  <tr>
    <th width="30%">Command</th>
    <th width="70%">Description</th>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; show</code></td>
    <td>Focus on a specific module on the bomb
  </tr>
  <tr>
    <td><code>!&lt;id&gt; bomb &lt;turn&gt;</code><br /><code>!&lt;id&gt; queue &lt;turn&gt;</code></td>
    <td>Trigger a bomb turn as soon as this module is solved<br /><em><b>turn</b> is any valid bomb turn command, e.g. <code>turn</code>/<code>flip</code>/<code>turn around</code>...</td>
  </tr>
  <tr>
    <td><code>!cancel</code></td>
    <td>Cancels the current active command if the command is taking a long time to process
  </tr>
  <tr>
    <td><code>!stop</code></td>
    <td>Stops all queued commands from being processed and also cancels the current active command
  </tr>
  <tr>
    <td><code>!&lt;id&gt; help</code></td>
    <td>Show an short list of <em>Twitch Plays</em>-specific commands and instructions for this module</td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; manual</code></td>
    <td>Show a link to the instruction manual for this module alone</td>
  </tr>
</table>

## Normal / Solvable Modules
<table>
  <tr>
    <th width="15%">Module Name</th>
    <th width="25%">Command</th>
    <th width="60%">Description</th>
  </tr>
  <!-- Wires -->
  <tr>
    <td><strong>Wires</strong></td>
    <td><code>!&lt;id&gt; cut &lt;x&gt;</code></td>
    <td>Cut wire at position <strong>x</strong></td>
  </tr>
  <!-- The Button -->
  <tr>
    <td rowspan="3"><strong>The Button</strong></td>
    <td><code>!&lt;id&gt; tap</code><br><code>!&lt;id&gt; click</code><br><code>!&lt;id&gt; press and release</code></td>
    <td>Press and immediately release the button</td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; hold</code></td>
    <td>Hold the button down</td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; release &lt;x&gt;</code></td>
    <td>Release the button with <strong>x</strong> in the displayed time</td>
  </tr>
  <!-- Keypads -->
  <tr>
    <td><strong>Keypads</strong></td>
    <td><code>!&lt;id&gt; press &lt;list&gt;</code></td>
    <td>Press a sequence of buttons in <strong>list</strong>, referenced by their button index<br /><em>Button index is determined as the position on the module first from left to right, then top to bottom, first button being 1.
i.e. top-left is 1, top-right is 2, bottom-left is 3, bottom-right is 4.</em></td>
  </tr>
  <!-- Simon Says -->
  <tr>
    <td><strong>Simon Says</strong></td>
    <td><code>!&lt;id&gt; press &lt;list&gt;</code></td>
    <td>Press a sequences of buttons in <strong>list</strong>, referenced by their color<br /><em>Colors can be expressed as either their English name (red, blue, green, yellow), or as their initial letter (r, g, b, y).</em></td>
  </tr>
  <!-- Who's On First -->
  <tr>
    <td><strong>Who's On First</strong></td>
    <td><code>!&lt;id&gt; &lt;x&gt;</code></td>
    <td>Press a button with the label that <u>exactly</u> matches <strong>x</strong></td>
  </tr>
  <!-- Memory -->
  <tr>
    <td rowspan="2"><strong>Memory</strong></td>
    <td><code>!&lt;id&gt; position &lt;x&gt;</code><br /><code>!&lt;id&gt; pos &lt;x&gt;</code><br /><code>!&lt;id&gt; p &lt;x&gt;</code></td>
    <td>Press a button in the <strong>x</strong> position</td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; label &lt;x&gt;</code><br /><code>!&lt;id&gt; lab &lt;x&gt;</code><br /><code>!&lt;id&gt; l &lt;x&gt;</code></td>
    <td>Press a button labelled as <strong>x</strong></td>
  </tr>
  <!-- Morse Code -->
  <tr>
    <td><strong>Morse Code</strong></td>
    <td><code>!&lt;id&gt; transmit &lt;x&gt;</code><br /><code>!&lt;id&gt; trans &lt;x&gt;</code><br /><code>!&lt;id&gt; xmit &lt;x&gt;</code><br /><code>!&lt;id&gt; tx &lt;x&gt;</code></td>
    <td>Transmit at frequency 5.<strong>x</strong> Mhz</td>
  </tr>
  <!-- Complicated Wires -->
  <tr>
    <td><strong>Complicated Wires</strong></td>
    <td><code>!&lt;id&gt; cut &lt;list&gt;</code></td>
    <td>Cut wires in <strong>list</strong>, referenced by their wire index<br /><em>Wire index is determined in order from left to right, first wire being 1; index does not count by the wire slots, but by the existence of wires.</em></td>
  </tr>
  <!-- Wire Sequences -->
  <tr>
    <td rowspan="4"><strong>Wire Sequences</strong></td>
    <td><code>!&lt;id&gt; cut &lt;list&gt;</code></td>
    <td>Cut wires in <strong>list</strong>, reference by their wire index<br /><em>Wires index is determined by the number slot that they are plugged in to.</em></td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; down</code><br /><code>!&lt;id&gt; d</code></td>
    <td>Move down a panel</td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; up</code><br /><code>!&lt;id&gt; u</code></td>
    <td>Move up a panel</td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; cut &lt;list&gt; &lt;move&gt;</code></td>
    <td>Cut one or more wires, then move up/down a panel.<br /><em><b>move</b> is one of <code>up</code>/<code>u</code>/<code>down</code>/<code>d</code></td>
  </tr>
  <!-- Mazes -->
  <tr>
    <td><strong>Mazes</strong></td>
    <td><code>!&lt;id&gt; move &lt;list&gt;</code></td>
    <td>Navigate the maze with a sequence of movements in <strong>list</strong><br /><em>Maze directions can be expressed as either their English name (up, down, left, right), or as their initial letter (u, d, l, r).</em></td>
  </tr>
  <!-- Passwords -->
  <tr>
    <td rowspan="2"><strong>Passwords</strong></td>
    <td><code>!&lt;id&gt; cycle &lt;x&gt;</code></td>
    <td>Cycle through the character column at index <strong>x</strong><br /><em>Character column index is determined in order from left to right, first column being 1. If <strong>x</strong> is not provided, cycles through column 1</em></td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; &lt;x&gt;</code></td>
    <td>Try and submit a password <strong>x</strong><br /><em>Submit will not be pressed unless the word can be spelled as specified. The word <code>claim</code> is ignored.</em></td>
  </tr>
</table>

## Needy Modules
<table>
  <tr>
    <th width="15%">Module Name</th>
    <th width="25%">Command</th>
    <th width="60%">Description</th>
  </tr>
  <!-- Venting Gas -->
  <tr>
    <td rowspan="2"><strong>Venting Gas</strong></td>
    <td><code>!&lt;id&gt; y</code><br /><code>!&lt;id&gt; yes</code><br /><code>!&lt;id&gt; press y</code><br /><code>!&lt;id&gt; press yes</code></td>
    <td>Press Y</td>
  </tr>
  <tr>
    <td><code>!&lt;id&gt; n</code><br /><code>!&lt;id&gt; no</code><br /><code>!&lt;id&gt; press n</code><br /><code>!&lt;id&gt; press no</code></td>
    <td>Press N</td>
  </tr>
  <!-- Capacitor Discharge -->
  <tr>
    <td><strong>Capacitor Discharge</strong></td>
    <td><code>!&lt;id&gt; hold &lt;x&gt;</code></td>
    <td>Hold the lever for <strong>x</strong> seconds</td>
  </tr>
  <!-- Knobs -->
  <tr>
    <td><strong>Knobs</strong></td>
    <td><code>!&lt;id&gt; rotate &lt;x&gt;</code><br /><code>!&lt;id&gt; turn &lt;x&gt;</code></td>
    <td>Rotate the knob <strong>x</strong> number of clicks</td>
  </tr>
</table>
