<strong>AEWNN</strong> constitutes an output-only esoteric programming language created by the Esolang user <a href="https://esolangs.org/wiki/User:ResU" target="_blank">ResU</a>, based upon variables as chief agents and their relationships as warklooms for programming effects.


<h1>Concept</h1>
<p>
  AEWNN, the name being an acronym for “<strong>A</strong>n <strong>e</strong>solang <strong>w</strong>ith <strong>n</strong>o <strong>n</strong>ame,” describes an esoteric programming language founded primarily on the manipulation of variables. A unique variable, unnamed but ubiquitous and called the <i>VariableWithNoName</i>, maintains an integer number in the range [0,52], its value's dispatchment being the only means available for setting the named placeholders' content. A fixed-size set of so called <i>letter variables</i>, each designated by exactly one letter not already occupied by a commad name, may store a single character, this being itself an letter from A to Z and a to z. The language operates by converting the unnamed variables numeric content to an alphabetic character for letter variables and <i>vice versa</i>.
</p>
<p>
  AEWNN belongs to the output-only species of languages, that is, data cannot be conveyed by the user to the program, but a unilateral communication from the system to the display exists.
</p>

<h2>The <i>VariableWithNoName</i></h2>
<p>
  Being a particular and unique entity, the <i>VariableWithNoName</i> establishes the only storage unit for numeric values, realized as non-negative integer numbers in the range [0,52]. Any attempt to manipulate the ensconced datum beyond this interval will incite an error. The value at the start of a program resort to the minimum zero (0).
</p>
<p>
  Lacking sophisticated arithmetic handles, the variable's operation is based upon the concept of dispatching: The numeric value may be modified by incrementing (<code>+</code> command), yet its intent is always to transliterate the numeric datum into a character and store this object in one of the letter variables, which see below. The transcription process operates in a bidirection manner, this a transfer from a letter variable's character object to a number in the <i>VariableWithNoName</i> manifested in the <i>revert</i> (<code>r</code>) instruction. Lacking a decrement operation, the <i>reset</i> instruction (<code>r2</code>) returns the variable to its initial zero state.
</p>

<h2>Letter Variables</h2>
<p>
  Letter variables, in contrast to the unnamed counterpart, exclusively receive and output a single character each. A finite set of variable names, any identified by a single letter, exists: <i>a</i>, <i>b</i>, <i>d</i>, <i>e</i>, <i>f</i>, <i>g</i>, <i>h</i>, <i>i</i>, <i>j</i>, <i>k</i>, <i>l</i>, <i>m</i>, <i>n</i>, <i>o</i>, <i>q</i>, <i>s</i>, <i>t</i>, <i>u</i>, <i>v</i>, <i>w</i>, <i>x</i>, <i>y</i>, <i>z</i>. Note that the command set, syntactically equiparate, forms a disjunct partition, that is, variable identifiers exclude the letters occupied by instruction names, namely: <i>c</i>, <i>p</i>, <i>r</i>.
</p>
<p>
  A variable can be printed via the <code>p</code> commands and its content transferred into the <i>VariableWithNoName</i> by aid of <code>r</code>.
</p>

<h2>Variable Interplay</h2>
<p>
  The capabilities of AEWNN do not encompass a method for a variable value's direct manipulation; instead, the <i>VariableWithNoName</i> must be queried for its numeric content which will be then transferred into one of the letter variables while concomitantly converting the number into a character according to number-letter mapping. If no destination is specified, the default variable <i>a</i> will be targeted.
</p>
<p>Purpose and limitations permit a rather concise description applicable to the course of an AEWNN program:</p>
<ul>
  <li>
    <p>Manipulate the character code stored in the <i>VariableWithNoName</i>.</p>
    <ul>
      <li>You may increment its value by one utilizing <code>+</code>.</li>
      <li>Repeated augmentation can be achieved by combination of the increment operator with the loop construct <code>[…]</code>; for example: <code>[27+]</code> will increase the value 27 times.</li>
      <li>To reset the value to the default of zero apply <code>r2</code>.</li>
      <li>If a character exists in a letter variable <code><i>letterVariable</i></code> whose code is desiderated, convert and transfer the value into the <i>VariableWithNoName</i> by mediation of <code>r<code><i>letterVariable</i></code></code>.</li>
    </ul>
  </li>
  <li>Having produced a character code which shall be printed, transfer it to the letter variable with the name <code><i>letterVariable</i></code> with <code>c<code><i>letterVariable</i></code></code>. If you omit the argument <code><i>letterVariable</i></code>, the standard variable <i>a</i> will be employed.</li>
  <li>Print the letter variable <code><i>letterVariable</i></code> using the command <code>p<i>letterVariable</i></code>. If the variable name is omitted, the standard variable <i>a</i> is assumed.</li>
  <li>You can print a space by stating it literally.</li>
