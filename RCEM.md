The esoteric programming language RCEM, an abbreviation for <i>Random Code Executation Machine</i>, and developed by the <a href="https://esolangs.org/wiki/Main_Page Esolang" target="_blank">Esolang</a> user “Feuermonster”, is founded upon a tape of ternary cells, unrestricted in their tally, and an auxiliary storage named <i>I-Cell</i> capable of maintaining a decimal integer.


<h1>Architecture</h1>
<p>
  The RCEM system's constituents embrace a tape of infinite size composed of ternary-valued random-access cells, and an auxiliary storage for a single integer number of unbounded magnitude in the negative and positive range, known as the <i>I-Cell</i>. Bilateral transfer betwixt the tape and the I-Cell is allowed, input and output facilities exist.
</p>

<h2>The Tape</h2>
<p>
  The tape realizes the concept of an infinite series of cells, accessible by means of a subscript or index, which is specified by a signed integer number. While not being restricted to a concrete enumeration scheme, adjacency among cells is expressed in subsequent application of indices: A cell <i>c<sub>i</sub></i>, located at the index <i>i</i>, is an immediate successor to the cell <i>c<sub>i-1</sub></i>, and an immediate predecessor to the cell <i>c<sub>i+1</sub></i>. Each cell can hold at an instant one of the ternary values 0, 1, or 2; the initial value defaults to 0. The following interpretation is allotted to the three possible digits, or <i>trits</i> (singular <i>trit</i>):
</p>

<table>
  <thead>
    <tr>
      <th>Digit</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>Represents the Boolean <i>false</i> value.</td>
    </tr>
    <tr>
      <td>1</td>
      <td>Represents the Boolean <i>true</i> value.</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Represents the “maybe” value. Its presence in the current cell at the time of a loop's entrance condition check always ensures the iteration's commencement.</td>
    </tr>
  </tbody>
</table>

<p>
  <p>
    If an operation performed upon a cell would cause a transgression of the valid range [0,2], the cell value <i>n</i> must be adjusted using the modulo operator in order to re-occupy the prescribed bounds, which is done by setting
  </p>
  <p>&nbsp;&nbsp;<i>n<sub>trit</sub></i> = <i>n</i> modulo 3</p>
</p>

<p>
  <p>
    The tape in its role as a conditory to the binary digits 0 and 1, even if augmented by an ambiguous third “maybe” value 2, permits its construe as an infinite stream of bits. If used in the manner of a binary sequence, the tape cells are to be regarded as increasing from the least significant to the most significant bit — or reformulated: the higher a cell's position, the higher its bit's value. Given the cells <i>c<sub>0</sub></i>, <i>c<sub>1</sub></i>, …, <i>c<sub>n</sub></i>, the resulting bit sequence amounts to 2<sup>0</sup> &middot; <i>c<sub>0</sub></i>, 2<sup>1</sup> &middot; <i>c<sub>1</sub></i>, …, 2<sup><i>n</i></sup> &middot; <i>c<sub>n</sub></i>. This convention affects in particular the instructions
  </p>
  <p>
    <code>m::<code><i>n<sub>1</sub><i></code>::<code><i>n<sub>2</sub><i></code></code>
  </p>
  <p>
    and
  </p>
  <p>
    <code>z::<code><i>n<sub>1</sub><i></code>::<code><i>n<sub>2</sub><i></code></code>,
  </p>
  <p>
    which see below.
  </p>
</p>

<h2>The I-Cell</h2>
<p>
  The I-Cell, defaulting like a tape cell to an initial zero value, realizes a specialized auxiliary storage for signed integer numbers of any range; hence the ternary nature and its restrictions as inflicted upon a tape cell are not imposed upon this particular unit. Dedicated instructions exist to manipulate, print, and transfer the bit representation from this place to the tape, and <i>vice versa</i>.
</p>
<p>
  The I-Cell may be utilized on those occasions where a binary representation lacks sufficiency, for example the printing of an ASCII character to the screen. In a case like this, the up to eight bits composing the character code and maintained on the tape must be transferred into the I-Cell as a decimal number, and this number, being the ASCII code, will be printed. Likewise, many arithmetic operations are facilitated by using this special cell as a temporary and/or final register.
