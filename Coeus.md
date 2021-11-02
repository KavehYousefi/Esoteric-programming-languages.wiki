<strong>Coeus</strong> is an esoteric programming language introduced by the <a href="https://esolangs.org/wiki/Main_Page Esolang" target="_blank">Esolang</a> user <i>Tetrapyronia</i> in 2020. The language operates upon one or more programs, each endowed with four registers as numerical storages. A fixed set of commands and one iteration construct are defined.


<h1>History</h1>
<p>
  Coeus has been introduced on <a href="https://esolangs.org/wiki/Main_Page" target="_blank">Esolang</a> on October 2, 2020 by the community user Tetrapyronia. The esoteric programming language is described as a derivation of concepts promulgated by <a href="https://esolangs.org/wiki/Collatz_function#Reduction_to_3-cell_brainfuck" target="_blank">3-cell brainfuck</a>, itself a constricted version of <a href="https://esolangs.org/wiki/Brainfuck" target="_blank">brainfuck</a> operating on three cells, each storing one non-negative number of no upper bound.
</p>


<h1>Architecture</h1>
<p>
  Coeus defines a program as an entity of four real-numbered registers, enumerated by the identifiers <i>A</i>, <i>B</i>, <i>C</i>, and <i>D</i>. At the time of a program's creation, register <i>A</i> is set to the initial value one (1), while the other three registers <i>B</i>, <i>C</i>, and <i>D</i> assume a default of zero (0). Commands exist to operate upon these registers, including a repetition construct which incites a subprogram for execution.
</p>


<h1>Syntax</h1>
<p>
  Coeus employs a subset of ASCII characters for its representation of statements: <code>abcdefghABCD[]</code>, discriminating betwixt lowercase and uppercase letters. All simple commands are represented by a compound of two characters, the first being the command name as a member of the set <code>abcdefgh</code>, the second belonging to the register names <code>A</code>, <code>B</code>, <code>C</code>, or <code>D</code>. The only iteration construct deviates from this convention by its more convoluted composite structure. Multiple statements per program are homologated, with no separating entity necessitated.
</p>
<p>
  The Coeus syntax can expressed in the Extended Backus-Naur form (EBNF) as follows:
</p>
<pre>
  commandList       := { command } ;
  command           := simpleCommand
                     | subprogramCommand ;
  simpleCommand     := commandName, registerName ;
  subprogramCommand := "[", registerName, registerName, "]", "[", commandList, "]", "[", commandList, "]" ;
  commandName       := "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" ;
  registerName      := "A" | "B" | "C" | "D" ;
</pre>


<h1>Instructions</h1>
<p>
  The Coeus instruction set is bifurcated into two categories of constructs: one set of commands manipulating one or more registers, and a sole iteration facility.
</p>

<h2>Overview</h2>

