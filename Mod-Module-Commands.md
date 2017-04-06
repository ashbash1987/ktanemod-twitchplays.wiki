*This page will get updated as mod modules gain support for TP:KTaNE.*

### Battleship
<dl>
    <dt><code>!&lt;id&gt; radar &lt;coordinates&gt;</code><br><code>!&lt;id&gt; scan &lt;coordinates&gt;</code></dt>
    <dd>Uses the Radar tool on a set of coordinates (A1–E5), separated by spaces.</dd>
    <dt><code>!&lt;id&gt; miss &lt;coordinates&gt;</code><br><code>!&lt;id&gt; water &lt;coordinates&gt;</code></dt>
    <dd>Uses the Water tool on a set of coordinates (A1–E5), separated by spaces.</dd>
    <dt><code>!&lt;id&gt; hit &lt;coordinates&gt;</code><br><code>!&lt;id&gt; torpedo &lt;coordinates&gt;</code></dt>
    <dd>Uses the Torpedo tool on a set of coordinates (A1–E5), separated by spaces.</dd>
    <dt><code>!&lt;id&gt; row &lt;numbers&gt;</code></dt>
    <dd>Fills a set of rows with water. The rows are specified as numbers (1–5).</dd>
    <dt><code>!&lt;id&gt; col &lt;letters&gt;</code></dt>
    <dd>Fills a set of columns with water. The columns are specified as letters (A–E).</dd>
</dl>

### Forget Me Not
<dl>
    <dt><code>!&lt;id&gt; press &lt;list&gt;</code></dt>
    <dd>Enters the provided sequence of digits.</dd>
</dl>

### Friendship
<dl>
    <dt><code>!&lt;id&gt; cycle</code></dt>
    <dd>Cycles through the seven available Elements of Harmony by pressing the Down button 7 times slowly.</dd>
    <dt><code>!&lt;id&gt; up|down|submit</code></dt>
    <dd>Presses a sequence of buttons, separated by spaces (e.g. <code>!&lt;id&gt; down down down submit</code>).</dd>
</dl>

### Hexamaze
<dl>
    <dt><code>!&lt;id&gt; move &lt;moves&gt;</code></dt>
    <dd>Performs a sequence of moves, separated by spaces. Acceptable names for the directions are:<ul><li>cardinal: <code>nw</code>, <code>n</code>, <code>ne</code>, <code>se</code>, <code>s</code>, <code>sw</code><li>clockface: <code>10</code>, <code>12</code>, <code>2</code>, <code>4</code>, <code>6</code>, <code>8</code><li>English: <code>upleft</code>/<code>leftup</code>, <code>up</code>, <code>upright</code>/<code>rightup</code>, <code>downright</code>/<code>rightdown</code>, <code>down</code>, <code>downleft</code>/<code>leftdown</code></ul></dd>
</dl>

### Light Cycle
<dl>
    <dt><code>!&lt;id&gt; &lt;colors&gt;</code></dt>
    <dd>Pushes the button when the specified colors light up. Colors must be specified as single-letter abbreviations (<code>r</code>, <code>y</code>, <code>g</code>, <code>b</code>, <code>m</code>, <code>w</code>).</dd>
</dl>

### Round Keypad
<dl>
    <dt><code>!&lt;id&gt; press &lt;list&gt;</code></dt>
    <dd>Press a sequence of buttons in <strong>list</strong>, referenced by their button index<br />Buttons are numbered 1 through 8, with the top-most being 1 and each successive number going clockwise (top-right is 2, right is 3, etc.).</dd>
</dl>

### Safety Safe
<dl>
    <dt><code>!&lt;id&gt; &lt;dial&gt; &lt;amount&gt;</code></dt>
    <dd>Turns the given dial the given number of times.<br>
        <b>Dial</b> can be one of the following: <code>TL</code> <code>TM</code> <code>TR</code> <code>BL</code> <code>BM</code> <code>BR</code></dd>
    <dt><code>!&lt;id&gt; &lt;dial1&gt; &lt;dial2&gt; &lt;dial3&gt; &lt;dial4&gt; &lt;dial5&gt; &lt;dial6&gt;</dt>
    <dd>Turns every dial the given number of times.</dd>
    <dt><code>!&lt;id&gt; submit</code></dt>
    <dd>Pulls the lever.</dd>
</dl>

### Silly Slots
<dl>
    <dt><code>!&lt;id&gt; keep</code></dt>
    <dd>Keeps the slots</dd>
    <dt><code>!&lt;id&gt; pull</code></dt>
    <dd>Pulls the slots</dd>
</dl>

### Simon States
<dl>
    <dd><code>!&lt;id&gt; press &lt;list&gt;</code></dd>
    <dd>Press a sequences of buttons in <strong>list</strong>, referenced by their color<br /><em>Colors can be expressed as either their English name (red, blue, green, yellow), or as their initial letter (r, g, b, y).</em></dd>
</dl>

### Square Button
<dl>
    <dt><code>!&lt;id&gt; tap</code><br><code>!&lt;id&gt; click</code></dt>
    <dd>Presses and immediately releases the button.</dd>
    <dt><code>!&lt;id&gt; tap &lt;time&gt;</code><br><code>!&lt;id&gt; click &lt;time&gt;</code></dt>
    <dd>Presses and immediately releases the button at the specified time(s).<br><b>Time</b> is a list of either number of seconds remaining (such as <code>!1 tap 300</code>) or formatted timed (such as <code>!1 tap 2:15</code).</dd>
    <dt><code>!&lt;id&gt; hold</code></dt>
    <dd>Holds the button down.</dd>
    <dt><code>!&lt;id&gt; release &lt;time&gt;</code></dt>
    <dd>Releases the button at the specified time(s).</dd>
</dl>

### Two Bits
<dl>
    <dt><code>!&lt;id&gt; query &lt;code&gt;</dt>
    <dd>Queries the Two letter code</dd>
    <dt><code>!&lt;id&gt; submit &lt;code&gt;</dt>
    <dd>Submits the Two letter code</dd>
</dl>
