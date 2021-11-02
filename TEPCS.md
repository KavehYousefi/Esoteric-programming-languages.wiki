<strong>TEPCS</strong> constitutes an esoteric programming language created by the Esolang user <a href="https://esolangs.org/wiki/User:Cortex">Cortex</a>, utilizing a very peculiar set of characters — those responsible for its moniker: tilde, exclamation point, caret, and semicolon — in order to specify commands.


<h1>Concept</h1>
<p>
  TEPCS, with the name being an acronym for its most significant characters, <strong>t</strong>ilde, <strong>e</strong>xclamation <strong>p</strong>oint, <strong>c</strong>aret, and <strong>s</strong>emicolon, belongs to the family of esoteric programming languages. Its original specification being marked as incomplete and in explicit terms abandoned by its creator, the Esolang user <i>Cortex</i>, the following limns a rendition with modest application of extrapolation.
</p>


<h1>Architecture</h1>
<p>
  The TEPCS programming language does not incorporate a concept for a particular data structure, as opposed to stack-based, tape-bound or other models established upon a particular storage foundation. Merely the stewardship of the variable maintenance reckons as an imposition, a scantiness that does not inflict an expensitve oncost, demanding a simple associative relationship betwixt name-value pairs.
</p>


<h1>Syntax</h1>
<p>
  The kenspeckle trait molded into TEPCS constitutes the reliance on four special symbols: tilde (<code>~</code>), exclamation mark (<code>!</code>), caret (<code>^</code>), and semicolon (<code>;</code>). These ordained as instruction constituents, all other characters may, of course, be incorporated into the arguments, or <i>inputs</i>, which include numbers, strings, and variable names, permissive also as comment text.
</p>

<h2>Instructions</h2>
<p>
  The tilde <code>~</code> introduces a command, with its presence acting in the agency of a designation, and the tally of consecutive occurrences denominating the actual type. Each command starts with one to five instances of this symbol in immediate adjacency, followed by zero or more arguments, and terminated by an ecphoneme (<code>!</code>). Factually, command names exist in the form of tilde sequences only, not descriptive names as in most other programming languages.
</p>
<p>
  Prior to a thorough disquisition, the following apercu shall project the roles of these four fundamental tokens:
</p>
<table>
  <thead>
    <tr>
      <th>Character</th>
      <th>Effect</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>~</code></td>
      <td>Introduces a command, with the tally of consecutive tildes tantamount to a command name.</td>
    </tr>
    <tr>
      <td><code>!</code></td>
      <td>Terminates a command.</td>
    </tr>
    <tr>
      <td><code>^</code></td>
      <td>Introduces and separates inputs.</td>
    </tr>
    <tr>
      <td><code>;</code></td>
      <td>Braces a variable name in order to distinguish it from a literal string in contexts permissive to both kinds of input.</td>
    </tr>
  </tbody>
</table>
<p>
  Instructions dependent upon arguments, called inputs in TEPCS, signal their expectency by preceding each such data item by a single caret (<code>^</code>). Such provisions may be realized as numeric objects, strings, or variables.
</p>
<p>
  Commands are eventually terminated by statement of a single ecphoneme (<code>!</code>). Note that, upon perusal of a piece of code, two or more such symbols may flock in succession, usually at the desinence of a print instruction, with the final instance being the actual terminal.
</p>

<h2>Numbers</h2>
<p>
  Literal numbers are distinguished from strings by their composition of digits only, permitting at most one fraction separator in the form of a dot (<code>.</code>), and optionally a prefix sign from plus (<code>+</code>) and minus (<code>-</code>). The presence of the separating dot indicates a numeric constant of the floating-point type, whereas its omission defaults to an integer.
</p>

<h2>Strings</h2>
<p>
  String literals are constructed from a sequence of one or more characters, the first of which must be a letter or an underscore. Thus introduced, the following characters are not inflicted with restrictions beside the eschwing of the command constituents <code>~</code>, <code>!</code>, and <code>^</code>. Strings are not demarcated especially, as is the case in most programming language involving quotation marks.
</p>

<h2>Variables</h2>
<p>
  Variables are stated in the program by mediation of their name, which conforms to the same rules as string literals, which see. This verisimilitude enforces some method of disambiguition where both types of values are tolerated: This is achieved by enclosing the variable name in one semicolon on each laterality, yielding: <code>;variableName;</code>
</p>
<p>
  The bipartite nature of TEPCS in construe of and distinguishment betwixt string literals and variable names homologates an equivalency in their content, that is, variables may be agnominated as liberally as strings, tolerating, among others, whitespaces and hyphens.
