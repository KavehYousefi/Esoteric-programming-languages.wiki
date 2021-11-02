<h1>Introduction</h1>
<p>
  <strong>OREO</strong> is an output-only esoteric programming language created by the Esolang user <a href="https://esolangs.org/wiki/User:Kamish" target="_blank">Kamish</a>, belonging to the family of joke languages, and described by a very restricted set of instructions devised to textually represent the combinations of the <i>Oreo</i> cookies' constituents.
</p>


<h1>Concept</h1>
<p>
  The OREO programming language belongs to a particular class of esoteric languages known as "joke languages", the members of which are justified primarily or exclusively by virtue of their jocular effects; usefulness accounts for a coincidence at best.
</p>
<p>
  The name OREO is chosen as a euonym in order to allude to the cookie offered by the American company Mondelez International Inc., and renown for its peculiar structure, being tripartite with two dark biscuits surrounding a white disk composed of cream. The capability to disassemble the three constituents in order to produce various compositions of stacks has entered popular culture.
</p>
<p>
  The OREO programming language emulates this craft by associating a triplet of commands, called <code>RE</code>, <code>O</code>, and <code>&O</code>, the first one of which describes the cream, while the latter two represent biscuits. The combination of instructions forming a program constructs phrases conceptually visualizing the kinds of various Oreo cookies stackings.
</p>


<h1>Architecture</h1>
<p>
  An OREO program consists of an infinite tape the cells of which are arranged linearly. At any time, a single cell is memorized as the active or current cell, located under a mobile cursor, the <i>pointer</i>.
</p>
<p>
  Random access to the cells is neither provided nor necessary; navigation from the active cell to its immediate neighbor located dextrally establishes the only mode of locomotion along the tape. In corollary, at least conceptually, a linkage exists betwixt a cell and its successor.
</p>
<p>
  Each cell contains a non-negative integer value, also known as its <i>accumulator</i>. This value might be increased but not decremented. While being destitute of input facilities, the accumulator can be printed to the standard output by interpreting its value as an ASCII character code and writing the corresponding character to the destination conduit.
</p>


<h1>Syntax</h1>
<p>
  A piece of OREO code consists of zero or more commands, each a composite of one or two capital letters or the ampersand symbol <code>&</code>. Whitespaces in the form of spaces, tabs, newlines, linefeeds, and carriage returns are homologated betwixt instructions, but not as interstices of a command name. Any other character is proscribed. In the current iteration, no provisions for comments have been established.
</p>
<p>
  An Extended Backus-Naur form (EBNF) description of OREO's grammar is the following:
</p>
<pre>
  program     := { command | whitespaces } ;
  command     := "RE" | "O" | "&O" ;
  whitespaces := { whitespace } ;
  whitespace  := "\lf" | "\n" | "\r" | "\t" ;
</pre>


<h1>Commands</h1>
<p>
  The OREO language exhibits a limited gamut of capabilities, providing very rudimentary warklooms for tape traversal, cell modification, and display, yet most conspicuously lacking any input mechanism. The instruction set indeed overlaps three categories of actions, each satisfied with a single exemplar, and thus level with the tally of commands.
</p>
<ul>
  <li><strong>Iterative instructions:</strong> The only possible direction, to the right, is followed by invoking <code>O</code>.</li>
  <li><strong>Manipulative instructions:</strong> The active cell value can only be increased, at any instant by a quantity of one (1), using the <code>RE</code> command.</li>
  <li><strong>Interactive instructions:</strong> As an output-only language, OREO permits merely the display of the current cell value — barring from a program user-provided data — by a call to <code>&O</code>.</li>
</ul>
<p>
  The available commands together with their effects and contingent apostilles, complemented with the conceptual allusion to the <i>Oreo</i> cookie's parts, are expressed in the following table:
</p>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Effect</th>
      <th>Cookie constituent</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>RE</code></td>
      <td>Increases the current cell value by one.</td>
      <td>Cream</td>
    </tr>
    <tr>
      <td><code>O</code></td>
      <td>Moves the pointer one cell to the right.</td>
      <td>Biscuit</td>
    </tr>
    <tr>
      <td><code>&O</code></td>
      <td>Prints the ASCII character whose code is represented by the current cell's value. The effect is undefined if the value does not map to a valid ASCII character.</td>
      <td>Biscuit</td>
    </tr>
  </tbody>