</ul>
<p>
  The following pseudocode demonstrates the principles involved in the interchange of the values stored in the <i>VariableWithNoName</i> and a letter variable, as required by the <code>c</code> command.
</p>
<pre>
procedure convert (optional letterVariableName : character)
  let numericValue : (integer in [0,52]) ← VariableWithNoName.getValue()
  if letterVariableName ≠ null then
    letterVariables[letterVariableName] ← getLetterForValue(numericValue)
  else
    letterVariables["a"] ← getLetterForValue(numericValue)
  end if
end procedure
</pre>

<h2>Character Set</h2>
<p>
  The mapping of numeric values to characters, as counterdistinguished from most programming languages, does not subscribe to the ASCII standard, but instead the definition of ordinal numbers associated with the letters “A” through “Z” and “a” through “z”. The values 1 to 26 map to the majuscular letters, while the minuscules are covered by the positions 27 throughout 52. Digits and special symbols elude inclusion and thus cannot be represented nor displayed. Spaces as the only whitespace characters are introduced by literal insertion.
</p>
<table>
  <thead>
    <tr>
      <th>Number</th>
      <th>Letter</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>A</td>
    </tr>
    <tr>
      <td>2</td>
      <td>B</td>
    </tr>
    <tr>
      <td>3</td>
      <td>C</td>
    </tr>
    <tr>
      <td>4</td>
      <td>D</td>
    </tr>
    <tr>
      <td>5</td>
      <td>E</td>
    </tr>
    <tr>
      <td>6</td>
      <td>F</td>
    </tr>
    <tr>
      <td>7</td>
      <td>G</td>
    </tr>
    <tr>
      <td>8</td>
      <td>H</td>
    </tr>
    <tr>
      <td>9</td>
      <td>I</td>
    </tr>
    <tr>
      <td>10</td>
      <td>J</td>
    </tr>
    <tr>
      <td>11</td>
      <td>K</td>
    </tr>
    <tr>
      <td>12</td>
      <td>L</td>
    </tr>
    <tr>
      <td>13</td>
      <td>M</td>
    </tr>
    <tr>
      <td>14</td>
      <td>N</td>
    </tr>
    <tr>
      <td>15</td>
      <td>O</td>
    </tr>
    <tr>
      <td>16</td>
      <td>P</td>
    </tr>
    <tr>
      <td>17</td>
      <td>Q</td>
    </tr>
    <tr>
      <td>18</td>
      <td>R</td>
    </tr>
    <tr>
      <td>19</td>
      <td>S</td>
    </tr>
    <tr>
      <td>20</td>
      <td>T</td>
    </tr>
    <tr>
      <td>21</td>
      <td>U</td>
    </tr>
    <tr>
      <td>22</td>
      <td>V</td>
    </tr>
    <tr>
      <td>23</td>
      <td>W</td>
    </tr>
    <tr>
      <td>24</td>
      <td>X</td>
    </tr>
    <tr>
      <td>25</td>
      <td>Y</td>
    </tr>
    <tr>
      <td>26</td>
      <td>Z</td>
    </tr>
    <tr>
      <td>27</td>
      <td>a</td>
    </tr>
    <tr>
      <td>28</td>
      <td>b</td>
    </tr>
    <tr>
      <td>29</td>
      <td>c</td>
    </tr>
    <tr>
      <td>30</td>
      <td>d</td>
    </tr>
    <tr>
      <td>31</td>
      <td>e</td>
    </tr>
    <tr>
      <td>32</td>
      <td>f</td>
    </tr>
    <tr>
      <td>33</td>
      <td>g</td>
    </tr>
    <tr>
      <td>34</td>
      <td>h</td>
    </tr>
    <tr>
      <td>35</td>
      <td>i</td>
    </tr>
    <tr>
      <td>36</td>
      <td>j</td>
    </tr>
    <tr>
      <td>37</td>
      <td>k</td>
    </tr>
    <tr>
      <td>38</td>
      <td>l</td>
    </tr>
    <tr>
      <td>39</td>
      <td>m</td>
    </tr>
    <tr>
      <td>40</td>
      <td>n</td>
    </tr>
    <tr>
      <td>41</td>
      <td>o</td>
    </tr>
    <tr>
      <td>42</td>
      <td>p</td>
    </tr>
    <tr>
      <td>43</td>
      <td>q</td>
    </tr>
    <tr>
      <td>44</td>
      <td>r</td>
    </tr>
    <tr>
      <td>45</td>
      <td>s</td>
    </tr>
    <tr>
      <td>46</td>
      <td>t</td>
    </tr>
    <tr>
      <td>47</td>
      <td>u</td>
    </tr>
    <tr>
      <td>48</td>
      <td>v</td>
    </tr>
    <tr>
      <td>49</td>
      <td>w</td>
    </tr>
    <tr>
      <td>50</td>
      <td>x</td>
    </tr>
    <tr>
      <td>51</td>
      <td>y</td>
    </tr>
    <tr>
      <td>52</td>
      <td>z</td>
    </tr>
  </tbody>