</p>
<p>
  In the general case a variable must be demarcated by semicolons if and only if the context admits string values, in which circumstances the discrimination between an identifier and a literal character sequence loses its power of disambiguation. Concretely, the following situations prescribe a special marking of variables:
</p>
<ul>
  <li>The variable arguments of the print command <code>~^</code>.</li>
  <li>The value (second argument) of a variable declaration <code>~~^</code>.</li>
  <li>The repetition count induced into the loop end command <code>~~~~~^e^...!</code> --- albeit its evaluation, destined to be discarded, does not bear any practical utility.</li>
</ul>
<p>
  This peculiarity in notation, as much as an encumbrance in regards to convolution --- and albeit not an explicit enunciation in the original specification ---, contributes to the language the ability to describe any argument (input) in terms of both a literal and a variable portion, a trait occupied and driven to perfection in the Tcl programming language. In TEPCS, even variable declarations and the choice between a loop start or end statement, being plain arguments, can avail placeholders.
</p>

<h2>EBNF</h2>
<p>
  The grammar of TEPCS can be expressed in the following Extended Backus-Naur Form (EBNF) diagram:
</p>
<pre>program             := programStartCommand , { command } ;
command             := printCommand
                    |  varDeclareCommand
                    |  programStartCommand
                    |  arithmeticCommand
                    |  loopCommand ;

printCommand        := "~^" , { expression } , "!" ;
varDeclareCommand   := "~~^" , stringExpression , "^" , expression , "!" ;
programStartCommand := "~~~!" ;
arithmeticCommand   := "~~~~^" , numericExpression , "^" , string , "^" , operator , "!" ;
loopCommand         := loopStartCommand , { command } , loopEndCommand ;
loopStartCommand    := "~~~~~^s^" , numericExpression , "!" ;
loopEndCommand      := "~~~~~^e^" , expression , "!" ;
comment             := ";^!" , { character } , "\n" ;

expression          := number  | string | identifiedVariable ;
stringExpression    := string  | identifier ;
numericExpression   := number  | identifier ;

operator            := "+" | "-" | "*" | "/" ;
identifiedVariable  := ";" , identifier , ";" ;
string              := character , { character } ;
number              := [ "+" | "-" ] , digit , { digit } 
                    |  [ "+" | "-" ] , digit , "." , { digit } ;
identifier          := character | character , { character } ;

character           := "A" | ... | "Z" | "a" | ... | "z" | "0" | ... | "9" | ... ;
digit               := "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;</pre>


<h1>Instructions</h1>
<p>
  TEPCS instructions are recognized by the presence of one or more tildes in immediate adjacency, the tally of which determines the command type, acting in the agency of its identifier or name. The language enumerates among the output-only species, that is, data may be printed but not induced into a program by mediation of the user. If relating of “inputs” please bear in mind that this terminology is an idiom of TEPCS's and a homonym of “argument” or “parameter” among typical languages in currency.
</p>

<h2>Overview</h2>
<p>
  Command names, as elucidated above, are described by a specific tally of tildes (<code>~</code>) in succession. The following table renders an aperçu of the relationships between this number and the commands:
</p>
<table>
  <thead>
    <tr>
      <th>Number of tildes</th>
      <th>Command name</th>
      <th>Short description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>~</code></td>
      <td>Print.</td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>~~</code></td>
      <td>Declare variable.</td>
    </tr>
    <tr>
      <td>3</td>
      <td><code>~~~</code></td>
      <td>Start program.</td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>~~~~</code></td>
      <td>Arithmetic operation.</td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>~~~~~</code></td>
      <td>Start/End loop.</td>
    </tr>
  </tbody>
<table>

<p>
  In the following tabular exposition descriptions are provided in order to limn the pith of TEPCS's instruction set, before turning our attention to their details:
</p>
<table>
  <thead>
    <tr>
      <th>Instruction</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>~^<code><i>arguments</i></code>!</code></td>
      <td>
        Prints the sequence of zero or more objects <code><i>arguments</i></code> to the standard output, with each item being a number, string, or a variable, the latter case of which requires a demarcation by semicolons in order to distinguish it from a string literal. A linebreak is always appended automatically.
      </td>
    </tr>
    <tr>
      <td><code>~~^<code><i>varName</i></code>^<code><i>varValue</i></code>!</code></td>
      <td>
        Declares or assigns the variable <code><i>varName</i></code> with the value <code><i>varValue</i></code>. <code><i>varName</i></code> must be a string literal or a variable, in that case marked by semicolons. <code><i>varValue</i></code> can be any value, including a variable name, again necessitating a demarcation. If <code><i>varName</i></code> describes an already extant variable, its value is overwritten.
      </td>
    </tr>
    <tr>
      <td><code>~~~!</code></td>
      <td>
        Starts the program. This instruction must precede any other command, permitted only a prolog of comments. No program may contain this instruction more than once.
      </td>
    </tr>
    <tr>
      <td><code>~~~~^<code><i>left</i></code>^<code><i>right</i></code>^<code><i>operator</i></code>!</code></td>
      <td>
        Performs an arithmetic binary operation supplying the left operand <code><i>left</i></code> and the right operand <code><i>right</i></code> to the operator <code><i>operator</i></code>. <code><i>left</i></code> and <code><i>right</i></code> might be a number literal or a variable, requiring no demarcation. <code><i>operand</i></code> must be a string literal or a demarcated variable; in any case only the following values may be stated or produced:
        <ul>
          <li><code>+</code>: addition</li>
          <li><code>-</code>: subtraction</li>
          <li><code>*</code>: multiplication</li>
          <li><code>/</code>: division.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><code>~~~~~^<code><i>control</i></code>^<code><i>repetitions</i></code>!</code></td>
      <td>
        Defines the start or end of a loop which shall be repeated <code><i>repetitions</i></code> times. <code><i>control</i></code> must be a string literal or a demarcated variable, resolving to either <code>s</code> or <code>e</code>, the former instantiates a loop start, the latter an end. <code><i>repetitions</i></code> must be a number literal or a non-demarcated variable, resolving to an integer value >= 0. All statements between a start-end pair define the loop body. For <code><i>control</i></code> equaling <code>e</code> the value of <code><i>repetitions</i></code> is ignored.
      </td>
    </tr>
  </tbody>
<table>

<h2>Output</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>~^<code><i>arguments</i></code>!</code></p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>output (arguments : any[0..*]) : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    The <code>~!</code> command accepts zero or more inputs and prints them to the standard output in the order of their encounter. Variables must be demarced using semicolons and are substituted by their value. A terminating linebreak is appended to the output, even if no arguments have been presented.
  </p>
</p>

<h2>Variable Declaration</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>~~^<code><i>varName</i></code>^<code><i>varValue</i></code>!</code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <table>
    <tbody>
      <tr>
        <td><code>varName</code></td>
        <td>The name of the variable to declare or assign. It must be a string or a demarcated variable resolving to a string. If already extant, the variable value will be overwritten, otherwise a new variable with the specified <code><i>varValue</i></code> will be created and initialized.</td>
      </tr>
      <tr>
        <td><code>varValue</code></td>
        <td>The value or new value to assign to the variable. It may be a string, a number, or a demarcated variable which resolves to either a string or a number. If the variable with the <code><i>varName</i></code> exists, its value will be overwritten. Discrepancies in the present and the intended type are neglected.</td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>declareVariable (varName : string, varValue : any) : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Variables are declared using <code>~~!</code>, associating with the chosen identifier, either a string or a demarcated variable whose value must be a valid identifier string itself, a scalar object of the numeric or string type. If a variable shall assume another variable's content, the data source must be enclosed in semicolons. Any variable must be declared before it can be queried or modified. Already extant variables may be overwritten by a declaration, discrepancies in the types are ignored.
  </p>
</p>

<h2>Start program</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>~~~!</code></p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>startProgram () : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    The <code>~~~!</code> instruction, a mandatory statement, instigates the commencement of a TEPCS program. This instruction must be present as the first in the source code, preceded only, if at all, by comments. Its duplicate occurrence is as little tolerated as its absence, with both violations causing a <code>DuplicateProgramStartError</code> error.
  </p>
</p>