</table>


<h1>Lacunae in the Specification</h1>
<p>
  The language specifications leaves several questions unanswered, including, but not limited to, the following:
</p>
<ol>
  <li>
    <p>How is the initial program state defined?</p>
    <p>Most importantly, does an initial tape cell exist or ought such be prepared using the <code>O</code> command?
    The provided example prepends its code with an <code>O</code> command.</p>
  </li>
  <li>
    <p>Does an imposition on the valid range for a cell value exist?</p>
    <p>
      Provided that the initial cell value equals zero, the only modifying command, <code>RE</code>, increases the accumulator, thus excluding negative integers from the gamut. However, by specifying that the cell value can be printed as an ASCII character, it is suggested that a range of [0,255] may not be violated for this particular purpose. Several possibilities are tenable, for instance:
      <ol>
        <li>Permitting an unbridled increase in the accumulator, thus encumbering the programmer with monitoring its sanity.</li>
        <li>Clamping the accumulator, that is, preventing it from exceeding the maximum ASCII character code 255.</li>
        <li>Wrapping the accumulator, that is, resetting its value to zero upon transgression of the ASCII maximum 255.</li>
        <li>Signaling an error upon exceeding the supremum; which is neither corroborated by any passage in the original specification, nor does it concord with potential evolutions of the language, for instance, by permitting arithmetic calculations on arbitrary large numbers in potential successors.</li>
      </ol>
    </p>
  </li>
  <li>
    <p>Are whitespace characters, including spaces, tabs, and newlines, homologated in the source code?</p>
    <p>The only extant example, <i>Hello, world!</i>, suggests such.</p>
  </li>
</ol>

<p>
  In response to these shortcomings, the following amendments have been adjudged for the specification's completion:
</p>
<ul>
  <li>The program starts with a single zero-valued cell, set as the active one, with any new cell sharing this minimum.</li>
  <li>The cell value is not restricted to any range and is hence allowed to rise infinitely. The obviation of conflicts with the ASCII character code range constitutes the programmer's onus.</li>
  <li>
    Whitespaces betwixt commands are permitted, which encompass exclusively the following:
    <table>
      <thead>
        <tr>
          <th>Character name</th>
          <th>ASCII name</th>
          <th>ASCII code (decimal)</th>
          <th>Representation or escape sequence</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Carriage return</td>
          <td>CR</td>
          <td>13</td>
          <td><code>\r</code></td>
        </tr>
        <tr>
          <td>Linefeed</td>
          <td>LF</td>
          <td>10</td>
          <td><code>\lf</code></td>
        </tr>
        <tr>
          <td>Newline</td>
          <td>LF</td>
          <td>10</td>
          <td><code>\n</code></td>
        </tr>
        <tr>
          <td>Space</td>
          <td>Space</td>
          <td>32</td>
          <td>&nbsp;</td>
        </tr>
        <tr>
          <td>Horizontal tab</td>
          <td>TAB</td>
          <td>9</td>
          <td><code>\t</code></td>
        </tr>
      </tbody>
    </table>
    Any other character is inflicted with proscription.
  </li>
</ul>


<h1>References</h1>

<p>[esolang2021oreo] Various, <i>OREO - Esolang</i>, <a href="https://esolangs.org/wiki/OREO" target="_blank">https://esolangs.org/wiki/OREO</a>, accessed 2021-11-02.</p>

<p>[esolang2021jokelanglist] Various, <i>Joke language list - Esolang</i>, <a href="https://esolangs.org/wiki/Joke_language_list" target="_blank">https://esolangs.org/wiki/Joke_language_list</a>, accessed 2021-11-02.</p>

<p>[sobey2021ascii] Porter Scobey, <i>Additional Reference Material | The Standard ASCII Character Set and Codes</i>, <a href="https://cs.smu.ca/~porter/csc/ref/ascii.html" target="_blank">https://cs.smu.ca/~porter/csc/ref/ascii.html</a>, accessed 2021-11-02 — ASCII character table.</p>

<p>[mondelez2021oreo] Mondelez Global Direct Inc., <i>OREO | Personalized Gifts, Recipes, and More</i>, <a href="https://www.oreo.com/" target="_blank">https://www.oreo.com/</a>, accessed 2021-11-02 — Homepage of the Oreo brand.</p>