</p>


<h1>Instructions</h1>
<p>
  Instructions in RCEM consist of digits, letters, and special characters; the set is fixed, custom operations cannot be defined. It resides as a peculiarity in the syntax that operations expecting a single argument are not especially separated by this succeeding piece of information, whereas those of dyadic nature prefix their argument section with two colons (<code>::</code>).
</p>
<p>
  The instruction set can be discriminated into three areas of responsibilities:
</p>
<ul>
  <li>Operations which query or modify the current tape cell.</li>
  <li>Operations which query or modify the I-Cell.</li>
  <li>Operations which communicate between the current tape cell and the I-Cell, adjoining both of the former two categories.</li>
</ul>

<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Effect</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>r<code><i>n</i></code></code></td>
      <td>Moves the current tape cell pointer <code><i>n</i></code> steps to the right.</td>
    </tr>
    <tr>
      <td><code>l<code><i>n<i></code></code></td>
      <td>Moves the current tape cell pointer <i>n</i> steps to the left.</td>
    </tr>
    <tr>
      <td><code>s<code><i>n<i></code></code></td>
      <td>Sets the value of the current tape cell to <i>n</i>, which can be any value from the set {0, 1, 2}.</td>
    </tr>
    <tr>
      <td><code>o_</code></td>
      <td>Prints out the value stored at the current tape cell.</td>
    </tr>
    <tr>
      <td><code>i_</code></td>
      <td>Reads a value from the input and stores it in the current tape cell.</td>
    </tr>
    <tr>
      <td><code>x_</code></td>
      <td>Sets the value of the current tape cell to a random value from the set {0, 1, 2}. No assumption is levied upon the quality or behavior of the randomization algorithm.</td>
    </tr>
    <tr>
      <td><code>^<code><i>n<i></code></code></td>
      <td>Sets the value of the current tape cell to its value XOR-combined with the value of the tape cell <code>n</code> positions to its right: <code>memory[pointer] = memory[pointer] XOR memory[pointer + <code><i>n<i></code>]</code>.</td>
    </tr>
    <tr>
      <td><code>+<code><i>n<i></code></code></td>
      <td>Sets the value of the current tape cell to its value AND-combined with the value of the tape cell <code>n</code> positions to its right: <code>memory[pointer] = memory[pointer] AND memory[pointer + <code><i>n<i></code>]</code>.</td>
    </tr>
    <tr>
      <td><code>c_</code></td>
      <td>Switches the value of the current tape cell, setting it to 1 if it equals 0, or to 0 if it equals 1. If the cell value equals 2, it remains unaffected.</td>
    </tr>
    <tr>
      <td><code>++</code></td>
      <td>Increases the value of the current tape cell by 1. If the new value would exceed the valid upper bound of 2, the new value will be adjusted using the formula <i>newValue = newValue modulo 3</i> prior to its insertion.</td>
    </tr>
    <tr>
      <td><code>--</code></td>
      <td>Decreases the value of the current tape cell by 1. If the new value would be less than the valid lower bound of 0, no change is imposed.</td>
    </tr>
    <tr>
      <td><code>2<code><i>n<i></code></code></td>
      <td>Sets the value of the current tape cell to <i>n</i> if it currently equals 2, otherwise does nothing.</td>
    </tr>
    <tr>
      <td><code>m+</code></td>
      <td>Increases the value of the I-Cell by 1.</td>
    </tr>
    <tr>
      <td><code>m-</code></td>
      <td>Decreases the value of the I-Cell by 1.</td>
    </tr>
    <tr>
      <td><code>mp</code></td>
      <td>Prints out the value of the I-Cell as a number.</td>
    </tr>
    <tr>
      <td><code>mo</code></td>
      <td>Prints out the value of the I-Cell as a character. The output is undefined if the I-Cell value is negative.</td>
    </tr>
    <tr>
      <td><code>mi</code></td>
      <td>Reads a value from the input and stores it in the I-Cell.</td>
    </tr>
    <tr>
      <td><code>m::<code><i>n<sub>1</sub><i></code>::<code><i>n<sub>2</sub><i></code></code></td>
      <td>Reads the values of the tape cells from the inclusive index <code><i>n<sub>1</sub><i></code> to the inclusive index <code><i>n<sub>2</sub><i></code> as bits of a binary sequence and stores its decimal value in the I-Cell. The effect is undefined if any of the source cells carries the value 2; it is, natheless, recommended to treat this case analogously to a digit of 1. The index <code><i>n<sub>1</sub><i></code> must be less than or equal to <code><i>n<sub>2</sub><i></code>, otherwise an error will be thrown. Do not forget that <code><i>n<sub>1</sub><i></code> defines the least significant bit (LSB) of the resulting decimal number's bit sequence, while <code><i>n<sub>2</sub><i></code> expresses its most significant bit (MSB).</td>
    </tr>
    <tr>
      <td><code>z::<code><i>n<sub>1</sub><i></code>::<code><i>n<sub>2</sub><i></code></code></td>
      <td>Reads the number stored in the I-Cell and transfers the bits of its binary representation into the tape cells starting at the inclusive index <code><i>n<sub>1</sub><i></code> and extending to the inclusive index <code><i>n<sub>2</sub><i></code>. The index <code><i>n<sub>1</sub><i></code> must be less than or equal to <code><i>n<sub>2</sub><i></code>, otherwise an error will be thrown. Do not forget that <code><i>n<sub>1</sub><i></code> defines the least significant bit (LSB) of the converted decimal number's bit sequence, while <code><i>n<sub>2</sub><i></code> expresses its most significant bit (MSB).</td>
    </tr>
  </tbody>