</table>


<h1>Architecture</h1>
<p>
  AEWNN is not bound to any specific architecture, requiring merely the management of a finite set of variables. Variables do not participate in the intracies of scope and type safety, a corollary of this being plain in service and equally modest concerning efficiency impositions.
</p>


<h1>Syntax</h1>
<p>
  A minimalistic design is applied to AWENN's syntax, projected in the majority of instructions being restricted to single letters and reinforced in the same parsimony reserved for variables. Beside alphanumeric entities, the non-alphabetic component of which restricted to unsigned integers, merely the space and the symbol for opening and closing brackets are admitted.
</p>

<h2>Instructions</h2>
<p>
  Instructions are defined either by a single character, a character followed by a digit, a space and the bracket symbols <code>[</code> and <code>]</code>. The variant installed by a majority of the first type may optionally be prefixed by a single argument in the form of a letter variable name, which please see below.
</p>

<h2>Characters</h2>
<p>
  A restricted rendition of the ASCII repertoire is servicable to a program. The subset of the repertoire exhausted by the majuscular and minuscular letters determines the supreme elements of a program's structure, including both data and functions.
</p>

<h2>Numbers</h2>
<p>
  Numbers are integrated into the language in the form of non-negative integer numbers. Literals are stated directly merely in the context of an iteration construct's repetition tally. Intermediatary usages include the augmentation of the <i>VariableWithNoName</i>, in which case the interval of [0,52] must be abided with stricture.
</p>

<h2>Variables</h2>
<p>
  AEWNN distinguished betwixt two categories of variables: the singular <i>VariableWithNoName</i> and the letter variables. The <i>VariableWithNoName</i> exists and exercises latently, never being stated directly in the program code. Letter variables, on the other hand, are specified in a visible manner, addressed by a single character.
</p>

<h2>Disambiguity of Characters</h2>
<p>
  As stated above, the lack of overlapping distinguishes the name of a command from a variable. The following table describes the discrimination betwixt these entities along the axis of the characters, expressing in a juxtaposition a character and its role in a piece of AEWNN code:
</p>
<table>
  <thead>
    <tr>
      <th>Character</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>A</td>
      <td>-</td>
    </tr>
    <tr>
      <td>B</td>
      <td>-</td>
    </tr>
    <tr>
      <td>C</td>
      <td>-</td>
    </tr>
    <tr>
      <td>D</td>
      <td>-</td>
    </tr>
    <tr>
      <td>E</td>
      <td>-</td>
    </tr>
    <tr>
      <td>F</td>
      <td>-</td>
    </tr>
    <tr>
      <td>G</td>
      <td>-</td>
    </tr>
    <tr>
      <td>H</td>
      <td>-</td>
    </tr>
    <tr>
      <td>I</td>
      <td>-</td>
    </tr>
    <tr>
      <td>J</td>
      <td>-</td>
    </tr>
    <tr>
      <td>K</td>
      <td>-</td>
    </tr>
    <tr>
      <td>L</td>
      <td>-</td>
    </tr>
    <tr>
      <td>M</td>
      <td>-</td>
    </tr>
    <tr>
      <td>N</td>
      <td>-</td>
    </tr>
    <tr>
      <td>O</td>
      <td>-</td>
    </tr>
    <tr>
      <td>P</td>
      <td>-</td>
    </tr>
    <tr>
      <td>Q</td>
      <td>-</td>
    </tr>
    <tr>
      <td>R</td>
      <td>-</td>
    </tr>
    <tr>
      <td>S</td>
      <td>-</td>
    </tr>
    <tr>
      <td>T</td>
      <td>-</td>
    </tr>
    <tr>
      <td>U</td>
      <td>-</td>
    </tr>
    <tr>
      <td>V</td>
      <td>-</td>
    </tr>
    <tr>
      <td>W</td>
      <td>-</td>
    </tr>
    <tr>
      <td>X</td>
      <td>-</td>
    </tr>
    <tr>
      <td>Y</td>
      <td>-</td>
    </tr>
    <tr>
      <td>Z</td>
      <td>-</td>
    </tr>
    <tr>
      <td>a</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>b</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>c</td>
      <td>command</td>
    </tr>
    <tr>
      <td>d</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>e</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>f</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>g</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>h</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>i</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>j</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>k</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>l</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>m</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>n</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>o</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>p</td>
      <td>command</td>
    </tr>
    <tr>
      <td>q</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>r</td>
      <td>command</td>
    </tr>
    <tr>
      <td>s</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>t</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>u</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>v</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>w</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>x</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>y</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>z</td>
      <td>variable</td>
    </tr>
    <tr>
      <td>+</td>
      <td>command</td>
    </tr>
    <tr>
      <td>[</td>
      <td>command</td>
    </tr>
    <tr>
      <td>]</td>
      <td>command</td>
    </tr>
    <tr>
      <td> </td>
      <td>command</td>
    </tr>
  </tbody>
</table>

<h2>EBNF</h2>
<p>
  The grammar of AEWNN can be expressed in the following Extended Backus-Naur Form (EBNF) diagram:
</p>
<pre>
program        := { command } ;
command        := "+"
               |  "c" , { letterVariable }
               |  "p" , { letterVariable }
               |  "r" , { letterVariable }
               |  "r2"
               |  space
               |  "[", integer , { command } , "]" ;
space          := " " ;
letterVariable := "a" | "b" | "d" | "e" | "f" | "g" | "h" | "i" | "j"
               |  "k" | "l" | "m" | "n" | "o" | "q" | "s" | "t" | "u"
               |  "v" | "w" | "x" | "y" | "z" ;
integer        := digit , { digit } ;
digit          := "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
</pre>


<h1>Instructions</h1>
<p>
  AEWNN's command set encompasses routines for manipulating the multifarious variables, augmented by a single iteration facility.
</p>

<h2>Overview</h2>
<p>
  AEWNN avails the programmer with seven commands, summarized in the following table:
</p>
<table>
  <thead>
    <tr>
      <th>Instruction</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>+</code></td>
      <td>increment</td>
      <td>
        Increments the value of the <i>VariableWithNoName</i> by one. An error occurs if the valid upper threshold of 52 is violated.
      </td>
    </tr>
    <tr>
      <td><code>c<code><i>letterVariable</i></code></code></td>
      <td>convert</td>
      <td>
        Converts the value of the <i>VariableWithNoName</i> into the character associated with this number and stores the resulting datum in the letter variable with the name <code><i>letterVariable</i></code>. If omitted, the destination variable defaults to the standard letter variable <i>a</i>.
      </td>
    </tr>
    <tr>
      <td><code>p<code><i>letterVariable</i></code></code></td>
      <td>print</td>
      <td>
        Prints the character stored in the letter variable with the name <code><i>letterVariable</i></code>. If omitted, the source variable defaults to the standard letter variable <i>a</i>.
      </td>
    </tr>
    <tr>
      <td><code>r<code><i>letterVariable</i></code></code></td>
      <td>revert</td>
      <td>
        Retrieves the numeric value associated with the character stored in the letter variable with the name <code><i>letterVariable</i></code> and stores this number in the <i>VariableWithNoName</i>. If omitted, the source variable defaults to the standard letter variable <i>a</i>.
      </td>
    </tr>
    <tr>
      <td><code>r2</code></td>
      <td>reset</td>
      <td>
        Resets the <i>VariableWithNoName</i> to its default value of zero (0).
      </td>
    </tr>
    <tr>
      <td><code> </code></td>
      <td>space</td>
      <td>
        Prints a literal space.
      </td>
    </tr>
    <tr>
      <td><code>[<code><i>repetitions</i></code><code><i>commands…</i></code>]</code></td>
      <td>loop</td>
      <td>
        Repeats the command sequence composed of the zero or more <code><i>commands…</i></code> a tally of <code><i>repetitions</i></code> times. The <code><i>repetitions</i></code> must be a non-negative integer number greater than or equal to zero. In the latter case, the enclosed code will be skipped.
      </td>
    </tr>
  </tbody>