<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Effect</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>a<code><i>X</i></code></code></td>
      <td>Prints the value stored in the register <code><i>X</i></code>.</td>
    </tr>
    <tr>
      <td><code>b<code><i>X</i></code></code></td>
      <td>Multiplies the value of register A with that of register <code><i>X</i></code>, and stores the product in register A.</td>
    </tr>
    <tr>
      <td><code>c<code><i>X</i></code></code></td>
      <td>Sets the value of register <code><i>X</i></code> to its reciprocal, that is, to 1/<code><i>X</i></code>.</td>
    </tr>
    <tr>
      <td><code>d<code><i>X</i></code></code></td>
      <td>Increments the value of register <code><i>X</i></code> by one.</td>
    </tr>
    <tr>
      <td><code>e<code><i>X</i></code></code></td>
      <td>Decrements the value of register <code><i>X</i></code> by one.</td>
    </tr>
    <tr>
      <td><code>f<code><i>X</i></code></code></td>
      <td>Swaps the values of register A and register <code><i>X</i></code>.</td>
    </tr>
    <tr>
      <td><code>g<code><i>X</i></code></code>
      <td>Sets the value of register <code><i>X</i></code> to <i>n</i>, where A = k&middot;<code><i>X</i></code><sup>n</sup> and <code><i>X</i></code> does not divide k. This effectively computes the logarithm of A to the base <code><i>X</i></code>, that is, <code><i>X</i></code> = log<sub><code><i>X</i></code></sub>A.</td></td>
    </tr>
    <tr>
      <td><code>h<code><i>X</i></code></code></td>
      <td>Queries a user input and stores it in the register <code><i>X</i></code>. The input must be a real number, otherwise an error is signaled.</td>
    </tr>
    <tr>
      <td><code>[<code><i>X</i></code><code><i>Y</i></code>][<code><i>m</i></code>][<code><i>n</i></code>]</code></td>
      <td>Starts a new subprogram <code><i>s</i></code>, lets <code><i>s</i></code> process the command sequence <code><i>m</i></code>, and waits until <code><i>s</i></code> terminates; then repeats the commands <code><i>n</i></code> in the main program <code><i>p</i></code> until the register <code><i>s</i></code>.<code><i>Y</i></code> of subprogram <code><i>s</i></code> equals the register <code><i>p</i></code>.<code><i>X</i></code> of the main program.</td>
    </tr>
  </tbody>
</table>

<h2>Logarithm Command <code>g<code><i>X</i></code></code></h2>
<p>
  <p>
    The command <code>g<code><i>X</i></code></code> modifies the specified register, designated by <code><code><i>X</i></code></code>, to the value <i>n</i>, where holds:
  </p>
  <p>
    A = k·<code><i>X</i></code><sup>n</sup>
  </p>
<p>
<p>
  <p>
    This formula seems to be based upon the definition of the logarithm (<i>log</i>), whence it can be derived. The logarithm itself can be derived by the exponentiation operation
  </p>
  <p>
  x = b<sup>y</sup>
  </p>
  <p>
    involving the base <i>b</i>, exponent <i>y</i>, and result <i>x</i>, to become
  </p>
  <p>
    y = log<sub>b</sub>(x)
  </p>
  <p>
    with <i>y</i> denoting the logarithm value.
  </p>
</p>

<p>
  Mapping these mathematical terms to the symbols of the Coeus programming language, we obtain:
</p>
<ul>
  <li>The base <i>b</i> maps to Coeus' current value of the destination register <code><i>X</i></code>.</li>
  <li>The logarithm argument <i>x</i> maps to Coeus' register A.</li>
  <li>The exponent <i>y</i> maps to Coeus' new value of the destination register <i>n</i>.</li>
</ul>

In order to retrieve the desired value <i>n</i>, being the new value of the register <code><i>X</i></code>, we must apply the logarithm:

n = log<sub><code><i>X</i></code></sub>(A)

The role of the constant <i>k</i> is yet subject to further investigations.

<h2>Iteration</h2>
<p>
  Two significant aspects reside in the instruction <code>[<code><i>X</i></code><code><i>Y</i></code>][<code><i>m</i></code>][<code><i>n</i></code>]</code>: Imprimis, the only command capable of iteration is manifested in it; additionally, the only command reliant upon the creation of a subprogram is represented by it. Regarded in its first role, it also caters for the special case of a repetition transforming into a conditional, or <i>if</i>, statement.
</p>
<p>
  Let us designate <code><i>p</i></code> as the current or, from the conspectuity of this routine, main program. The instruction starts by its expectation of two registers' declaration: <code><i>X</i></code> and <code><i>Y</i></code>. Both of which can, of course, assume any of the names <i>A</i>, <i>B</i>, <i>C</i>, or <i>D</i>. We may designate <code><i>X</i></code> as the “check register” and <code><i>Y</i></code> as the “output register,” with a justification erelong to be adduced.