<h2>Binary Operations</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>~~~~^<code><i>left</i></code>^<code><i>right</i></code>^<code><i>operator</i></code>!</code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <table>
    <tbody>
      <tr>
        <td><code>left</code></td>
        <td>The left operand of the binary operation. It must be a number or a variable resolving to a numeric value, in the latter case requiring no special marking of the identifier.</td>
      <tr>
      </tr>
        <td><code>right</code></td>
        <td>The right operand of the binary operation. It must be a number or a variable resolving to a numeric value, in the latter case requiring no special marking of the identifier.</td>
      </tr>
      <tr>
        <td><code>operator</code></td>
        <td>The binary operator. It must be a string or a variable resolving to a string, in the latter case requiring a special marking of the identifier. The string value must be any of these: <code>+</code>, <code>-</code>, <code>*</code>, or <code>/</code>; otherwise an <code>ArithmeticError</code> is signaled.</td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>binaryOperation (left : number, right : number, operator : string) : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    Number literals and variables are subjected to arithmetic operations using the <code>~~~~!</code> command. Being exclusively binary operations, both the left and right operand must resolve to a numeric object, requiring in the case of a variable on either side no special marking with semicolons. If the left operand constitutes a variable, its value is destructively modified, otherwise, at the current rendition of the language, no effect takes place, as literals possess the characteristic of constancy; future versions might, however, introduce true expressions which are amenable to returning a value.
  </p>
  <p>
    The operand must be provided in the form of a string or a variable, the ambiguity being an incentive to the marking of variables with semicolons. In any case, the operator obtained by this process must concur with one of the following four:
  </p>
</p>
<table>
  <thead>
    <tr>
      <th>Character</th>
      <th>Operator</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>+</code></td>
      <td>addition</td>
    </tr>
    <tr>
      <td><code>-</code></td>
      <td>subtraction</td>
    </tr>
    <tr>
      <td><code>*</code></td>
      <td>multiplication</td>
    </tr>
    <tr>
      <td><code>/</code></td>
      <td>division</td>
    </tr>
  </tbody>
</table>
<p>
  Note that a division by zero, partaking of the veridical nature of the mathematical definition, results in an error of the type <code>ArithmeticError</code>.
</p>

<h2>Iteration</h2>
<p>
  <p><strong>Signature:</strong></p>
  <p><code>~~~~~^<code><i>control</i></code>^<code><i>repetitions</i></code>!</code></p>
</p>
<p>
  <p><strong>Arguments:</strong></p>
  <table>
    <tbody>
      <tr>
        <td><code>control</code></td>
        <td>
          Determines whether this command signifies the start or end of a loop. It must be a string or a variable resolving to such, which must be demarcated. The produced string value must be either of:
          <ul>
            <li><code>s</code> — A loop commencement is stated.</li>
            <li><code>e</code> — A loop termination is stated.</li>
          </ul>
        </td>
      </tr>
      <tr>
        <td><code>repetitions</code></td>
        <td>The number of repetitions. It must be a non-negative integer number or a variable resolving to such, which does not need to be demarcated.</td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>loop (control : string, repetitions : unsigned integer, body : command[0..*]) : void</code></p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    An iteration construct is stated using the <code>~~~~~!</code> command, receiving from its two arguments intelligence about start or stop and number of repetitions. The first input, a string or a variable resolving to a string, and in the latter case mandatorily ensconced with semicolons, specifies whether a loop body shall commence or terminate. If producing the string <code>s</code> a loop head is assumed, if yielding <code>e</code> the current loop is marked as closed; any other value is proscribed and will cause an <code>InvalidInputError</code>.
  </p>
  <p>
    The number of iterations is conveyed as an integer literal or a variable responding with such. The tally must be a non-negative value greater than or equal to zero, the minimum inciting an omission of the loop body statements. Any non-conforming argument will inflict an <code>InvalidInputError</code>.
  </p>
  <p>
    Each loop start (<code>~~~~~^<strong>s</strong>^<i>...</i>!</code>) must be matched with a loop terminator (<code>~~~~~^<strong>e</strong>^<i>...</i>!</code>), between the jumelle a sequence of zero or more instructions and comments are permitted to reside, processed in the order of the encounter. Nested loops are supported.
  </p>
</p>


<h1>Comments</h1>
<p>
  The incorporation of comments in the source code is exercised by a preceding with the character sequence <code>;^!</code>. The original specification ascribes its effect to the supersession of an input; a literal adoption would, however, constrict the utility of remarks to infrequent applications. Therefore, comments conforming to this document are permitted a statement at any position in the program, extending to the end of the line.
</p>


<h1>Exceptions</h1>
<p>
  An extension of the TEPCS programming language, several exceptions have been introduced as warklooms for signaling invalid processes and states during the execution of a program. Additional errors may occur, but inhabit a region of sufficient generality as to avoid conflation with the nature of the TEPCS language. These types include especially lexing and parsing anomalies. The connate signals account for these:
</p>
<p>
  <code>ArithmeticError</code>: Is signaled if an arithmetic operation, usually in the course of the <code>~~~~!</code> instruction, cannot be completed because of a mathematical violation. The current TEPCS version bears the potential to react in such a way to any of these four cases:
  <ul>
    <li>One or both operators do not resolve to a numeric object.</li>
    <li>The operand cannot be verified as a recognized member.</li>
    <li>A division by a divisor of zero has been attempted.</li>
    <li>The operation result reaches beyond the limits of representable numbers. This situation belongs to the implementation-dependent reactions, as TEPCS does not impose any stipulations regarding the magnitude of such objects.
  </ul>
</p>
<p>
  <code>DuplicateProgramStartError</code>: Is thrown if a program start instruction (<code>~~~!</code>) has been encountered after the program has already been started, that is, such an instruction has been processed before.
</p>
<p>
  <code>InvalidInputError</code>: Signals than an input (argument) does not produce a value appropriate for the expected use. The violation might be founded upon an incompatible type, for instance a string as a binary operand, or an invalid value, as a loop control not equal to <code>s</code> or <code>e</code>.
</p>
<p>
  <code>MissingProgramStartError</code>: Is thrown if an instruction is encountered before the program start command (<code>~~~!</code>).
</p>
<p>
  <code>UndeclaredVariableError</code>: Signals that a variable name, not yet been declared, has been queried for reading or writing purposes.
</p>

<h1>Lacunae in the Specification</h1>
<p>
  Occupying a state of inchoation, the details of TEPCS's behavior are inflicted with several ambiguities and lacunae, the most conspicuous of which are enumerated in this location, conjoined with the currently assigned practices for their rectification.
</p>

<h2>Does Output Involve Implicit Linebreaks?</h2>
<p>
  It is not stated whether the printed content is preceded and/or succeeded by one or more linebreaks. The examples, in particular the "99 bottles of beer" program, strongly suggest the case for a single newline as a suffix to each output operation. This stance is implemented in the interpreter.
</p>

<h2>Is Variable Declaration a Prerequisite to Variable Use?</h2>
<p>
  TEPCS incorporates an instruction for the declaration of variables. Being not as evolved as a statically typed language, TEPCS might or might not follow the philosophy of permitting access to undeclared variables for reading and writing, assuming some default value --- a caract not alien to dynamically typed and scripting languages. In the face of the examples using declarations for variables prior to their usage, the implementation assumes this step an obligation.
</p>

<h2>May Variables be Declared Multiple Times?</h2>
<p>
  The exercise of a variable declaration instantiates the only moment permissive for the value, be it a string, number, or another variable, to be freely chosen, as the sole alternative means, the arithmetic operations, extend a very restricted set, targeting exclusively numeric objects. If the declaration would be valid for the same variable multiple times, its assessment for reuse were to be valorized strongly. On the other hand, the boundaries betwixt declaration and assignment, on one side, and strongly typed variables on the other will be blurred. The personal choice has been to not constrict declarations in any kind.
</p>

<h2>Are Variables Scoped?</h2>
<p>
  The modestly elaborated TEPCS ecosystem does not intrude into many territories relevant to the inquest about scopes; the sole exception resides in the iteration construct. The overall simplicity observed in the language does not warrant an otherwise imputation than a global scope. This postulation has been realized in the implementation.
</p>

<h2>May Comments Appear Anywhere?</h2>
<p>
  Comments, in stringent adherence to the original specification, may occur exclusively in lieu of inputs (arguments), restricting their utility, while definitely describing a terminating position. The benefits of a universal construe prevail in usefulness as well as acquaintance, thus the implementation allows a comment to be introduced at any location in the source, but extending to the end of the line, thus either occupying a horizontal expansion of its own or succeeding a completed instruction.
</p>


<h1>References</h1>

<p>[esolang2021tepcs] Various, <i>TEPCS - Esolang</i>, <a href="https://esolangs.org/wiki/TEPCS" target="_blank">TEPCS - Esolang</a>, accessed 2021-11-02 — The original specification of TEPCS on Esolang.</p>

<p>[esolang2021userCortex] Cortex, <i>User:Cortex - Esolang</i>, <a href="https://esolangs.org/wiki/User:Cortex" target="_blank">User:Cortex - Esolang</a>, accessed 2021-11-02 — The user page of Cortex on Esolang, containing, among others, his proclaimed abandonment of TEPCS.</p>

<p>[php2021manualvarvar] The PHP Group, <i>PHP: Variable variables - Manual</i>, <a href="https://www.php.net/manual/en/language.variables.variable.php" target="_blank">PHP: Variable Variables - Manual</a>, accessed 2021-11-02 — Describes variable variables, that is, the possibility in PHP to access a variable by a name provided by another variable, similar to that of TEPCS's declarations.</p>