<table>

<h2>Increment</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>+</code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>increment () : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Increments the value of the <i>VariableWithNoName</i> by one.
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of unspecified type will occur if the <i>VariableWithNoName</i> transgresses the maximum value of 52, displaying the message <code>Value too big.</code></li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The value of the <i>VariableWithNoName</i> will be incremented by one.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>AEWNN code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Increment the value stored in the <i>VariableWithNoName</i> by one.</td>
        <td><code>+</code></td>
        <td><code>increment ()</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Convert</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>c<code><i>letterVariableName</i></code></code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <table>
    <tbody>
      <tr>
        <td><code><i>letterVariableName</i></code></td>
        <td>
          The name of the optional letter variable which should receive the converted value of the <i>VariableWithNoName</i>. If omitted, it defaults to the standard letter variable name <i>a</i>.
        </td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>convert (optional letterVariableName : character) : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Converts the value of the <i>VariableWithNoName</i> into the associated character and stores this datum in the letter variable specified by the <code><i>letterVariableName</i></code>. If the <code><i>letterVariableName</i></code> is omitted, the standard letter variable <i>a</i> is utilized.
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The letter variable specified by the <code><i>letterVariableName</i></code> or the standard letter variable <i>a</i> is modified.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>AEWNN code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Store the character associated with the number in the <i>VariableWithNoName</i> in the letter variable <i>b</i>.</td>
        <td><code>cb</code></td>
        <td><code>convert ("b")</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Print</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>p<code><i>letterVariableName</i></code></code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <table>
    <tbody>
      <tr>
        <td><code><i>letterVariableName</i></code></td>
        <td>
          The optional name of the letter variable whose value shall be printed. Defaults to the standard letter variable <i>a</i> on omission.
        </td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>print (optional letterVariableName : character) : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Prints the character stored in the letter variable specified by the <code><i>letterVariableName</i></code> to the standard output. If the variable is omitted, the standard letter variable <i>a</i> is instead queried.
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>A character is printed to the standard output channel.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>AEWNN code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Prints the character stored in the letter variable <i>b</i>.</td>
        <td><code>pb</code></td>
        <td><code>print ("b")</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Revert</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>r<code><i>letterVariableName</i></code></code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <table>
    <tbody>
      <tr>
        <td><code><i>letterVariableName</i></code></td>
        <td>
          The name of the latter variable whose maintained character shall be converted into an integer number and stored in the <i>VariableWithNoName</i>. If omitted, the variable name defaults to the standard <i>a</i>.
        </td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>revert (optional letterVariableName : character)</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Converts the character stored in the letter variable specified with the name <code><i>letterVariableName</i></code>, or the standard letter variable <i>a</i> if omitted, into its numeric value and stores this datum in the <i>VariableWithNoName</i>.
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>Modifies the value of the <i>VariableWithNoName</i>.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>AEWNN code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Store the integer number associated with the character in the letter variable <i>b</i> in the <i>VariableWithNoName</i>.</td>
        <td><code>rb</code></td>
        <td><code>revert ("b")</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Reset</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>r2</code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>reset () : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Resets the value stored in the <i>VariableWithNoName</i> to the default number of zero (0).
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The value of the <i>VariableWithNoName</i> will be modified to its default value of zero (0).</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>AEWNN code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Reset the <i>VariableWithNoName</i> to zero (0).</td>
        <td><code>r2</code></td>
        <td><code>reset ()</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Space</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code> </code></code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>space () : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Prints a single space to the standard output.
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>A space character is printed to the standard output channel.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>AEWNN code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Print the character stored in the letter variables <i>b</i> and <i>u</i>, separated by a single space.</td>
        <td><code>pb pu</code></td>
        <td><code>print ("b"); space (); print ("u")</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Loop</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>[<code><i>repetitions</i></code><code><i>commands…</i></code>]</code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <table>
    <tbody>
      <tr>
        <td><code><i>repetitions</i></code></td>
        <td>
          An non-negative integer number equal to or greater than zero which designates the number of times the following <code><i>commands…</i></code> shall be repeated. If equal to zero, the enclosed instructions will be simply skipped without processing.
        </td>
      </tr>
      <tr>
        <td><code><i>commands…</i></code></td>
        <td>
          A sequence of zero or more commands of any kind which shall be repeated a <code><i>repetitions</i></code> tally of times.
        </td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>loop (repetitions : (integer 0 *), commands : any[*]) : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Repeats the sequence of zero or more commands specified by the <code><i>commands…</i></code> a tally of <code><i>repetitions</i></code> times, before continuting with the subsequence instructions. If the <code><i>repetitions</i></code> equals zero, the enclosed <code><i>commands…</i></code> will simply be discarded. Nested loops are permissive to any depth, that is, the <code><i>commands…</i></code> may contain loop instructions themselves.
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidArgumentError</code> will occur if the <code><i>repetitions</i></code> is not an unsigned integer number equal to or greater than zero.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <p>None.</p>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>AEWNN code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Increment the <i>VariableWithNoName</i> three times.</td>
        <td><code>[3+]</code></td>
        <td><code>loop (3, increment ())</code></td>
      </tr>
    </tbody>
  </table>