</p>
<p>
  The instruction, however, proceeds by accepting zero or more commands, denoted as <code><i>m</i></code> in the standard. The cynosure of our attention ought to be the fact that these commands are not to be processed by the main program <code><i>p</i></code> — they are instead intended for an independently working program. To this end, we now create a new program, known as the subprogram <code><i>s</i></code>. This subprogram <code><i>s</i></code>, pristine in all of its default register states, is created in the exact same fashion as our main program <code><i>p</i></code>; actually it does not even need awareness of its subordinate state. <code><i>s</i></code> simply operates upon the commands in <code><i>m</i></code>, and eventually terminates, with all registers retained in the state immediately before the completion. It is of uttermost importance that the registers of <code><i>s</i></code> are not reset or otherwise manipulated after the termination. These things settled, we designate the value of the register identified by the name <code><i>Y</i></code> of this subprogram <code><i>s</i></code> as <code><i>s</i></code>.<code><i>Y</i></code>. Some time ago, we decided to name <code><i>Y</i></code> the “output register”: This is because its value will be exported to the main program <code><i>p</i></code> for an upcoming comparison.
</p>
<p>
  As its desinent piece of information, the looping construct expects another sequence of zero or more commands, denoted by <code><i>n</i></code> in the instruction description, to be provided. The commands in <code><i>n</i></code> are intended for the main program <code><i>p</i></code>, but are not mandatorily executed. During the description of the instruction's register part <code>[<code><i>X</i></code><code><i>Y</i></code>]</code>, we named <code><i>X</i></code> the “check register”. This register of <code><i>p</i></code>, denoted as <code><i>p</i></code>.<code><i>X</i></code>, is juxtaposed with the subprogram register <code><i>s</i></code>.<code><i>Y</i></code>. If the value of <code><i>p</i></code>.<code><i>X</i></code> equals the content of <code><i>s</i></code>.<code><i>Y</i></code>, the commands <code><i>n</i></code> are simply skipped; otherwise, <code><i>n</i></code> is executed by the main program <code><i>p</i></code>. Another check occurs with the same conditions and ramifications. In simple words: The command sequence <code><i>n</i></code> is evaluated as long as <code><i>p</i></code>.<code><i>X</i></code> ≠ <code><i>s</i></code>.<code><i>Y</i></code>. The iteration ceases the moment that the check register <code><i>p</i></code>.<code><i>X</i></code> of main program <code><i>p</i></code> equals the output register <code><i>s</i></code>.<code><i>Y</i></code> of subprogram <code><i>s</i></code>.
</p>
<p>
  We model the concept of this iteration construct in the following pseudocode:
</p>
<pre>
  LET p ← the current (main) program.
  LET s ← a new subprogram.
  LET X ← read register name.  { The check  register of main program p. }
  LET Y ← read register name.  { The output register of subprogram s. }
  LET m ← read the command sequence for subprogram s.
  LET n ← read the command sequence for main program p.
  Ordain subprogram s to process the command sequence m.
  REPEAT
    IF p.X = s.Y THEN
      Terminate the loop.
    ELSE
      Ordain the main program p to process the command sequence n.
    END IF
  END REPEAT
</pre>


<h1>References</h1>

<p>[esolang2021coeus] Various, <i>Coeus - Esolang</i>, <a href="https://esolangs.org/wiki/Coeus" target="_blank">https://esolangs.org/wiki/Coeus</a>, accessed 2021-11-02.</p>

<p>[esolang2021collatz3cellbf] Various, <i>Collatz function - Esolang</i>, <a href="https://esolangs.org/wiki/Collatz_function#Reduction_to_3-cell_brainfuck" target="_blank">https://esolangs.org/wiki/Collatz_function#Reduction_to_3-cell_brainfuck</a>, accessed 2021-11-02.</p>

<p>[esolang2021brainfuck] Various, <i>brainfuck - Esolang</i>, <a href="https://esolangs.org/wiki/Brainfuck" target="_blank">https://esolangs.org/wiki/Brainfuck</a>, accessed 2021-11-02.</p>