</table>


<h1>Control Flow</h1>
<p>
  The RCEM programming language offers several constructs for helming the control flow of a program, all of which are designed as iteration facilities. It shall be stressed, however, that simple conditionals, namely the <i>if</i> mechanism, boil down to loops of zero or one execution, thus being a special case of a repetition, and by this ultimately capable of emulation in this RCEM.
</p>
<p>
  Each of the five loop variants depends upon a certain configuration of the system to trigger, otherwise the ensconced commands will be ignored and skipped. It is significant to note that the control structure will <strong>always</strong> be executed if the current cell contains the sentinel value 2, eschewing the actual requirement stated for its activation. In any other case, the following rules apply:
</p>

<table>
  <thead>
    <tr>
      <th>Control structure</th>
      <th>Activation/Condition</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>(<code><i>x</i></code>)</code></td>
      <td>The code <code><i>x</i></code> will be executed if the current cell value equals 0, otherwise the code will be skipped. <code><i>x</i></code> will always be executed if the current cell's value equals 2.</td>
    </tr>
    <tr>
      <td><code>{<code><i>x</i></code>}</code></td>
      <td>The code <code><i>x</i></code> will be executed if the current cell value equals 1, otherwise the code will be skipped. <code>x</code> will always be executed if the current cell's value equals 2.</td>
    </tr>
    <tr>
      <td><code>/<code><i>x</i></code>\</code></td>
      <td>The code <code><i>x</i></code> will be executed if the current cell value equals 2, otherwise the code will be skipped. <code><i>x</i></code> will always be executed if the current cell's value equals 2.</td>
    </tr>
    <tr>
      <td><code>&lt;<code><i>x</i></code>&gt;</code></td>
      <td>The code <code><i>x</i></code> will be executed if the value of the I-Cell does not equal 0, otherwise the code will be skipped. <code>x</code> will always be executed if the current cell's value equals 2.</td>
    </tr>
    <tr>
      <td><code>[<code><i>x</i></code>]</code></td>
      <td>There is a random chance of 50% that the code <code><i>x</i></code> will be executed, otherwise it will be skipped. Conceptually, if there exists a function <code>Rnd(n)</code>, which returns for any positive, non-zero integer number <code>n</code> a randomly or pseudorandomly chosen non-negative integer value in the range [0,<code>n</code>-1], the code <code><i>x</i></code> will be executed if and only if <code>Rnd(2)</code> equals 1. The quality and nature of the underlying random selection is not subject to further regulation. <code><i>x</i></code> will always be executed if the current cell's value equals 2.</td>
    </tr>
  </tbody>
