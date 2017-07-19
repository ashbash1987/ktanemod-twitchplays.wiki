## Bomb/Mission Binder Commands
<table>
  <tr>
    <th width="30%">Command</th>
    <th width="70%">Description</th>
  </tr>
  <tr>
    <td><code>!binder hold</code><br /><code>!binder pick up</code></td>
    <td>Pick up the binder</em></td>
  </tr>
  <tr>
    <td><code>!binder drop</code><br /><code>!binder let go</code><br /><code>!binder put down</code></td>
    <td>Put the binder down</td>
  </tr>
  <tr>
    <td><code>!binder &lt;list&gt;</code></td>
    <td>Move the active selection up or down, using a list of either <code>up</code>/<code>u</code> or <code>down</code>/<code>d</code>.</td>
  </tr>
  <tr>
    <td><code>!binder select</code></td>
    <td>Clicks the active selection</td>
  </tr>
  <tr>
    <td><code>!binder select &lt;x&gt;</code></td>
    <td>Click the <strong>x</strong><sup>th</sup> item on the current page, starting from the top.</td>
</table>

## Freeplay Case Commands
<table>
  <tr>
    <th width="30%">Command</th>
    <th width="70%">Description</th>
  </tr>
  <tr>
    <td><code>!freeplay hold</code><br /><code>!freeplay pick up</code></td>
    <td>Pick up the freeplay case</td>
  </tr>
  <tr>
    <td><code>!freeplay drop</code><br /><code>!freeplay let go</code><br /><code>!freeplay put down</code></td>
    <td>Put the freeplay case down</td>
  </tr>
  <tr>
    <td><code>!freeplay modules &lt;x&gt;</code></td>
    <td>Sets the number of modules to <strong>x</strong><br /><em>If the module count cannot be set to the desired value, it will be set to the closest value possible.</em></td>
  </tr>
  <tr>
    <td><code>!freeplay timer &lt;x&gt;</code><br /><code>!freeplay time &lt;x&gt;</code></td>
    <td>Sets the timer to <strong>x</strong><br /><em>Timer must be in the form <code>m:ss</code>. If the timer cannot be set to the desired value, it will be set to the closest value possible.</em></td>
  </tr>
  <tr>
    <td><code>!freeplay needy on</code></td>
    <td>Sets the needy module switch to the on position</td>
  </tr>
  <tr>
    <td><code>!freeplay needy off</code></td>
    <td>Sets the needy module switch to the off position</td>
  </tr>
  <tr>
    <td><code>!freeplay hardcore on</code></td>
    <td>Sets the hardcore switch to the on position</td>
  </tr>
  <tr>
    <td><code>!freeplay hardcore off</code></td>
    <td>Sets the hardcore switch to the off position</td>
  </tr>
  <tr>
    <td><code>!freeplay mods only on</code></td>
    <td>Sets the mods only switch to the on position (if available)<br /><em>The mods only switch is used to disable vanilla modules - it does not enable mods (in fact, it does nothing at all if no mods are enabled), and Twitch Plays does not currently have a way to do so.</em></td>
  </tr>
  <tr>
    <td><code>!freeplay mods only off</code></td>
    <td>Sets the mods only switch to the off position (if available)</td>
  </tr>
  <tr>
    <td><code>!freeplay start</code></td>
    <td>Starts the freeplay bomb</td>
  </tr>
  <tr>
    <td><code>!freeplay start &lt;timer&gt; &lt;modules&gt; &lt;needy&gt; &lt;hardcore&gt;</code></td>
    <td>If any of the options are provided, sets them and then starts the freeplay bomb.<br /><em><b>timer</b> is in the form <code>m:ss</code>; <b>modules</b> is an integer; <b>needy</b> and <b>hardcore</b> are the strings <code>needy</code> and <code>hardcore</core></em>
</table>