</p>


<h1>Comments</h1>
<p>
  AWENN does not entail provisions for stating comments. It could be hypothecated that unreserved characters retain some potential to act as negligible, functioning as commentary elements. Yet, this is neither indicated in the specification nor conducive to future extensions, thus naturally denegating the materialization of this idea in an implementation.
</p>


<h1>Exceptions</h1>
<p>
  AEWNN innately defines a single error type of unspecified nature but mandated to display the message <code>Value too big.</code>. The want of substance, in conjunction with the implied tolerance to abnormalities in the original specification, justifies few critical conditions:
</p>
<ul>
  <li><code>InvalidArgumentError</code>: Is thrown if an argument supplied to a command does not match the expected type.</li>
</ul>


<h1>Lacunae in the Specification</h1>
<p>
  Several aspects of the AEWNN language remain yet to be defined in explicit terms, a fact which is owed at the time of this writing to its relative youth and may be mitigated by the throes of evolution. The most saillant questions will be addressed in the course of the following paragraphs.
</p>

<h2>Which Character and Output is Yielded by a Zero Value?</h2>
<p>
  The association of integer values to characters as a mapping of [1,52] to [A-Z,a-Z], as implied by the specification yet never expressed overtly, does not extend to the case of a zero value, which designates the initial value of the <i>VariableWithNoName</i>, as well as its default in the case of a reset. It is not defined whether an error shall be signaled — a causatum rather otherthwart to the language's abstinence from obtrusive larums —, a particular character, as the <i>null character</i>, issued, or no output be displayed. Regarding the improbability of a corrupted initial state, the a value of zero is defined to map to a <i>null</i> value, distinguished by a <i>null character</i> in that it does not print to the output conduit.
</p>

<h2>Which Default Value Do Letter Variables Assume?</h2>
<p>
  While the state of the <i>VariableWithNoName</i> at the beginning of a program is specified as zero (0), that of the letter variables is in dearth of definition. This is of particular significance in the face of the above mentioned missing nexus betwixt a zero value and a character. With respect to the solution established for the collateral predicament, the <i>null</i> value, a sentinel for non-existing character and distinguished from the ASCII <i>null character</i>, is selected as each letter variable's initial datum. Bearing this state, a letter variable commanded to output its content yet abstains from issuing a display.
</p>


<h1>References</h1>

<p>[esolang2021aewnn] Various, <i>AEWNN - Esolang</i>, <a href="https://esolangs.org/wiki/AEWNN" target="_blank">https://esolangs.org/wiki/AEWNN</a>, accessed 2021-11-07 — The original specification of AEWNN on Esolang.</p>
