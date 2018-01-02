This page lists the Twitch commands currently supported by modded KTANE modules. In the game, every command must be prepended by <code>!</code> plus a numeric ID identifying the module, for example: <code>!47 submit</code>.

**Jump to:** [Adjacent Letters](#adjacent-letters) | [Adventure Game](#adventure-game) | [Astrology](#astrology) | [Battleship](#battleship) | [Blind Alley](#blind-alley) | [Broken Buttons](#broken-buttons) | [The Bulb](#the-bulb) | [Caesar Cipher](#caesar-cipher) | [Cheap Checkout](#cheap-checkout) | [Chess](#chess) | [Color Flash](#color-flash) | [Color Math](#color-math) | [Colored Squares](#colored-squares) | [Complicated Buttons](#complicated-buttons) | [Connection Check](#connection-check) | [Coordinates](#coordinates) | [Crazy Talk](#crazy-talk) | [Creation](#creation) | [Cryptography](#cryptography) | [Double-Oh](#double-oh) | [Fast Math](#fast-math) | [Follow the Leader](#follow-the-leader) | [Foreign Exchange Rates](#foreign-exchange-rates) | [Forget Me Not](#forget-me-not) | [Friendship](#friendship) | [The Gamepad](#the-gamepad) | [Hexamaze](#hexamaze) | [HTTP Response](#http-response) | [Light Cycle](#light-cycle) | [Lights Out](#lights-out) | [Listening](#listening) | [Logic](#logic) | [Laundry](#laundry) | [Minesweeper](#minesweeper) | [Modules Against Humanity](#modules-against-humanity) | [Monsplode, Fight!](#monsplode-fight) | [Morsematics](#Morsematics) | [Mouse in the Maze](#mouse-in-the-maze) | [Mystic Square](#mystic-square) | [Needy Button Masher](#needy-button-masher) | [Neutralization](#neutralization) | [Only Connect](#only-connect) | [Orientation Cube](#orientation-cube) | [Piano Keys](#piano-keys) | [Point of Order](#point-of-order) | [Probing](#probing) | [QR Code](#qr-code) | [Rock-Paper-Scissors-Lizard-Spock](#rock-paper-scissors-lizard-spock) | [Round Keypad](#round-keypad) | [Rubik’s Cube](#rubiks-cube) | [Safety Safe](#safety-safe) | [Screw](#screw) | [Semaphore](#semaphore) | [Silly Slots](#silly-slots) | [Skewed Slots](#skewed-slots) | [Simon Screams](#simon-screams) | [Simon States](#simon-states) | [Souvenir](#souvenir) | [Square Button](#square-button) | [Symbolic Password](#symbolic-password) | [Text Field](#text-field) | [Tic-Tac-Toe](#tic-tac-toe) | [Timezones](#timezones) | [Turn the Key](#turn-the-key) | [Turn the Keys](#turn-the-keys) | [Two Bits](#two-bits) | [Web Design](#web-design) | [Who's that Monsplode](#whos-that-monsplode) | [Wire Placement](#wire-placement) | [Word Search](#word-search) | [Yahtzee](#yahtzee) | [Zoo](#zoo)

## Adjacent Letters
> <dl>
>     <dt><code>set [letters]</code></dt>
>     <dd>Sets the buttons with the specified letters and unsets all the others.</dd>
>     <dt><code>submit</code></dt>
>     <dd>Pushes the submit button.</dd>
> </dl>

## Adventure Game
> <dl>
>     <dt><code>cycle stats</code></dt>
>     <dd>Cycles the Stats.</dd>
>     <dt><code>cycle items</code> or <code>cycle weapons</code> or <code>cycle inventory</code></dt>
>     <dd>Cycles through the Inventory.</dd>
>     <dt><code>use [item]</code></dt>
>     <dd>Uses the specified item.</dd>
> </dl>

## Astrology
> <dl>
>     <dt><code>press [button]</code></dt>
>     <dd>Presses the specified button. Valid button names are: <ul>
>        <li>For Good Omen: <code>good</code>, <code>good omen</code>
>        <li>For Poor Omen: <code>bad</code>, <code>bad omen</code>, <code>poor</code>, <code>poor omen</code>
>        <li>For No Omen: <code>no</code>, <code>no omen</code>
>       </ul></dd>
>     <dt><code>press [button] on [digit]</code></dt>
>     <dd>Presses the specified button when the timer contains the specified digit. Valid button names are the same as above.</dd>
> </dl>

## Battleship
> <dl>
>     <dt><code>radar [coordinates]</code> or <code>scan [coordinates]</code></dt>
>     <dd>Uses the Radar tool on a set of coordinates (A1–E5), separated by spaces.</dd>
>     <dt><code>miss [coordinates]</code> or <code>water [coordinates]</code></dt>
>     <dd>Uses the Water tool on a set of coordinates (A1–E5), separated by spaces.</dd>
>     <dt><code>hit [coordinates]</code> or <code>torpedo [coordinates]</code></dt>
>     <dd>Uses the Torpedo tool on a set of coordinates (A1–E5), separated by spaces.</dd>
>     <dt><code>row [numbers]</code></dt>
>     <dd>Fills a set of rows with water. The rows are specified as numbers (1–5).</dd>
>     <dt><code>col [letters]</code></dt>
>     <dd>Fills a set of columns with water. The columns are specified as letters (A–E).</dd>
> </dl>

## Blind Alley
> <dl>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Presses the specified buttons, separated by spaces. Buttons can be identified as:<ul>
>         <li><code>tl</code>, <code>lt</code>, <code>tm</code>, <code>tc</code>, <code>mt</code>, <code>ct</code>, <code>tr</code>, <code>rt</code>, <code>ml</code>, <code>cl</code>, <code>lm</code>, <code>lc</code>, <code>mm</code>, <code>cm</code>, <code>mc</code>, <code>cc</code>, <code>mr</code>, <code>cr</code>, <code>rm</code>, <code>rc</code>, <code>bl</code>, <code>lb</code>, <code>bm</code>, <code>bc</code>, <code>mb</code>, <code>cb</code>, <code>br</code>, <code>rb</code> (where <code>t</code> = top, <code>b</code> = bottom, <code>l</code> = left, <code>r</code> = right, <code>m</code>/<code>c</code> = middle/center/centre); or
>         <li>the same but fully written out (e.g. <code>topleft</code>, <code>middlecenter</code>, <code>bottomcentre</code>, etc.).
>     </ul></dd>
> </dl>

## Broken Buttons
> <dl>
>     <dt><code>press "[button text]"</code> or <code>press [col] [row]</code></dt>
>     <dd>Presses a button based either on its text or its position. Top left is <code>1 1</code>.</dd>
>     <dt><code>submit [button position]</code></dt>
>     <dd>Presses either the <code>left</code> or <code>right</code> submit button.</dd>
> </dl>

## The Bulb
> <dl>
>     <dt><code>press o</code> or <code>press 0</code></dt>
>     <dd>Presses the O button.</dd>
>     <dt><code>press i</code> or <code>press 1</code></dt>
>     <dd>Presses the I button.</dd>
>     <dt><code>screw</code> or <code>screw in</code> or <code>screw it in</code></dt>
>     <dd>Screws the bulb in.</dd>
>     <dt><code>unscrew</code></dt>
>     <dd>Unscrews the bulb.</dd>
>     <dt><code>[command], [command], ...</code></dt>
>     <dd>Performs a sequence of the above commands. For example: <code>press O, unscrew, press I, O, screw</code>.</dd>
> </dl>

## Caesar Cipher
> <dl>
>     <dt><code>press [letters]</code></dt>
>     <dd>Inputs the specified sequence of letters. (Note that the module will always issue a strike or solve after 5 letters, no sooner, no later.)</dd>
> </dl>

## Cheap Checkout
> <dl>
>     <dt><code>submit [change]</code></dt>
>     <dd>Submits the specified amount of change.</dd>
>     <dt><code>submit</code></dt>
>     <dd>Presses the submit button.</dd>
>     <dt><code>clear</code></dt>
>     <dd>Presses the clear button.</dd>
>     <dt><code>items</code></dt>
>     <dd>Cycles through all of the items that are present.</dd>
> </dl>

## Chess
> <dl>
>      <dt><code>cycle</code></dt>
>      <dd>Cycles through positions 1-6</dd>
>      <dt><code>press [buttons]</code></dt>
>      <dd>Presses the specified <code>[buttons]</code>.  The buttons can be from A-F and 1-6</dd>
> </dl>

## Color Flash
> <dl>
>     <dt><code>press [button] [index]</code></dt>
>     <dd>Presses the button at the given index in the sequence. <code>[button]</code> can either be <code>yes</code> or <code>no</code>, or a one letter abbreviation (<code>y</code> or <code>n</code>). <code>[index]</code> must be the index (in the range <code>1</code> to <code>8</code> inclusive) in the sequence to press at, or <code>any</code> if the button is to be pressed at any given index.</dd>
> </dl>

## Color Math
> <dl>
>     <dt><code>set [color],[color],[color],[color]</code></dt>
>     <dd>Sets the colors of right side LEDs from top to bottom. <code>[color]</code> must be a one letter abbreviation b, g, p, y, w, m, r, o, a and k which stands for blue, green, purple, yellow, white, magenta, red, orange, gray and black, respectively.</dd>
>     <dt><code>submit</code></dt>
>     <dd>Presses the submit button.</dd>
> </dl>

## Colored Squares
> <dl>
>     <dt><code>[color]</code></dt>
>     <dd>Presses every button of the specified color.<br>Accepted colors are: <code>white</code>, <code>red</code>, <code>blue</code>, <code>green</code>, <code>yellow</code>, <code>magenta</code>.</dd>
>     <dt><code>col</code> or <code>column</code></dt>
>     <dd>Presses every non-white button in the first column that has any non-white buttons.</dd>
>     <dt><code>row</code></dt>
>     <dd>Presses every non-white button in the first row that has any non-white buttons.</dd>
> </dl>

## Complicated Buttons
> <dl>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Presses the specified buttons, separated by spaces or commas.<br>The buttons go by many names, e.g. <code>top</code>/<code>middle</code>/<code>bottom</code>, <code>first</code>/<code>second</code>/<code>third</code>, etc.</dd>
> </dl>

## Connection Check
> <dl>
>     <dt><code>submit [answers]</code></dt>
>     <dd>Submits the specified answer, consisting of four words (<code>true</code>/<code>green</code> or <code>false</code>/<code>red</code>) separated by spaces.</dd>
> </dl>

## Coordinates
> <dl>
>     <dt><code>cycle</code></dt>
>     <dd>Slowly cycles through all the clues on the module.</dd>
>     <dt><code>submit [answer]</code></dt>
>     <dd>Submits the first clue that begins with <code>answer</code>. For example, to submit “1 left 1 down from 12 o’clock”, it may be sufficient to write <code>submit 1 left</code>.</dd>
>     <dt><code>submit chinese [number]</code></dt>
>     <dd>Submits the clue that consists of the Chinese numerals for the specified number. For example, <code>submit chinese 47</code> will submit 四十七 if present.</dd>
> </dl>

## Crazy Talk
> <dl>
>     <dt><code>toggle [down time] [up time]</code></dt>
>     <dd>Toggles the Switch on the matching seconds digit of [down time] and [up time]</dd>
> </dl>

## Creation
> <dl>
>     <dt><code>combine [element 1] [element 2]</code></dt>
>     <dd>Combines <code>[element 1]</code> and <code>[element 2]</code>.</dd>
> </dl>

## Cryptography
> <dl>
>     <dt><code>press [letters]</code></dt>
>     <dd>Presses the letters specified. Letters may be separated by spaces if you wish.</dd>
> </dl>

## Double-Oh
> <dl>
>     <dt><code>cycle</code></dt>
>     <dd>Slowly presses each button three times, thus cycling through the buttons without changing the current location in the grid.</dd>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Presses the specified sequence of buttons. Valid button names are: <code>horiz1</code> (↔), <code>horiz2</code> (⇔), <code>vert1</code> (↕), <code>vert2</code> (⇕) and <code>submit</code> (▣).</dd>
> </dl>

## Fast Math
> <dl>
>     <dt><code>go</code></dt>
>     <dd>Presses the GO! button.</dd>
>     <dt><code>submit [answer]</code></dt>
>     <dd>Enters specified two digits numbers (00-99) in the keypad and automatically submit the answer.</dd>
> </dl>

## Follow the Leader
> <dl>
>     <dt><code>cut [wires]</code></dt>
>     <dd>Cuts the wires clockwise from each number specified. For example, <code>cut 1</code> cuts the wire clockwise from plug 1.</dd>
> </dl>

## Foreign Exchange Rates
> <dl>
>     <dt><code>press [button]</code></dt>
>     <dd>Pushes the specified button. Button can be identified as:<ul>
>         <li><code>tl</code>, <code>lt</code>, <code>tm</code>, <code>tc</code>, <code>mt</code>, <code>ct</code>, <code>tr</code>, <code>rt</code>, <code>ml</code>, <code>cl</code>, <code>lm</code>, <code>lc</code>, <code>mm</code>, <code>cm</code>, <code>mc</code>, <code>cc</code>, <code>mr</code>, <code>cr</code>, <code>rm</code>, <code>rc</code>, <code>bl</code>, <code>lb</code>, <code>bm</code>, <code>bc</code>, <code>mb</code>, <code>cb</code>, <code>br</code>, <code>rb</code> (where <code>t</code> = top, <code>b</code> = bottom, <code>l</code> = left, <code>r</code> = right, <code>m</code>/<code>c</code> = middle/center/centre);
>         <li>the same but fully written out (e.g. <code>topleft</code>, <code>middlecenter</code>, <code>bottomcentre</code>, etc.);
>         <li>a number, where 1 = top left and 9 = bottom right;
>     </ul></dd>
> </dl>

## Forget Me Not
> <dl>
>     <dt><code>press [list]</code></dt>
>     <dd>Enters the specified sequence of digits.</dd>
> </dl>

## Friendship
> <dl>
>     <dt><code>cycle</code></dt>
>     <dd>Cycles through the seven available Elements of Harmony by pressing the Down button 7 times slowly.</dd>
>     <dt><code>submit [elements]</code></dt>
>     <dd>Attempts to find any of the specified Elements of Harmony and submits the first one present on the module. Acceptable Elements of Harmony are as listed in the module’s manual.</dd>
> </dl>

## The Gamepad
> <dl>
>     <dt><code>submit [sequence]</code></dt>
>     <dd>Submits a space separated sequence. Acceptable sequence items: <ul><li>Spelled out: <code>left</code> <code>right</code> <code>up</code> <code>down</code> <code>alpha</code> <code>beta</code><li>Abbreviated: <code>l</code> <code>r</code> <code>u</code> <code>d</code> <code>a</code> <code>b</code></ul></dd>
> </dl>

## Hexamaze
> <dl>
>     <dt><code>move [moves]</code></dt>
>     <dd>Performs a sequence of moves, separated by spaces. Acceptable names for the directions are:<ul><li>cardinal: <code>nw</code>, <code>n</code>, <code>ne</code>, <code>se</code>, <code>s</code>, <code>sw</code><li>clockface: <code>10</code>, <code>12</code>, <code>2</code>, <code>4</code>, <code>6</code>, <code>8</code><li>English: <code>upleft</code>/<code>leftup</code>, <code>up</code>, <code>upright</code>/<code>rightup</code>, <code>downright</code>/<code>rightdown</code>, <code>down</code>, <code>downleft</code>/<code>leftdown</code></ul></dd>
> </dl>

## HTTP Response
> <dl>
>     <dt><code>resp [code]</code></dt>
>     <dd>Enters the specified 3 digit response code.</dd>
> </dl>

## Light Cycle
> <dl>
>     <dt><code>[colors]</code></dt>
>     <dd>Pushes the button when the specified colors light up. Colors must be specified as single-letter abbreviations (<code>r</code>, <code>y</code>, <code>g</code>, <code>b</code>, <code>m</code>, <code>w</code>).</dd>
> </dl>

## Lights Out
> <dl>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Presses the specified buttons, separated by spaces. Buttons are referenced by their index in left-to-right reading order, starting from <code>1</code> for the top-left button, ending at <code>9</code> for the bottom-right button.</dd>
> </dl>

## Listening
> <dl>
>     <dt><code>press play</code></dt>
>     <dd>Plays the sound effect the listening module has</dd>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Presses the specified buttons. Buttons may be separated by spaces or entered as one word. The buttons are <code>$</code>, <code>#</code>, <code>*</code>, <code>&</code>
> </dl>

## Logic
> <dl>
>     <dt><code>submit [bool] [bool]</code></dt>
>     <dd>Sets the state of top and bottom buttons respectively and then automatically submits the answer. <code>[bool]</code> can be <code>false</code>, <code>f</code>, <code>true</code>, or <code>t</code>.</dd>
> </dl>

## Laundry
> <dl>
>     <dt><code>set [mode] [option]</code></dt>
>     <dd>Sets the specific <code>[mode]</code> to the desired <code>[option]</code>.  <code>[mode]</code> can be one of <code>wash</code> <code>dry</code> <code>iron</code> <code>special</code>. <code>[option]</code> is what is listed by name in the manual for Laundry, under Laundry symbols. If there is a temperature setting, it can be specified in either C or F, or the C/F can be omitted entirely.  You can also reference the <code>[option]</code> as a number from 0 to however many exist for <code>[mode]</code>.
>      <dt><code>set all [wash option],[dry option],[iron option],[special option]</dt>
>      <dd>Sets All four options at once.  Each option is separated by comma.</dd>
>      <dt><code>insert coin</code></dd>
>      <dd>Starts the Laundry cycle. If the settings are wrong, you lose a sock and gain a strike.</dd>
> </dl>

## Minesweeper
> <dl>
>     <dt><code>dig [colour]</code></dt>
>     <dd>Digs the specified color.  None of the other commands will work till this is done correctly.</dd>
>     <dt><code>dig [x] [y]</code></dt>
>     <dd>Digs the specified <code>[x]</code> and <code>[y]</code> coordinate</dd>
>     <dt><code>flag [x] [y]</code></dt>
>     <dd>Flags the specified <code>[x]</code> and <code>[y]</code> coordinate</dd>
>     <dt><code>[x] [y]</code></dt>
>     <dd>Performs the last action you did on the specified <code>[x]</code> and <code>[y]</code> coordinate.</dd>
>     <dt>Command chaining</dt>
>     <dd>Commands can be chained as <code>dig [x] [y];[x] [y];[x] [y];flag [x] [y];dig [x] [y]</code> A semicolon is used to separate the commands.</dd>
> </dl>

## Modules Against Humanity
> <dl>
>     <dt><code>press reset</code></dt>
>     <dd>Resets the Black and White cards both to card 1</dd>
>     <dt><code>press submit</code></dt>
>     <dd>Submits the displayed cards</dd>
>     <dt><code>move [color] [offset]</code>
>     <dd>Moves the specified <code>[color]</code> card to the specified <code>[offset]</code>.  <code>[color]</code> can be <code>white</code> or <code>black</code>. <code>[offset]</code> is a number either positive or negative.</dd>
> </dl>

## Monsplode, Fight!
> <dl>
>     <dt><code>press [position]</code></dt>
>     <dd>Pushes button in the specific position. Acceptable positions are <code>tl</code>,<code>tr</code>,<code>bl</code>, and <code>br</code>. Full name of the position such as <code>topleft</code> and reverse such as <code>lt</code> or <code>lefttop</code> will also work.</dd>
>     <dt><code>use [move]</code> or <code>[move]</code></dt>
>     <dd>Uses the specified move. Invalid move will be automatically ignored.</dd>
> </dl>

## Morsematics
> <dl>
>     <dt><code>lights on</code></dt>
>     <dd>Turns the Receive lights on, if they are currently off</dd>
>     <dt><code>lights off</code></dt>
>     <dd>Turns the Receive lights off, if they are currently on</dd>
>     <dt><code>transmit [morse_sequence]</code></dt>
>     <dd>Transmits the specified morse code. <code>.</code> for dot, <code>-</code> for dash.  Example: to transmit </code>X</code>, you would put <code>transmit -..-</code>.  Other aliases for <code>transmit</code> are <code>trans</code>, <code>xmit</code> and <code>tx</code></dd>
> </dl>

## Mouse in the Maze
> <dl>
>     <dt><code>move forward</code></dt>
>     <dd>Move one step forward.</dd>
>     <dt><code>move backward</code></dt>
>     <dd>Move one step backward.</dd>
>     <dt><code>turn left</code></dt>
>     <dd>Turns left.</dd>
>     <dt><code>turn right</code></dt>
>     <dd>Turns right.</dd>
>     <dt><code>submit</code></dt>
>     <dd>Presses the submit button.</dd>
>     <dt><code>[commands]</code></dt>
>     <dd>Any sequence of the above commands, separated by spaces or commas.</dd>
> </dl>

## Mystic Square
> <dl>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Pushes the specified buttons, separated by spaces. Buttons can be identified as:<ul>
>         <li><code>tl</code>, <code>lt</code>, <code>tm</code>, <code>tc</code>, <code>mt</code>, <code>ct</code>, <code>tr</code>, <code>rt</code>, <code>ml</code>, <code>cl</code>, <code>lm</code>, <code>lc</code>, <code>mm</code>, <code>cm</code>, <code>mc</code>, <code>cc</code>, <code>mr</code>, <code>cr</code>, <code>rm</code>, <code>rc</code>, <code>bl</code>, <code>lb</code>, <code>bm</code>, <code>bc</code>, <code>mb</code>, <code>cb</code>, <code>br</code>, <code>rb</code> (where <code>t</code> = top, <code>b</code> = bottom, <code>l</code> = left, <code>r</code> = right, <code>m</code>/<code>c</code> = middle/center/centre);
>         <li>the same but fully written out (e.g. <code>topleft</code>, <code>middlecenter</code>, <code>bottomcentre</code>, etc.);
>         <li>a number from 1–8, meaning to push the button with that number.
>     </ul></dd>
> </dl>

## Needy Button Masher
> <dl>
>     <dt><code>press [number]</code> or <code>mash [number]</code> or <code>push [number]</code></dt>
>     <dd>Presses the button on the module a given number of times.</dd>
> </dl>

## Neutralization
> <dl>
>     <dt><code>base [direction]</code></dt>
>     <dd>Changes the selected base, use <code>prev</code> for previous and <code>next</code> for next.</dd>
>     <dt><code>base [name]</code></dt>
>     <dd>Changes the selected base, valid names are <code>NH3</code>, <code>LiOH</code>, <code>NaOH</code>, and <code>KOH</code>.</dd>
>     <dt><code>conc set [num]</code></dt>
>     <dd>Sets the drop counts to desire value directly. <code>[num]</code> can be 0 to 99 inclusive.</dd>
>     <dt><code>conc var [num]</code></dt>
>     <dd>Adds or subtracts to the current drop counts. <code>[num]</code> can be -99 to 99 inclusive.</dd>
>     <dt><code>filter</code> or <code>toggle</code></dt>
>     <dd>Toggles the state of filter.</dd>
>     <dt><code>titrate</code> or <code>submit</code></dt>
>     <dd>Presses the titrate button.</dd>
> </dl>

## Only Connect
> **In Round 1 (Egyptian Hieroglyphs):**
> <dl>
>     <dt><code>press [hieroglyph]</code></dt>
>     <dd>Pushes the button with the specified Egyptian hieroglyph on it.<br>Acceptable hieroglyph are: <code>Two Reeds</code>, <code>Lion</code>, <code>Twisted Flax</code>, <code>Horned Viper</code>, <code>Water</code>, <code>Eye of Horus</code>.</dd>
>     <dt><code>press [button]</code></dt>
>     <dd>Pushes the button in the specified location. Acceptable locations are:<ul>
>         <li><code>tl</code>, <code>lt</code>, <code>tm</code>, <code>tc</code>, <code>mt</code>, <code>ct</code>, <code>tr</code>, <code>rt</code>, <code>bl</code>, <code>lb</code>, <code>bm</code>, <code>bc</code>, <code>mb</code>, <code>cb</code>, <code>br</code>, <code>rb</code> (where <code>t</code> = top, <code>b</code> = bottom, <code>l</code> = left, <code>r</code> = right, <code>m</code>/<code>c</code> = middle/center/centre);
>         <li>the same but fully written out (e.g. <code>topleft</code>, <code>bottomcentre</code>, etc.); or
>         <li>a number, where <code>1</code> = top left and <code>6</code> = bottom right.</ul></dd>
> </dl>
>
> **In Round 2 (Connecting Wall):**
> <dl>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Pushes the specified buttons, separated by spaces. Buttons can be identified as:<ul>
>         <li><code>tl</code>, <code>lt</code>, <code>tm</code>, <code>tc</code>, <code>mt</code>, <code>ct</code>, <code>tr</code>, <code>rt</code>, <code>ml</code>, <code>cl</code>, <code>lm</code>, <code>lc</code>, <code>mm</code>, <code>cm</code>, <code>mc</code>, <code>cc</code>, <code>mr</code>, <code>cr</code>, <code>rm</code>, <code>rc</code>, <code>bl</code>, <code>lb</code>, <code>bm</code>, <code>bc</code>, <code>mb</code>, <code>cb</code>, <code>br</code>, <code>rb</code> (where <code>t</code> = top, <code>b</code> = bottom, <code>l</code> = left, <code>r</code> = right, <code>m</code>/<code>c</code> = middle/center/centre);
>         <li>the same but fully written out (e.g. <code>topleft</code>, <code>middlecenter</code>, <code>bottomcentre</code>, etc.);
>         <li>a number, where <code>1</code> = top left and <code>9</code> = bottom right;
>         <li>the actual character on the button (e.g. <code>ū</code>, <code>ą</code>, <code>ĝ</code>, etc.).
>     </ul></dd>
> </dl>

## Orientation Cube
> <dl>
>     <dt><code>press [buttons]</dt>
>     <dd>Pushes the specified buttons, separated by spaces. Buttons can be identified as:<ul>
>         <li><code>l</code>, <code>r</code>, <code>ccw</code>, <code>cw</code>, <code>set</code>
>         <li>the same, but fully written out (e.g. <code>left</code>, <code>right</code>, <code>counterclockwise</code> etc...)
>         <li><code>submit</code> is the same as <code>set</code>
>     </ul></dd>
> </dl>

## Piano Keys
> <dl>
>     <dt><code>press [keys]</code> or <code>play [keys]</code></dt>
>     <dd>Presses the specified keys, separated by spaces. Each key consists of at least one character and at most two characters; the required character is the note letter (one of <code>A</code>, <code>B</code>, <code>C</code>, <code>D</code>, <code>E</code>, <code>F</code>, or <code>G</code>); the optional second character is the accidental (one of <code>#</code>, <code>b</code>, <code>♯</code>, or <code>♭</code>)</dd>
> </dl>

## Point of Order
> <dl>
>     <dt><code>play [rank/s] of [suit/s]</code></dt>
>     <dd>Turns over the cards and plays the first card that matches any one of the specified rank(s) and suit(s). For example, <code>play 4/5/Jack/Queen of Spades/Clubs</code> might play a 4 of Spades, a Queen of Clubs, or any other combination.
> </dl>

## Probing
> <dl>
>     <dt><code>cycle</code></dt>
>     <dd>Cycles through the wires in the form of 2-1, 3-1, 4-1, 5-1 and 6-1, then leaves one wire disconnected.</dd>
>     <dt><code>connect [red] [blue]</dt>
>     <dd>Connects the red wire to [red] and the Blue wire to [blue].  Red and blue are specified as a number from 1-6 inclusive</dd>
> </dl>

## QR Code
> <dl>
>     <dt><code>submit [number]</code></dt>
>     <dd>Submits the answer, must be 5-8 digits long.</dd>
> </dl>

## Rock-Paper-Scissors-Lizard-Spock
> <dl>
>     <dt><code>press [list]</code></dt>
>     <dd>Presses the specified sequence of buttons.<br />Button names are <code>rock</code>, <code>paper</code>, <code>scissors</code>, <code>lizard</code> and <code>spock</code>.</dd>
> </dl>

## Round Keypad
> <dl>
>     <dt><code>press [list]</code></dt>
>     <dd>Presses a sequence of buttons in <strong>list</strong>, referenced by their button index<br />Buttons are numbered 1 through 8, with the top-most being 1 and each successive number going clockwise (top-right is 2, right is 3, etc.).</dd>
> </dl>

## Rubik’s Cube
> <dl>
>     <dt><code>rotate</code></dt>
>     <dd>Rotates the cube around so you can see all the necessary colors.</dd>
>     <dt><code>reset</code></dt>
>     <dd>Resets the cube to the original state.</dd>
>     <dt><code>[moves]</code></dt>
>     <dd>Performs the specified sequence of moves, separated by spaces. Supported moves are: <code>U</code>, <code>L</code>, <code>F</code>, <code>R</code>, <code>D</code>, <code>B</code> (clockwise rotations); <code>U'</code>, <code>L'</code> etc. (counter-clockwise); and <code>U2</code>, <code>L2</code>, etc. (half-turns).
> </dl>

## Safety Safe
> <dl>
>     <dt><code>cycle</code></dt>
>     <dd>Turns all 6 dials exactly 12 times each at a reasonable pace for finding the click points.</dd>
>     <dt><code>[dial] [amount]</code></dt>
>     <dd>Turns the given dial the given number of times.<br><code>[dial]</code> can be one of the following:<ul>
>         <li><code>TL</code> <code>TM</code> <code>TC</code> <code>TR</code> <code>BL</code> <code>BM</code> <code>BC</code> <code>BR</code>. The Letters can also be swapped, so <code>LT</code> <code>MT</code> etc...
>         <li>You can also use the Full english names. so <code>TopLeft</code> <code>TopMiddle</code> etc... Swapping works here too.</ul></dd>
>     <dt><code>[dial1] [dial2] [dial3] [dial4] [dial5] [dial6]</code></dt>
>     <dd>Turns every dial the given number of times.</dd>
>     <dt><code>submit</code></dt>
>     <dd>Pulls the lever.</dd>
> </dl>

## Screw
> <dl>
>     <dt><code>unscrew</code></dt>
>     <dd>Unscrews the screw from the hole. Location of the screw is not needed.</dd>
>     <dt><code>screw [position]</code></dt>
>     <dd>Screws in the screw at specified position, available positions are:<ul>
>         <li><code>tl</code>, <code>lt</code>, <code>tm</code>, <code>mt</code>, <code>tr</code>, <code>rt</code>,<code>bl</code>, <code>lb</code>, <code>bm</code>, <code>mb</code>, <code>br</code>, <code>rb</code> (where <code>t</code> = top, <code>b</code> = bottom, <code>l</code> = left, <code>r</code> = right, <code>m</code> = middle); or
>         <li>the same but fully written out (e.g. <code>topleft</code>, <code>middlecenter</code>, etc.); or
>         <li>index of the screw hole from <code>1</code> to <code>6</code>.
>     </ul></dd>
>     <dt><code>press [button]</code></dt>
>     <dd>Presses the specific button. Can either be the letter on the button: <code>A</code>, <code>B</code>,  <code>C</code>, or <code>D</code> or the index of the button: <code>1</code>, <code>2</code>, <code>3</code>, or <code>4</code>.</dd>
> </dl>

## Semaphore
> <dl>
>     <dt><code>cycle</code></dt>
>     <dd>Cycles through all flags in order, then returns back to the flag the module was previously set to.</dd>
>     <dt><code>press left</code> or <code>move left</code></dt>
>     <dd>Presses the 'move left' button.</dd>
>     <dt><code>press right</code> or <code>move right</code></dt>
>     <dd>Presses the 'move right' button.</dd>
>     <dt><code>set [position]</code></dt>
>     <dd>Moves to the flag at the given position (1 is the first flag).</dd>
>     <dt><code>press ok</code></dt>
>     <dd>Presses the 'ok' button.</dd>
> </dl>

## Silly Slots
> <dl>
>     <dt><code>keep</code></dt>
>     <dd>Keeps the slots.</dd>
>     <dt><code>pull</code></dt>
>     <dd>Pulls the slots.</dd>
> </dl>

## Skewed Slots
> <dl>
>     <dt><code>submit [a] [b] [c]</code></dt>
>     <dd>Changes the slots to <code>[a]</code> <code>[b]</code> <code>[c]</code>, and then presses submit.</dd>
> </dl>

## Simon Screams
> <dl>
>     <dt><code>press [list]</code></dt>
>     <dd>Presses a sequence of buttons in <code>[list]</code>, referenced by their color.<br>Colors can be expressed as either their English name (<code>red</code>, <code>orange</code>, <code>yellow</code>, <code>green</code>, <code>blue</code>, <code>purple</code>), or as their initial letter (<code>r</code>, <code>o</code>, <code>y</code>, <code>g</code>, <code>b</code>, <code>p</code>).</dd>
> </dl>

## Simon States
> <dl>
>     <dt><code>press [list]</code></dt>
>     <dd>Presses a sequence of buttons in <code>[list]</code>, referenced by their color.<br>Colors can be expressed as either their English name (<code>red</code>, <code>blue</code>, <code>green</code>, <code>yellow</code>), or as their initial letter (<code>r</code>, <code>g</code>, <code>b</code>, <code>y</code>).</dd>
> </dl>

## Souvenir
> <dl>
>     <dt><code>answer [number]</code></dt>
>     <dd>Presses an answer identified by index. The answers are numbered vertically; thus, top-left is 1, bottom-left is 2, the next column is 3 and 4, and so on.</dd>
> </dl>

## Square Button
> <dl>
>     <dt><code>tap</code><br><code>click</code></dt>
>     <dd>Presses and immediately releases the button.</dd>
>     <dt><code>tap [time]</code><br><code>click [time]</code></dt>
>     <dd>Presses and immediately releases the button at the specified time(s).<br>Time is a list of either number of seconds remaining (such as <code>!1 tap 300</code>) or formatted time (such as <code>!1 tap 2:15</code>).</dd>
>     <dt><code>hold</code></dt>
>     <dd>Holds the button down.</dd>
>     <dt><code>release [time]</code></dt>
>     <dd>Releases the button at the specified time(s).</dd>
> </dl>

## Symbolic Password
> <dl>
>     <dt><code>cycle [commands]</code></dt>
>     <dd>Cycles the specified rows or columns. Possible commands include:
>       <dl>
>           <dt><code>left</code></dt><dd>Cycle the left column.</dd>
>           <dt><code>middle</code>/<code>center</code></dt><dd>Cycle the middle column.</dd>
>           <dt><code>right</code></dt><dd>Cycle the right column.</dd>
>           <dt><code>top left</code>/<code>upper left</code></dt><dd>Cycle the upper row to the left.</dd>
>           <dt><code>top right</code>/<code>upper right</code></dt><dd>Cycle the upper row to the right.</dd>
>           <dt><code>bottom left</code>/<code>lower left</code></dt><dd>Cycle the lower row to the left.</dd>
>           <dt><code>bottom right</code>/<code>lower right</code></dt><dd>Cycle the lower row to the right.</dd>
>       </dl>
>     </dd>
>     <dt><code>submit</code></dt>
>     <dd>Presses the submit button.</dd>
> </dl>

## Text Field
> <dl>
>     <dt><code>press [col],[row]</code></dt>
>     <dd>Presses the button based on a coordinate. Multiple coordinates can be entered separated by space. Invalid or repeated coordinates will be skipped automatically. <code>[col]</code> is 1 to 4 inclusive and <code>[row]</code> is 1 to 3 inclusive.</dd>
> </dl>

## Tic-Tac-Toe
> <dl>
>     <dt><code>[buttons]</code></dt>
>     <dd>Pushes the specified buttons, separated by spaces. Buttons can be identified as:<ul>
>         <li><code>tl</code>, <code>lt</code>, <code>tm</code>, <code>tc</code>, <code>mt</code>, <code>ct</code>, <code>tr</code>, <code>rt</code>, <code>ml</code>, <code>cl</code>, <code>lm</code>, <code>lc</code>, <code>mm</code>, <code>cm</code>, <code>mc</code>, <code>cc</code>, <code>mr</code>, <code>cr</code>, <code>rm</code>, <code>rc</code>, <code>bl</code>, <code>lb</code>, <code>bm</code>, <code>bc</code>, <code>mb</code>, <code>cb</code>, <code>br</code>, <code>rb</code> (where <code>t</code> = top, <code>b</code> = bottom, <code>l</code> = left, <code>r</code> = right, <code>m</code>/<code>c</code> = middle/center/centre);
>         <li>the same but fully written out (e.g. <code>topleft</code>, <code>middlecenter</code>, <code>bottomcentre</code>, etc.);
>         <li>a number, where <code>1</code> = top left and <code>9</code> = bottom right;
>         <li><code>0</code> or <code>pass</code> for the PASS buton.
>     </ul></dd>
> </dl>

## Timezones
> <dl>
>     <dt><code>submit ####</code></dt>
>     <dd>Submits the time answer </dd>
> </dl>

## Turn the Key
> <dl>
>     <dt><code>turn [m:ss]</code></dt>
>     <dd>Turns the Key at the specified time.</dd>
> </dl>

## Turn the Keys
> <dl>
>     <dt><code>turn [direction]</dt>
>     <dd>Turns the key specified by direction.  Direction can be the following: <ul>
>         <li><code>l</code>, <code>r</code>
>         <li>The fully spelled out english name: <code>left</code>, <code>right</code>
>     </ul></dd>
> </dl>

## Two Bits
> <dl>
>     <dt><code>press [buttons]</code></dt>
>     <dd>Presses the specified <code>[buttons]</code>. The Buttons are <code>B</code> <code>C</code> <code>D</code> <code>E</code> <code>G</code> <code>K</code> <code>P</code> <code>T</code> <code>V</code> <code>Z</code> <code>Query</code> <code>Submit</code>.  The <code>Query</code> and <code>Submit</code> needs to be separated from the rest of the buttons with spaces. The letter buttons however can have spaces omitted.</dd>
> </dl>

## Web Design
> <dl>
>     <dt><code>accept</code> or <code>acc</code></dt>
>     <dd>Presses the accept button on the module.</dd>
>     <dt><code>consider</code> or <code>con</code></dt>
>     <dd>Presses the consider button on the module.</dd>
>     <dt><code>reject</code> or <code>rej</code></dt>
>     <dd>Presses the reject button on the module.</dd>
> </dl>

## Who's that Monsplode
> <dl>
>     <dt><code>press [position]</code></dt>
>     <dd>Pushes button in the specific position. Acceptable positions are <code>l</code>,<code>r</code>,<code>left</code>, <code>right</code>, <code>1</code>, and <code>2</code>.</dd>
>     <dt><code>name [name]</code> or <code>[name]</code></dt>
>     <dd>Names the Monsplode. Invalid name will be automatically ignored.</dd>
> </dl>

## Wire Placement
> <dl>
>     <dt><code>cut [coordinates]</code></dt>
>     <dd>Cuts the wires connected to the specified coordinates.<br>Coordinates must be specified as <code>A1</code> to <code>D4</code>.</dd>
> </dl>

## Word Search
> <dl>
>     <dt><code>select [coordinate1] [coordinate2]</code> or <code>select [coordinate1] to [coordinate2]</code> or <code>select from [coordinate1] to [coordinate2]</code></dt>
>     <dd>Selects the word starting from <strong>coordinate1</strong> and ending at <strong>coordinate2</strong>.<br>Coordinates can be specified as either <code>A1</code> to <code>F6</code> or as <code>1,1</code> to <code>6,6</code> (no space after the comma allowed).</dd>
> </dl>

## Yahtzee
> <dl>
>     <dt><code>roll</code></dt>
>     <dd>Rolls the dice, keeping the same dice that are already kept.</dd>
>     <dt><code>roll until [number]</code></dt>
>     <dd>Repeatedly rolls the dice until one of the rolled dice shows the specified number.</dd>
>     <dt><code>keep [colors]</code></dt>
>     <dd>Keeps the specified dice only (and unkeeps any dice not specified), then rolls the remaining dice. <code>[colors]</code> is a comma-separated list of: <code>white</code>, <code>purple</code>, <code>blue</code>, <code>yellow</code>, <code>black</code>.</dd>
> </dl>

## Zoo
> <dl>
>     <dt><code>press [animal, animal, ...]</code></dt>
>     <dd>Opens the door and presses the specified animals that are present in the specified order.<br>Acceptable animal names are: <code>Ant</code>, <code>Apatosaurus</code>, <code>Bat</code>, <code>Bear</code>, <code>Beaver</code>, <code>Butterfly</code>, <code>Camel</code>, <code>Cat</code>, <code>Cobra</code>, <code>Cow</code>, <code>Crab</code>, <code>Dimetrodon</code>, <code>Dolphin</code>, <code>Dragonfly</code>, <code>Dromedary</code>, <code>Duck</code>, <code>Eagle</code>, <code>Elephant</code>, <code>Ferret</code>, <code>Flamingo</code>, <code>Fly</code>, <code>Fox</code>, <code>Frog</code>, <code>Giraffe</code>, <code>Goose</code>, <code>Gorilla</code>, <code>Hippopotamus</code>, <code>Horse</code>, <code>Hyena</code>, <code>Kangaroo</code>, <code>Koala</code>, <code>Lion</code>, <code>Llama</code>, <code>Lobster</code>, <code>Monkey</code>, <code>Mouse</code>, <code>Otter</code>, <code>Owl</code>, <code>Pig</code>, <code>Porcupine</code>, <code>Pterodactyl</code>, <code>Rabbit</code>, <code>Rhinoceros</code>, <code>Rooster</code>, <code>Salamander</code>, <code>Sea Horse</code>, <code>Seal</code>, <code>Skunk</code>, <code>Snail</code>, <code>Spider</code>, <code>Squirrel</code>, <code>Starfish</code>, <code>Stegosaurus</code>, <code>Swallow</code>, <code>Tortoise</code>, <code>Triceratops</code>, <code>Tyrannosaurus Rex</code>, <code>Viper</code>, <code>Warthog</code>, <code>Wolf</code> and <code>Woodpecker</code></dd>
> </dl>