</table>


<h1>Lacunae in the Specification</h1>
<p>
  Cases of unspecified or underspecified formulations in the RCEM documentation have perforce been mended by aid of assumptions. This encompasses, among other things, the handling of the special “maybe” value two (2) as a tape cell content in circumstances which necessitate a tape section's interpretation as a binary sequence. The choice has been to treat the number two analogously to a one (1).
</p>
<p>
  <p>
    Furthermore, decrementing a tape cell currently storing a value of zero (0) or accepting user input interpretable as a negative number, which would violate the valid ternary range of [0, 2] akin to an increment aboon the upper bound, cannot be ascertained with perfect confidence to rely upon the same, or even a similar, formula stated in the documentation in accordance with the sense of:
  </p>
  <p>&nbsp;&nbsp;<i>cellValue<sub>new</sub></i> = <i>cellValue<sub>current</sub></i> modulo 3</p>
  <p>
    Whether the ultimate cell value should be a “wrapped around” version of the raw new value, or the deduction be simply ignored so as to halt at zero, cannot be decided upon conclusively. The latter case has been chosen in this implementation as canonical.
  </p>
</p>
<p>
  In a very like consideration, the I-Cell remains dubious in regard to its negative manifestation. It is true that no limits are defined on either laterality of its numeric gamut, yet two cases elude concrete specification for values less than zero:
</p>
<ol>
  <li>If intent on transferring the decimal I-Cell value to the tape, the binary representation of a negative base-10 quantity ought to be assumed in one of several possible ways, the two most popular of which are the two's complement and the one's complement, the former more widespread in use.</li>
  <li>If intent on printing the I-Cell content as an ASCII character, a negative value does not map to any valid output.</li>
</ol>
<p>
  <p>
    The second point of dispute, involving the ASCII output, reaches into the positive direction with values larger than 255 being formally not specified as fit for the range. However, a translation by wrapping around any decimal value <i>n</i>, intended to be translated into its ASCII counterpart, using the formula
  </p>
  <p>&nbsp;&nbsp;<i>n<sub>new</sub></i> = <i>n</i> modulo 256</p>
  <p>
    at least caters for a reasonable solution to this contention.
  </p>
</p>
<p>
  In order to fixate the specification, we apportion the principles of least astonishment to the first issue by assuming a two's complement as the standardized representation for any decimal number, positive, zero, or negative. Nevertheless, in the current iteration of the implementation no provisions are made to encode, decode or check the I-Cell value's sign, adhering to simplicity athwart the benefit of robustness. In corollary, a negative number is transferred upon the tape as accorded by the Common Lisp system.
</p>
<p>
  The second predicament concurs with the notions and compromises explicated above by foregoing a particular handling of problematic values in the version of the program at hand. It is expected that an error, originating in the Common Lisp implementation's native library, is signaled for a negative character code.
</p>
<p>
  The bilaterally infinite nature of the tape conditions the inquiry about the initial state of the current cell pointer. Its position in the tape is not explicitly stated in the specification; hence, by conventions relating to analogous cases involving array and list handling, the pointer shall at the start of the program point to the position zero (0). This choice is justified by the median location of the zero value amidst the two unbounded expansions, as well as the special role of this index in referring to the first element in most sequences.
</p>


<h1>References</h1>

<p>[esolang2021rcem] Various, <i>RCEM - Esolang</i>, <a href="https://esolangs.org/wiki/RCEM" target="_blank">https://esolangs.org/wiki/RCEM</a>, accessed 2021-11-02.</p>

<p>[wikipedia2021ternary] Wikipedia, <i>Ternary numeral system - Wikipedia</i>, <a href="https://en.wikipedia.org/wiki/Ternary_numeral_system" target="_blank">https://en.wikipedia.org/wiki/Ternary_numeral_system</a>, accessed 2021-11-02 — Describes the ternary numeral system.</p>
