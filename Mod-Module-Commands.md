*This page will get updated as mod modules gain support for TP:KTaNE.*

<table>
  <tr>
    <th width="15%">Module Name</th>
    <th width="25%">Command</th>
    <th width="60%">Description</th>
  </tr>
  <tr>
    <td style='white-space: nowrap' rowspan='5'><strong>Battleship</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; radar &lt;coordinates&gt;</code><br><code>!&lt;id&gt; scan &lt;coordinates&gt;</code></td>
    <td>Uses the Radar tool on a set of coordinates, separated by spaces.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; miss &lt;coordinates&gt;</code><br><code>!&lt;id&gt; water &lt;coordinates&gt;</code></td>
    <td>Uses the Water tool on a set of coordinates, separated by spaces.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; hit &lt;coordinates&gt;</code><br><code>!&lt;id&gt; torpedo &lt;coordinates&gt;</code></td>
    <td>Uses the Torpedo tool on a set of coordinates, separated by spaces.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; row &lt;numbers&gt;</code></td>
    <td>Fills a set of rows with water. The rows are specified as numbers (1–5).</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; col &lt;letters&gt;</code></td>
    <td>Fills a set of columns with water. The columns are specified as letters (A–E).</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><strong>Forget Me Not</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; press &lt;list&gt;</code></td>
    <td>Enters the provided sequence of digits.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap' rowspan='2'><strong>Friendship</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; cycle</code></td>
    <td>Cycles through the seven available Elements of Harmony by pressing the Down button 7 times slowly.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; up|down|submit</code></td>
    <td>Presses a sequence of buttons, separated by spaces (e.g. <code>!&lt;id&gt; down down down submit</code>).</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><strong>Hexamaze</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; move &lt;moves&gt;</code></td>
    <td>Performs a sequence of moves, separated by spaces. Acceptable names for the directions are:<ul><li>cardinal: <code>nw</code>, <code>n</code>, <code>ne</code>, <code>se</code>, <code>s</code>, <code>sw</code><li>clockface: <code>10</code>, <code>12</code>, <code>2</code>, <code>4</code>, <code>6</code>, <code>8</code><li>English: <code>upleft</code>/<code>leftup</code>, <code>up</code>, <code>upright</code>/<code>rightup</code>, <code>downright</code>/<code>rightdown</code>, <code>down</code>, <code>downleft</code>/<code>leftdown</code></ul></td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><strong>Light Cycle</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; &lt;colors&gt;</code></td>
    <td>Pushes the button when the specified colors light up. Colors must be specified as single-letter abbreviations (<code>r</code>, <code>y</code>, <code>g</code>, <code>b</code>, <code>m</code>, <code>w</code>).</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><strong>Round Keypad</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; press &lt;list&gt;</code></td>
    <td>Press a sequence of buttons in <strong>list</strong>, referenced by their button index<br />Buttons are numbered 1 through 8, with the top-most being 1 and each successive number going clockwise (top-right is 2, right is 3, etc.).</td>
  </tr>
  <tr>
    <td style='white-space: nowrap' rowspan='3'><strong>Safety Safe</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; &lt;dial&gt; &lt;amount&gt;</code></td>
    <td>Turns the given dial the given number of times.<br>
        <b>Dial</b> can be one of the following: <code>TL</code> <code>TM</code> <code>TR</code> <code>BL</code> <code>BM</code> <code>BR</code></td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; &lt;dial1&gt; &lt;dial2&gt; &lt;dial3&gt; &lt;dial4&gt; &lt;dial5&gt; &lt;dial6&gt;</td>
    <td>Turns every dial the given number of times.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; submit</code></td>
    <td>Pulls the lever.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap' rowspan='2'><strong>Silly Slots</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; keep</code></td>
    <td>Keeps the slots</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; pull</code></td>
    <td>Pulls the slots</td>
  </tr>
  <tr>
    <td><strong>Simon States</strong></td>
    <td><code>!&lt;id&gt; press &lt;list&gt;</code></td>
    <td>Press a sequences of buttons in <strong>list</strong>, referenced by their color<br /><em>Colors can be expressed as either their English name (red, blue, green, yellow), or as their initial letter (r, g, b, y).</em></td>
  </tr>
  <tr>
    <td style='white-space: nowrap' rowspan='4'><strong>Square Button</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; tap</code><br><code>!&lt;id&gt; click</code></td>
    <td>Presses and immediately releases the button.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; tap &lt;time&gt;</code><br><code>!&lt;id&gt; click &lt;time&gt;</code></td>
    <td>Presses and immediately releases the button at the specified time(s).<br><b>Time</b> is a list of either number of seconds remaining (such as <code>!1 tap 300</code>) or formatted timed (such as <code>!1 tap 2:15</code).</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; hold</code></td>
    <td>Holds the button down.</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; release &lt;time&gt;</code></td>
    <td>Releases the button at the specified time(s).</td>
  </tr>
  <tr>
    <td style='white-space: nowrap' rowspan='2'><strong>Two Bits</strong></td>
    <td style='white-space: nowrap'><code>!&lt;id&gt; query &lt;code&gt;</td>
    <td>Queries the Two letter code</td>
  </tr>
  <tr>
    <td style='white-space: nowrap'><code>!&lt;id&gt; submit &lt;code&gt;</td>
    <td>Submits the Two letter code</td>
  </tr>
</table>