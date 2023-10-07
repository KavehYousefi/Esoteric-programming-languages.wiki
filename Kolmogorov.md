<strong>Kolmogorov</strong> is a graph-based esoteric programming language developed by Johnny Thorbjorn Morrice and inspired by the Kolmogorov-Uspensky machine.


<h1>Concept</h1>
<p>
  The Kolmogorov programming language is based upon the Kolmogorov-Uspensky machine, also referred to in a simpler form as Kolmogorov machine and abbreviated to KUM. The Kolmogorov-Uspensky machine adheres to the group of abstract machines, of which the Turing machine constitutes the most prominent specimen.
</p>

<h2>Kolmogorov-Uspensky as an Abstract Machine</h2>
<p>
  A Turing machine operates on a tape compact of linearly arranged cells and traversed by a cursor known as the <i>head</i>, which may move at each step either to the left, to right, or not at all. Preceding the motion, a state machine operating on the tape reads from a cell and writes to it.
</p>
<p>
  The Kolmogorov-Uspensky machine, on the other hand, barters the rather plain tape for a graph in conjunction with a cursor known as the <i>active node</i>, the currently selected vertex in respect to the same all available actions are defined. Instead of reading and writing on a cell the nodes and edges in the vicinage of this active node can be perused and modified.
</p>

<h2>Kolmogorov Graph Structure</h2>
<p>
  Several variations of the same idea exist to concretize the characteristics of this graph; for the sake of simplicity, we resort to the most simple alternative, one chosen to be in close concord with the traits of the Kolmogorov programming language. A universal among the various designs, a Kolmogorov graph consists of one or more vertices and zero or more edges, the mandatory minimum vertex tally accounting for the active node, that is, the vertex currently in the focus. As with any graph, a vertex can be connected to zero or more other nodes by edges, and both classes of entities may store a value; particular to Kolmogorov's type, these vertices indeed store the program's data, while the edges act as addresses, similar to indices from one endpoint to another.
</p>

<h2>Edges are Indices to Neighbor Nodes</h2>
<p>
  The Kolmogorov graph is a directed graph; each node thus discriminates betwixt incoming and outgoing edges, the former being those edges from other nodes into that node, the latter comprising edges leaving from the node towards a neighbor. Analogously, an edge distinguishes its two endpoints into the origin, whence it leaves, and the destination, into which it enters.
</p>
<p>
  As a vertex distinguishes incoming and outgoing edges, and navigation in a Kolmogorov graph always proceeds from an origin to a destination node, never otherthwart, the same edge value may be used by more than one edge and even at the same time for an edge's incoming and outgoing connection without ambiguity. An incoming edge value, if stored in the vertex at all, which is actually not required, is never queried; only outgoing edges are of significance.
</p>
<p>
  Given a node and an edge value, the opposite point along the edge can be located unambiguously, if an edge with the respective element is present. In corollary, a mapping exists associating each compound of a vertex and an edge to zero or one vertex. Note that edge values are unique per vertex but not across the whole graph. The reason for this resides in the fact that every operation is considered in the context of the active node. A tape in the Turing machine might be imagined as a vector, the integer subscripts of which, from zero to infinity, uniquely locate a certain cell. The KUM exclusively sees the active node, regarding it, in some way, as the current tape, the edge values being the integer subscripts. As every other node is simply not addressable, an index (or edge value) can only be interpreted as being an edge leaving from the active node.
</p>

<h2>Actions are Interpreted in Relation to the Active Node</h2>
<p>
  Any action applicable to the KUM is defined in terms of the active node and its vicinage. The quintuple of choices for proceeding accounts for the following:
</p>
<ol>
  <li>Insertion of a new node.</li>
  <li>Insertion of a new edge from the active node to an extant one.</li>
  <li>Removal of a node adjacent to the active node.</li>
  <li>Removal of an edge incident to the active node.</li>
  <li>Halting of the Kolmogorov-Upsensky machine.</li>
</ol>
<p>
  If we command, for instance: “Delete the node at the edge storing the number 15”, we automatically wist that:
</p>
<ol type="a">
  <li>The specified edge must be connected to the active node.</li>
  <li>The specified edge must be an outgoing edge of the active node.</li>
  <li>There exists at most one outgoing edge from the active node maintaining the number 15.</li>
</ol>
<p>
  We would, hence, never assume that the edge could be specified for a node other than the currently active one; likewise we would never be confounded whether an outgoing or incoming edge, if coincidentally sharing the value 15, would be targeted.
</p>


<h1>Architecture</h1>
<p>
  The Kolmogorov programming language attends to a simulation of Kolmogorov-Uspensky machines by operating on a modifiable graph.
</p>
<p>
  The graph is directed and asymmetric, thus composed of directed edges only, with no imposition of any relations between the edges of a node. A node may contain zero to 255 incoming edges and zero to 255 outgoing edges, each edge storing a value from the range [0,255], with the edge values being unique inside of each such set, but not necessitated to be distinct across both.
</p>
<p>
  At any instant at least one node is guaranteed to be present, this minimum entity defined as the active node, in the context of which all operations are comprehended.
</p>

<h2>Bytes</h2>
<p>
  Two types of data are distinguished: byte values and addresses. All data applied to the purpose of computations is stored in the nodes in the form of unsigned bytes in the range [0,255], interpreted, depending upon the particulars of a command, either in its numeric form or as an ASCII character code.
</p>
<p>
  While byte literals are perforce restricted to the aforementioned range, certain operations bear the potential to modify the value of a node or edge beyond these bounds. The provenances for such an etyology may be:
  <ul>
    <li>The <i>add</i> statement <code>+</code>.</li>
    <li>The <i>minus</i> statement <code>-</code>.</li>
  </ul>
</p>
<p>
  In these cases, the offending value will be clamped immediately into [0,255], adhering to the following process, where <i>value</i> designates the potentially offending datum:
  <ul>
    <li>If the <i>value</i> is less than zero (0), it is set to zero.</li>
    <li>If the <i>value</i> is greater than 255, it is set to 255.</li>
    <li>Otherwise the <i>value</i> is retained verbatim.</li>
  </ul>
</p>
<p>
  <div>Expressed as a formula, we obtain, again with <i>value</i> as contingent offender:</div>
  <div><i>actualValue = max (0, min (value, 255))</i></div>
</p>

<h2>Addresses</h2>
<p>
  Addresses, on the other hand, actually establish an extension of the byte values, conforming to its characteristics, however including the asterisk symbol <code>*</code> as a special member. An address always determines the value of an outgoing edge from a specific node, being unique among the thus departing connections. The additional symbol <code>*</code> represents an implicit, omnipresent and inalienable connection of a node to itself, that is, a loop or self-loop. The rectification of numeric addresses in cases of values offending the range [0,255] is paregal to that described for byte values.
</p>


<h1>Syntax</h1>
<p>
  Instructions in the Kolmogorov programming language consist of a single character, either a letter or a symbol, followed by zero or more arguments. Iteration constructs, embracing node loops and edge loops, are simply demarcated by two complementing characters, the former of which designates a pair of opening and closing brackets, <code>[</code> and <code>]</code>, while the second type employs a jumelle of braces: <code>{</code> and <code>}</code>.
</p>
<p>
  The grammar is case-sensitive.
</p>

<h2>Whitespaces</h2>
<p>
  The inclusion of whitespaces is homologated liberally around tokens, but not tolerated as interstitials. Tallied as members of this repertoire are the following characters:
</p>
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

<h2>Comments</h2>
<p>
  In the exact same fashion as whitespaces, comments may be inserted into the source code. A comment is introduced by a double quote character <code>"</code> and terminated by the occurrence of a second one. Zero or more ASCII characters may be embraced by these demarcations, and any such, even a double quote, can be contained by escaping, doing so in prepending a backslash to the character.
</p>

<h2>Grammar</h2>
<p>
  The following description of the grammar in the Extended Backus-Naur Form (EBNF) limns the Kolmogorov language:
  <pre>
&nbsp;program              := { comment | statement | expression | whitespaces } ;
&nbsp;
&nbsp;statement            := addStatement
&nbsp;                      | assignStatement
&nbsp;                      | joinStatement
&nbsp;                      | minusStatement
&nbsp;                      | outputStatement
&nbsp;                      | removeEdgeStatement
&nbsp;                      | removeNodeStatement
&nbsp;                      | seekStatement ;
&nbsp;addStatement         := "+" , addressExpression , byteExpression ;
&nbsp;minusStatement       := "-" , addressExpression , byteExpression ;
&nbsp;assignStatement      := "a" , byteExpression , byteExpression ;
&nbsp;joinStatement        := "j" , addressExpression , addressExpression, byteExpression ;
&nbsp;outputStatement      := "o" , addressExpression ;
&nbsp;removeEdgeStatement  := "r" , byteExpression ;
&nbsp;removeNodeStatement  := "R" , byteExpression ;
&nbsp;seekStatement        := "s" , addressExpression ;
&nbsp;
&nbsp;expression           := address
&nbsp;                      | byteValue
&nbsp;                      | inputExpression
&nbsp;                      | peekExpression ;
&nbsp;addressExpression    := address
&nbsp;                      | byteValue
&nbsp;                      | inputExpression
&nbsp;                      | peekExpression ;
&nbsp;byteExpression       := byteValue
&nbsp;                      | inputExpression
&nbsp;                      | peekExpression ;
&nbsp;peekExpression       := "p" , expression ;
&nbsp;inputExpression      := "i" ;
&nbsp;
&nbsp;address              := "*" | byteValue ;
&nbsp;byteValue            := "\" , digit , [ digit , [ digit ] ] ;
&nbsp;digit                := "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
&nbsp;
&nbsp;comment              := '"' , { commentCharacter } , '"' ;
&nbsp;commentCharacter     := nonQuoteCharacter | quotedCharacter ;
&nbsp;quotedCharacter      := "\" , asciiCharacter ;
&nbsp;nonQuoteCharacter    := asciiCharacter - '"' ;
&nbsp;whitespaces          := { whitespace } ;
&nbsp;whitespace           := "\lf" | "\n" | "\r" | "\t" ;
  </pre>
</p>


<h1>Instructions</h1>
<p>
  The Kolmogorov language is divided into three coarse types of instructions, the detailed elucidations will be the subjects of the coming sections:
  <ul>
    <li>Expressions, which return a value.</li>
    <li>Statements, which operate without a returned datum.</li>
    <li>Iterations, which repeatedly execute further instructions.</li>
  </ul>
</p>
<p>
  In a logical categorization, four species of instructions can be discerned: topological, navigational, indagative, and modifying instructions.
</p>
<p>
  <i>Topological instructions</i> modify the graph — more exactly, they influence the vicinage of the active node. Intrusions of this category reflect four of the five basic operations permissive in one step on a KUM:
  <ul>
    <li>Insertion of a node (<i>assign</i> command <code>a</code>, which includes simultaneously the insertion of an edge).</li>
    <li>Insertion of an edge (<i>join</i> command <code>j</code>).</li>
    <li>Removal of a node (<i>removeNode</i> command <code>R</code>).</li>
    <li>Removal of an edge (<i>removeEdge</i> command <code>r</code>).</li>
  </ul>
</p>
<p>
  Note that, concomitant to explicit requests of the aforementioned ilk, the deletion of an edge is tacitly involved in the following case: A node shall be connected to another node, contingently itself, while the implicated edge value is already extant as an outgoing connection from the former. In this situation, the present edge must be removed from both origin and destination.
</p>
<p>
  <i>Navigational instructions</i> exert influence upon the location of the pointer in the graph, meaning that they change the active node, by this relocating the selected vertex. In the current iteration of the Kolmogorov programming language, only the <i>seek</i> command (<code>s</code>) is a holder of such potential.
</p>
<p>
  <i>Indagative instructions</i> inspect the state of the graph without provoking a modification thereof. However, while the central data structure remains untouched, other constituents of the system may be subject to additional effects. The following public operations are subsumed into this category:
  <ul>
    <li>The <i>peek</i> command (<code>p</code>): Does not bear any side effects, except for the temporary storage of a variable containing the queried node value.</li>
    <li>The <i>output</i> command (<code>o</code>): Prints to the output channel, which usually resolves to the standard output, frequently the console.</li>
    <li>The <i>node loop</i> command (<code>[</code>) Does not bear any side effects.</li>
    <li>The <i>edge loop</i> command (<code>{</code>) Does not bear any side effects.</li>
  </ul>
</p>
<p>
  <i>Modifying instructions</i> affect the graph without incurrence upon its topology. The most recent edition of the Kolmogorov language does exploit this behavior only in regard to nodes, enumerating the following:
  <ul>
    <li>The <i>add</i> command (<code>+</code>).</li>
    <li>The <i>minus</i> command (<code>-</code>).</li>
  </ul>
</p>

<h2>Expressions</h2>
<p>
  Instructions capable of returning values are defined in the terms of <i>expressions</i>. Their respondency with a result value when confronted with a query permits arbitrary chaining, as opposed to <i>statements</i>, a distinguished ilk of instructions enumerated alow. Expressions are basically side-effect free, albeit the underlying infrastructure, in the form of the supporting system, in a few cases incurs adscititious results.
</p>

<h3>ActiveNode</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>*</code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Returns the active node as an address.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>ACTIVE_NODE : address</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>None.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>None.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Return the active node as an address.</td>
        <td><code>*</code></td>
        <td><code>ACTIVE_NODE</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>Byte</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>\ <code><i>value</i></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Returns the byte with the <code><i>value</i></code>, which must be a non-negative integer number in the range [0,255].</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code><i>value</i></code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidByteValue</code> occurs if the <code>value</code> is not an integer number in the range [0,255].</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>None.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Declare a byte with the value 0.</td>
        <td><code>\0</code></td>
        <td><code>0</code></td>
      </tr>
      <tr>
        <td>Declare a byte with the value 16.</td>
        <td><code>\16</code></td>
        <td><code>16</code></td>
      </tr>
      <tr>
        <td>Declare a byte with the value 255.</td>
        <td><code>\255</code></td>
        <td><code>255</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>Input</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>i</code></p>
</p>
<p>
  <p><strong>Summary</strong>:</p>
  <p>Queries the user for an ASCII character, translates it into its numeric character code, and returns the resulting byte value.</p>
  
  <div>
    <p><u>Input handling:</u></p>
    <p>
      With respect to the high likelihood of liability to erroneous inputs, this expression is specified not to fail upon any number of invalid attempts, and rather infinitely to request for an appropriate response.
    </p>
    <p>
      The byte value range being coincidental to the ASCII code range of [0,255], the reception of an outlying quantity, especially a Unicode character or a sequence thereof, might be handled in either of two ways:
      <ol>
        <li>The input character's code is clamped into the byte value range [0,255].</li>
        <li>The input character's code is rejected on the ground of its transgression, and the user is prompted for another input.</li>
      </ol>
    </p>
    <p>
      The former, more lenient policy, despite its tendency to not interrupt the client, acquisces in unexpected behavior from his point of view; thus the more stringent second approach is generally recommended.
    </p>
    <p>
      Failure on the side of the inquired agent to provide an input at all is always to be regarded as an invalid action, and thus must be acknowledge by way of reiteration.
    </p>
    <p>
      If, on the other hand, more than one ASCII character has been provided, or any sequence of characters, the first being part of the ASCII repertoire, has been supplied, it is counseled, though not mandated, to tacitly extract and process the first, valid item and discard the rest.
    </p>
    <p>
      Recapitulating the statements issued before, the following three cases can discriminated:
      <table>
        <thead>
          <tr>
            <th>Situation</th>
            <th>System reaction</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>The user inputs a valid ASCII character.</td>
            <td>The input character's ASCII code is returned as a byte value in the range [0,255].</td>
          </tr>
          <tr>
            <td>The user inputs more than one ASCII character.</td>
            <td>The first input character's ASCII code is returned as a byte value in the range [0,255]. The rest is silently discarded.</td>
          </tr>
          <tr>
            <td>The user inputs a non-ASCII character, for instance, a Unicode entity.</td>
            <td>Either the input is tacitly constrained into the byte value range, or the user is asked for a second input.</td>
          </tr>
          <tr>
            <td>The user does not input any character.</td>
            <td>The user is asked for a second input.</td>
          </tr>
        </tbody>
      </table>
    </p>
  </div>
  <div>
    <p><u>Communication:</u></p>
    <p>
      Reception of the character data proceeds by consuming from the standard input, which commonly, but not mandatorily, is tantamount to the console. Albeit the Kolmogorov language lacks facilities for utilizing files as I/O conduits, from a standpoint of conformity a substitution of any divergent data source, for instance, a simple text file, for interactive induction constitutes no breech in the language standard. The following contemplations will yet disregard the variety emanant in resorting to alternative channels — last but not least as the possibilities germinate drastically. Programmers are implored to derive their own conclusions.
    </p>
    <p>
      The nature of the prompt is not subject to further regulations. Natheless, it is reded to present the respondent with a text in a manner guaranteed to apprehend his attention. It is further reasonable a choice to attend to rejected input by provision of information about the quality responsible for its denial. When settling for the modes of textual conversation, please bear in mind the three cases of correspondence as defined above — namely, valid ASCII data, non-ASCII data, and no data at all.
    </p>
    <p>
      The following, non-obliging, template may be utilized in lieu of, or as inspiration for, custom solutions:
    </p>
    <ul>
      <li>
        <p>Querying a user for an input for the first time:</p>
        <p><code>Please enter an ASCII character:␣</code></p>
      </li>
      <li>
        <p>Querying a user for an input after receiving a non-ASCII character:</p>
        <p><code>Your input is not valid. Please enter an ASCII character:␣</code></p>
      </li>
      <li>
        <p>Querying a user for an input after receiving no characters at all:</p>
        <p><code>No input has been committed. Please enter an ASCII character:␣</code></p>
      </li>
    </ul>
    <p>
      The program should abstain from confirming successful data receipt with a message, as in doing so the system merely threatens to distract the client and pollute his output channel.
    </p>
  </div>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InputError</code> occurs if the input channel employed for the obtention of an ASCII character exhibits any kind of abnormality which prevents its respondency to the request.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The input channel will be consumed.</li>
    <li>Optionally, if a prompt message is involved, the output channel will be written to.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Return the user input.</td>
        <td><code>i</code></td>
        <td><code>getInput()</code></td>
      </tr>
      <tr>
        <td>Return the value of the node whose address equals the user input.</td>
        <td><code>pi</code></td>
        <td><code>graph.getNodeAt(getInput())</code></td>
      </tr>
      <tr>
        <td>Move to the node whose address equals the user input.</td>
        <td><code>si</code></td>
        <td><code>graph.seek(getInput())</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>Peek</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>p <code><i>nodeAddress</i></code></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Returns the value of the node accessible by the <code><i>nodeAddress</i></code>.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>peek (nodeAddress : address) : byte</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>None.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Return the value stored in the active node.</td>
        <td><code>p*</code></td>
        <td><code>graph.peek(ACTIVE_NODE)</code></td>
      </tr>
      <tr>
        <td>Return the value stored in the node reached by following the outgoing edge with the address 24 connected to the active node.</td>
        <td><code>p\24</code></td>
        <td><code>graph.peek(24)</code></td>
      </tr>
      <tr>
        <td>Return the value stored in the node whose address equals the value of the node at the address 24.</td>
        <td><code>pp\24</code></td>
        <td><code>graph.peek(graph.getNodeAt(24).getValue())</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Statements</h2>
<p>
  A subset of instructions discriminated by their abstinence from returning a result — a trait that, in some programming languages, is tantamout to a <code>void</code> response —, <i>statements</i> cannot be linked as members of a composite process, except as the premier constituent.
</p>

<h3>Assign</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <code>a <code><i>nodeValue</i></code> <code><i>edgeValue</i></code></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Creates a new node storing the <code>nodeValue</code> and creates a new edge with the <code>edgeValue</code> from the active node to the new node.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>assign (nodeValue : byte, edgeValue : byte)</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidByteValueError</code> may occur if the <code>edgeValue</code> violates the valid range [0,255] for byte values.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>A new node storing the <code>nodeValue</code> and a new edge storing the <code>edgeValue</code> are stored in the graph.</li>
    <li>Ensuing from this addition, the connected nodes are modified to reflect their relations, potentially necessitating the removal of an already extant edge bearing the <code>edgeValue</code> from the active node and its previous neighbor along the deprecated edge.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Create a new node storing the value 65, reached from the active node by a new edge with the value 2.</td>
        <td><code>a*\65\2</code></td>
        <td><code>graph.assign(ACTIVE_NODE, 65, 2)</code></td>
      </tr>
      <tr>
        <td>Create a new node storing the value 65, reached from the node at the address 100 by a new edge with the value 2.</td>
        <td><code>a\100\65\2</code></td>
        <td><code>graph.assign(100, 65, 2)</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>Join</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>j <code><i>fromNodeAddress</i></code> <code><i>toNodeAddress</i></code> <code><i>edgeValue</i></code></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Connects two already extant nodes, the origin being specified by the <code>fromNodeAddress</code> and the destination specified by the <code>toNodeAddress</code>, by a directed edge with the <code>edgeValue</code>.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>join (fromNodeAddress : address, toNodeAddress : address, edgeValue : byte)</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>fromNodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>toNodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
    <li>An error of the type <code>InvalidByteValueError</code> may occur if the <code>edgeValue</code> violates the valid range [0,255] for byte values.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>A new edge storing the <code>edgeValue</code> is stored in the graph.</li>
    <li>Ensuing from this addition, the newly connected nodes are modified to reflect their relations, potentially necessitating the removal of an edge from one or two of these endpoints.</li>
  </ul>
</p>

<h3>Output</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>o <code><i>nodeAddress</i></code></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>The output statement <code>o</code> expects the address of a node, interprets the node value as an ASCII character code, and prints to the console the ASCII character corresponding to this code.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>output (nodeAddress : address) : void</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
    <li>An error of the type <code>OutputError</code> occurs if the output channel responsible for displaying the ASCII character data fails to respond to the request.</li>
    <li>The behavior is undefined if the node reached from the active node following the <code>nodeAddress</code> contains a value outside of the valid byte range [0,255]. It is the task of precedent operations to obviate the presence of such a corrupted node.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>A character will be printed to the output channel.</li>
  </ul>
<p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Print the value stored in the active node as an ASCII characer.</td>
        <td><code>o*</code></td>
        <td><code>graph.output(ACTIVE_NODE)</code></td>
      </tr>
      <tr>
        <td>Print the value stored in the node at the address 100 as an ASCII character.</td>
        <td><code>o\100</code></td>
        <td><code>graph.output(100)</code></td>
      </tr>
      <tr>
        <td>Use the value of the active node as a node address, find the edge with this address, obtain its destination node, and print the value of this destination node.</td>
        <td><code>op*</code></td>
        <td><code>graph.output(graph.getNodeAt(ACTIVE_NODE).getValue())</code></td>
      </tr>
      <tr>
        <td>Use the value of the node at the address 100 as a node address, find the edge with this address, obtain its destination node, and print the value of this destination node.</td>
        <td><code>op\100</code></td>
        <td><code>graph.output(graph.getNodeAt(100).getValue())</code></td>
      </tr>
    </tbody>
  </table>
</p>
<p>
  <p><strong>Notes:</strong></p>
  <ul>
    <li>Please do not forget that the output command interprets its argument as the address of a node, not as a literal ASCII character code. For example, the instruction <code>o\65</code> will print the value of the node at the address 65; it will not print the character with the ASCII code 65.</li>
  </ul>
</p>

<h3>Seek</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>s <code><i>nodeAddress</i></code></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p?Changes the active node to the vertex accessible by the <code>nodeAddress</code>.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>seek (destination : address)</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The graph's active node will be changed to the node addressable by the <code>nodeAddress</code>, given that this address does not resolve to the active node itself, indicated by <code>*</code>.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Stay in the active node by moving to its own address.</td>
        <td><code>s*</code></td>
        <td><code>graph.seek(ACTIVE_NODE)</code></td>
      </tr>
      <tr>
        <td>Move to the node at the address 65.</td>
        <td><code>s\65</code></td>
        <td><code>graph.seek(65)</code></td>
      </tr>
      <tr>
        <td>Move to the node specified by the value stored in the node at address 65.</td>
        <td><code>sp\65</code></td>
        <td><code>graph.seek(graph.getNodeAt(65).getValue())</code></td>
      </tr>
      <tr>
        <td>Move to the node specified by the user input.</td>
        <td><code>si</code></td>
        <td><code>graph.seek(getInput())</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>Add</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>+ <code><i>augendAddress</i></code> <code><i>addendValue</i></code></code>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Increases the value of the node accessible by the <code>augendAddress</code> by the <code>addendValue</code>. The new node value will be clamped into the valid range [0,255] if it violates these boundaries.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>add (augend : address, addend : byte)</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
    <li>An error of the type <code>InvalidByteValueError</code> may occur if the <code>edgeValue</code> violates the valid range [0,255] for byte values.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The value of the node addressable by the <code>augendAddress</code> will be modified.</li>
  </ul>
</p>
<p>
  <p><strong>Notes:</strong></p>
  <ul>
    <li>The <i>add</i> command, otherthwart from most programming language standards, is defined as a statement, not as an expression; a consectary thereof its application as a parameter to other instructions is invalidated. A ramification of this, composite instructions relying upon <i>add</i> returning a value have to be distributed across multiple statements instead of the linkage into a single chain. Let us entertain the following example, assayed merely by its demonstrative as opposed to its practical virtues: We possess a node amenable to the address <code>5</code> and storing the value 65, which maps to the ASCII character <i>A</i>. If we desiderate its modification to the letter <i>B</i>, associated with a character code of 66, we <strong>cannot</strong> state <code>o+\5\1</code>. While the node value will be increased to 66, the <i>add</i> command does not return a value — especially not the result of the addition <i>65 + 1 = 66</i>, as other programming languages would grant. In order to fulfil our intention, we ought to exercise two separate actions: <code>+\5\1 o\5</code>.
    </li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Increase the value of the active node by the quantity 5.</td>
        <td><code>+*\5</code></td>
        <td><code>graph.add(ACTIVE_NODE, 5)</code></td>
      </tr>
      <tr>
        <td>Increase the value of the node at the address 100 by the quantity 5.</td>
        <td><code>+\100\5</code></td>
        <td><code>graph.add(100, 5)</code></td>
      </tr>
      <tr>
        <td>Increase the value of the node at the address 100 by the value of the node at the address 4.</td>
        <td><code>+\100p\4</code></td>
        <td><code>graph.add(100, graph.getNodeAt(4).getValue())</code></td>
      </tr>
      <tr>
        <td>Increase the value of the node at the address 100 by the user input.</td>
        <td><code>+\100i</code></td>
        <td><code>graph.add(100, getInput())</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>Minus</h3>

<p>
  <p><strong>Syntax:</strong></p>
  <p><code>- <code><i>minuendAddress</i></code> <code><i>subtrahendValue</i></code></code></p>
</p>

<p>
  <p><strong>Summary:</strong></p>
  <p>Decreases the value of the node accessible by the <code>minuendAddress</code> by the <code>subtrahendValue</code>. The new node value will be clamped into the valid range [0,255] if it violates these boundaries.</p>
</p>

<p>
  <p><strong>Interface:</strong></p>
  <p><code>minus (minuend : address, subtrahend : byte)</code></p>
</p>

<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
    <li>An error of the type <code>InvalidByteValueError</code> may occur if the <code>edgeValue</code> violates the valid range [0,255] for byte values.</li>
  </ul>
</p>

<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The value of the node addressable by the <code>minuendAddress</code> will be modified.</li>
  </ul>
</p>

<p>
  <p><strong>Notes:</strong></p>
  <ul>
    <li>The <i>minus</i> command, otherthwart from most programming language standards, is defined as a statement, not as an expression; a consectary thereof conditions that its application as a parameter to other instructions is invalidated.</li>
  </ul>
</p>

<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Decrease the value of the active node by the quantity 5.</td>
        <td><code>-*\5</code></td>
        <td><code>graph.minus(ACTIVE_NODE, 5)</code></td>
      </tr>
      <tr>
        <td>Decrease the value of the node at the address 100 by the quantity 5.</td>
        <td><code>-\100\5</code></td>
        <td><code>graph.minus(100, 5)</code></td>
      </tr>
      <tr>
        <td>Decrease the value of the node at the address 100 by the value of the node at the address 4.</td>
        <td><code>-\100p\4</code></td>
        <td><code>graph.minus(100, graph.getNodeAt(4).getValue())</code></td>
      </tr>
      <tr>
        <td>Decrease the value of the node at the address 100 by the user input.</td>
        <td><code>-\100i</code></td>
        <td><code>graph.minus(100, getInput())</code></td>
      </tr>
      <tr>
        <td>Decrease the value of the node at the address 100 by its own value, thus setting it to zero (0).</td>
        <td><code>-\100p\100</code></td>
        <td><code>graph.minus(100, graph.getNodeAt(100).getValue())</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>RemoveNode</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>R <code><i>nodeAddress</i></code></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Removes the node accessible by the <code>nodeAddress</code>. The address may not resolve to the active node itself, that is, to <code>*</code>.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>removeNode (nodeAddress : address) : void</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> does not match the value stored in any of the outgoing edges of the active node.</li>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> resolves to the active node.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The node addressable by the <code>nodeAddress</code> will be removed from the graph.</li>
    <li>Ensuing from this action, all incoming and outgoing edges will be deleted from the removed node. Likewise, all nodes opposite to the removed node will disassociate the deleted edges.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Remove the node at the address 100.</td>
        <td><code>R\100</code></td>
        <td><code>graph.removeNodeAt(100)</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h3>RemoveEdge</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>r <code><i>edgeValue</i></code></code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Removes the edge outgoing from the active node and containing <code>edgeValue</code>.</p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>removeEdge (edgeValue : byte) : void</code></p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>MissingEdgeError</code> occurs if the <code>edgeValue</code> does not match the value stored in any of the outgoing edges of the active node.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>The outgoing edge of the active node edge storing he <code>edgeValue</code> will be removed from the graph.</li>
    <li>Ensuing from this action, the two endpoints of the removed edge will disassociate from it.</li>
  </ul>
</p>
<p>
  <p><strong>Examples:</strong></p>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Remove the edge containing the value 100.</td>
        <td><code>r\100</code></td>
        <td><code>graph.removeEdgeWith(100)</code></td>
      </tr>
    </tbody>
  </table>
</p>

<h2>Iterations</h2>
<p>
  In addition to expressions and statements the Kolmogorov language offers two iteration constructs specialized by their termination conditions: a <i>NodeLoop</i> which tests the value of a node specified by its address, and an <i>EdgeLoop</i> probing the existence of an edge designated by its value.
</p>

<h3>Node Loop</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>[<code><i>nodeAddress</i></code> <code><i>statement...</i></code>]</code></p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>graph.nodeLoop (testNodeAddress : address, body : (function () : void))</code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Executes the series of zero or more <code>statements</code> as long as the node specified by the <code>nodeAddress</code> bears a value greater than zero (0). The first occasion on which this condition fails its satisfaction results in the continuation of the program with the source portion immediately following the node loop section.</p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    The <i>NodeLoop</i> provides a facility for repeated execution of a body of statements, the continuation of which depends upon a specific node's value.
  </p>
  <p>
    A <code>nodeAddress</code> must be provided, designating the edge value which, following from the active node, determines the test node for the current iteration. The edge amenable to this address is queried, at the node opposite to the active one along this edge observed. If the value stored in this test node is greater than zero (0), the statements in the loop body will be executed in the order of their occurrence; otherwise, the <i>NodeLoop</i> is immediately aborted, continuing with the next commands, if any. Note that upon each iteration, as the incipient action, the node address will be employed to find the test node. This means that the actual node under scrutinity might alter if the loop body introduces modifications conducting such a response; this includes, among others:
    <ul>
      <li>The edge bearing the <code>nodeAddress</code> is removed and a new edge with the same address connecting to a different node is inserted.</li>
      <li>The active node is modified using the <i>seek</i> (<code>s</code>) statement, which can associate the edge bearing the <code>nodeAddress</code> with a different node.</li>
      <li>The <code>nodeAddress</code> might be invalidated by an operation, including any of those state above, which designates the <i>NodeLoop</i> itself as faulty, ultimately conditioning an error.</li>
    </ul>
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>An error of the type <code>InvalidNodeAddressError</code> occurs if the <code>nodeAddress</code> does not match the value stored in any of the outgoing edges of the active node at any instant when the termination condition is checked, that is, immediately before the execution of the <code>statement</code>s.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>No intrinsic side effects exist.</li>
    <li>However, statements inside of the loop body may introduce such effects.</li>
  </ul>
</p>
<p>
  <p><strong>Users' notes:</strong></p>
  <p>Ascertain that the statements in the loop body, when altering the graph topology, yet maintain consistency with respect to the <code>nodeAddress</code>. This paravaunt includes that the active node, at the end of the loop body and ere the next iteration check, at least contains an edge addressable with the <code>nodeAddress</code>.</p>
</p>
<p>
  <p><strong>Implementers' notes:</strong></p>
  <p>Do not reuse the node object associated with the <code>nodeAddress</code> for repeated indagation, but instead query the currently amenable edge with the <code>nodeAddress</code> before each repetition of the loop body, as the active node and its neighborhood are capability of modifications incurred by the processed statements.</p>
<pre>Input:
  nodeAddress : address

Local:
&nbsp; graph       : Graph
&nbsp; testNode    : Node

Compute:
&nbsp; let testNode ← graph.getNodeAt (nodeAddress)
&nbsp; 
&nbsp; if testNode.value > 0 then
&nbsp;   { Execute loop body statements. }
&nbsp;   [...]
&nbsp;   { Note that the test node must be updated, as the "nodeAddress" }
&nbsp;   { may now point to another node.                                }
&nbsp;   testNode ← graph.getNodeAt (nodeAddress)
&nbsp; end if</pre>
</p>

<p>
  <strong>Examples:</strong>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td></td>
        <td>
          <pre>[*
  o*
  -*\1
]</pre>
        </td>
        <td>
          <pre>graph.nodeLoop
(
  ACTIVE_NODE,
  function ()
  {
    graph.output(ACTIVE_NODE),
    graph.minus(ACTIVE_NODE, 1)
  }
)</pre>
        </td>
      </tr>
    </tbody>
  </table>
</p>

<h3>Edge Loop</h3>
<p>
  <p><strong>Syntax:</strong></p>
  <p><code>{<code><i>edgeAddress</code></i> <code><i>statement...</i></code>}</code></p>
</p>
<p>
  <p><strong>Interface:</strong></p>
  <p><code>graph.edgeLoop (testEdgeValue : byte, body : (function () : void))</code></p>
</p>
<p>
  <p><strong>Summary:</strong></p>
  <p>Executes the series of zero or more <code>statements</code> as long as an outgoing edge storing the <code>edgeValue</code> exists for the active node. The first occasion on which this condition fails its satisfaction results in the continuation of the program with the source portion immediately following the edge loop section.</p>
</p>
<p>
  <p><strong>Description:</strong></p>
  <p>
    The <i>EdgeLoop</i> provides a facility for repeated execution of a body of statements, the continuation of which depends upon a specific edge's existence as an outgoing connection from the active node.
  </p>
  <p>
    An <code>edgeValue</code> must be provided, designating the edge value which, following from the active node, determines the outgoing test edge for the current iteration. The edge amenable to this value is searched; its presence, if attested, incites another repetition of the loop body; otherwise, no leaving edge with such an element being found, the <i>EdgeLoop</i> is immediately aborted, continuing with the following commands, if any. Note that upon each iteration, as the incipient action, the edge value will be tested. This means that the actual edge under scrutinity, if represented by a dedicated object in an implementation, might alter if the loop body introduces modifications conducting such a response.
  </p>
  <p>
    The following actions might induce an effective alteration of the program in regard to the test edge:
    <ul>
      <li>The edge bearing the <code>edgeValue</code> is removed.</li>
      <li>One of the endpoint nodes connected to the edge bearing the <code>edgeValue</code> is removed, which mandatorily destroys the connecting edge itself.</li>
      <li>The active node is modified using the <i>seek</i> (<code>s</code>) statement, which can lead into a node not being associated with an outgoing edge bearing the <code>edgeValue</code>.</li>
    </ul>
  </p>
</p>
<p>
  <p><strong>Exceptional situations:</strong></p>
  <ul>
    <li>None.</li>
  </ul>
</p>
<p>
  <p><strong>Side effects:</strong></p>
  <ul>
    <li>No intrinsic side effects exist.</li>
    <li>However, statements inside of the loop body may introduce such effects.</li>
  </ul>
</p>
<p>
  <p><strong>Implementers' notes:</strong></p>
  <p>
    Ascertain that the statements in the loop body, when altering the graph topology, yet maintain consistency with respect to the <code>edgeValue</code>. This paravaunt includes that each edge object, at the end of a loop body and ere the next iteration, is consistent in regard to the stored value. If, for instance, edges are represented by records or classes, storing their value, and at the same time a mapping of edge values to outgoing edge objects is maintained in the node structure, modifying either of the association key and the edge object value should retain parity betwixt the two pieces of information.
  </p>
  <pre>Input:
  edgeValue : byte

Local:
&nbsp; graph     : Graph
&nbsp; edge      : Edge

Compute:
&nbsp; let edge ← graph.getEdgeWith (edgeValue)
&nbsp; 
&nbsp; if edge ≠ null then
&nbsp;   { Execute loop body statements. }
&nbsp;   [...]
&nbsp;   { Note that the test edge must be updated, as the "edgeValue" }
&nbsp;   { may now point to another edge object.                       }
&nbsp;   edge ← graph.getEdgeWith (edgeValue)
&nbsp; end if</pre>
</p>
<p>
  <strong>Examples:</strong>
  <table>
    <thead>
      <tr>
        <th>Intention</th>
        <th>Kolmogorov code</th>
        <th>Interface code</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Moves from the active node's edge with the value 1 to the neighbor node while such an edge storing the element 1 exists.</td>
        <td>
          <pre>{\1
  o*
  s\1
}</pre>
        </td>
        <td>
          <pre>graph.edgeLoop
(
  ACTIVE_NODE,
  function ()
  {
    graph.output(ACTIVE_NODE),
    graph.seek(1)
  }
)</pre>
        </td>
      </tr>
    </tbody>
  </table>
</p>


<h1>Exceptions</h1>
<p>
  Exceptional situations arise in circumstances where the completion of a command is perforce admitted as unrealistic. The unredeemable nature designates such situations as sufficiently critical so as to assume the program's ultimate failure. The Kolmogorov language in its commensurately basic personality does not establish error handling facilities, compelling the programmer to ensure himself preliminary measures for their obviation.
</p>
<p>
  The following types of errors are conceivable as encounters during a program's life time; additional signals and interrupts may be superimposed by concrete implementations, however, being not intrinsical to the language itself:
</p>
<p>
  <code>InputError</code> — Signals that the source for the reception of input data — usually a user-supplied ASCII character — fails to respond to a request. Frequent causes for such symptoms constitute I/O problems on the system.
</p>
<p>
  <code>InvalidByteValueError</code> — Signals that a byte value or numeric address violates the valid range of [0,255]. This type of error is utilized primarily for literal byte expressions, as byte values manipulated as a part of operations on nodes and edges are always coerced into the correct boundaries. However, if any implementation adjudges to impose an additional level of stringency in the latter circumstances, abnormal cases might be subsumed by such a condition.
</p>
<p>
  <code>InvalidNodeAddressError</code> — Signals that a particular node is not fit for being subjected to a specific requested operation. Usually this ensues from an attempt to remove the active node.
</p>
<p>
  <code>MissingEdgeError</code> — Signals that a requested edge, specified by its value and expected to be leaving from the active node, could not be found. Any command dependent upon the retrieval of an edge or node by an edge's value admits susceptiblity to this abnormal condition.
</p>
<p>
  <code>OutputError</code> — Signals that the destination for the printing of data fails to respond to a behest. Frequent causes for such symptoms constitute I/O problems on the system.
</p>


<h1>Lacunae in the Specification</h1>
<p>
  Despite being of a throughout composition, the original specification of the Kolmogorov programming language suffered an infliction by several ambiguities, the most prominent of which shall be now enumerated and accompanied by the selected resolution:
</p>
<ol>
  <li>
    <p><strong>Details of the Kolmogorov graph</strong></p>
    <p>Regarding the multifarious variants of the Kolmogorov graph, an authorative pointer to the concrete realization would have been commended. The original description of the KUM eschewed edge values; in lieu addresses from one node to another were defined in terms of an intermediate node, acting as an “address node,” connected on both sides to the two related vertices. Subsequent definitions superseded this interstitial node by a directed or undirected edge whose value would bear the address. Some concepts imposed further restrictions on the structure, for instance by mandating the assurance of symmetry: If a directed edge with the value <i>x<sub>e</sub></i> leaves from the node <i>v</i> towards <i>w</i>, a second edge in the opposite direction with the same value <i>x<sub>e</sub></i> must lead from <i>w</i> into <i>v</i>. The choice of representation affects the implementation of many commands in the Kolmogorov language, including among others: <i>assign</i>, <i>join</i>, <i>removeNode</i>, and <i>removeEdge</i>.</p>
    <p>On the foundation of the specifications and examples as suggestive adminicles, the Kolmogorov language is conceived as an asymmetric directed graph: Each edge is directed, with the edge value being the unique address from the origin node to the destination endpoint. Insertion of an edge does not implicate the creation of an opposite edge with the same value.</p>
  </li>
  <li>
    <p><strong>Initial graph configuration</strong></p>
    <p>While the initial state of the graph can easily be assumed to be in a minimal level of elaboration, the langugage standard does not assure this overtly.</p>
    <p>The initial state has thus been chosen to include a single node with the element zero (0), assigned the role of the active node.</p>
  </li>
  <li>
    <p><strong>Missing node behavior</strong></p>
    <p>
      The standard document does not express a strategy for handling missing nodes. Two policies can be realistically imposed:
      <ol>
        <li>An error is signaled, conducted with a severity sufficient to abort the program immediately and irrevocably.</li>
        <li>The command or expression involved in the offense is simply ignored, acquiescing to a proceeding with a contingently corrupted program state.</li>
      </ol>
      The predicament incurred by this incertitude in particular affects the handling of the <i>NodeLoop</i>, as this construct tests a queried node until its value descends to zero or below. The capability to treat an non-existing node inquires into the question whether its absence shall be tantamount to a zero-valued vertex.
    </p>
    <p>It has been settled upon the signaling of an error, that is, the first strategy of the mentioned possiblities. Apart for the intrinsic convolutions of a corrupted state accompanied with nimious leniency, the absence of a connection likens to the assayed access of an invalid sequence index on the representation of a linear tape.</p>
  </li>
  <li>
    <p><strong>Node value transgression behavior</strong></p>
    <p>It is not stated which measures should be applied if a node's value by influence of some statement transgresses the valid byte range of [0,255] For example, the two statements <code>-*\255 -*\255</code> reduce the active node's value to dubious quantity -510.</p>
    <p>It is assumed that the node value shall be quietly clamped into the valid range [0,255]. That is, for a <i>value</i> of the type <code>byteValue</code>, the following formula shall apply to obtain the <i>actualValue</i>: <i>actualValue = max (0, min (value, 255))</i>.</p>
  </li>
  <li>
    <p><strong>Whitespaces</strong></p>
    <p>Obmutescence is exercised regarding the tolerance and limitations of whitespaces. Natheless, based upon the adduced examples, their liberal presence around commands, expressions, and iteration constructs, as well as comments can be deducted.</p>
    <p>Lacking suasive arguments otherthwart, whitespaces shall be permitted around all constructs as well as betwixt instructions and their parameters.</p>
  </li>
</ol>


<h1>References</h1>

<p>[ackerman2017computability] Nathanael L. Ackerman, Cameron E. Freer, <i>On the computability of graph Turing machines</i> (2017).</p>

<p>[ackerman2017graph] Nathanael L. Ackerman, Cameron E. Freer, <i>Graph Turing Machines</i> (2017).</p>

<p>[blass2004algorithms] Andreas Blass, Yuri Gurevich, <i>Algorithms: A Quest for Absolute Definitions</i> (2004).</p>

<p>[dershowitz2012formalizationshort] Nachum Dershowitz, Evgenia Falkovich, <i>A Formalization and Proof of the Extended Church-Turing Thesis</i> (2012).</p>

<p>[esolang2019kolmogorovmachine] Various, <i>Kolmogorov machine - Esolang</i>, <a href="https://esolangs.org/wiki/Kolmogorov_machine Kolmogorov machine" target="_blank">https://esolangs.org/wiki/Kolmogorov_machine Kolmogorov machine</a>, accessed 2021-01-03.</p>

<p>[esolang2021kolmogorov] Johnny Thorbjorn Morrice, <i>Kolmogorov - Esolang</i>, <a href="https://esolangs.org/wiki/Kolmogorov" target="_blank">https://esolangs.org/wiki/Kolmogorov</a>, accessed 2021.</p>

<p>[gurevich1993kolmogorov] Yuri Gurevich, <i>On Kolmogorov Machines and Related Issues</i> (1993).</p>

<p>[levashkin2020kolmogorov] Sergei Levashkin, Victor Alexandrov, Adolfo Guzmán-Arenas, <i>Kolmogorov's Legacy: Algorithmic Theory of Informatics and Kolmogorov Programmable Technology</i> (2020).</p>

<p>[morrice2009bottles] Johnny Thorbjorn Morrice, <i>99 Bottles of Beer | Language Kolmogorov</i>, <a href="http://www.99-bottles-of-beer.net/language-kolmogorov-2000.html" target="_blank">http://www.99-bottles-of-beer.net/language-kolmogorov-2000.html</a> — The “99 bottles of beer” program, presented by the creator of the Kolmogorov progamming language.</p>

<p>[schumann2013towards] Andrew Schumann, Krzysztof Pancerz, <i>Towards an Object-Oriented Programming Language for Physarum Polycephalum Computing</i> (2013).</p>

<p>[sieg1996kgraph] Wilfried Sieg, John Byrnes, <i>K-graph Machines: generalizing Turing's machines and arguments</i> (1996).</p>

<p>[sieg1996kgraphlectnote] Wilfried Sieg, John Byrnes, <i>K-graph Machines: Generalizing Turing's Machines and Arguments</i> (1996).</p>

<p>[sieg1996kgraphpaper] Wilfried Sieg, John Byrnes, <i>K-graph Machines: generalizing Turing's machines and arguments</i> (1996).</p>

<p>[wikipedia2020pointermachine] Wikipedia, <i>Pointer machine - Wikipedia</i>, <a href="https://en.wikipedia.org/wiki/Pointer_machine" target="_blank">https://en.wikipedia.org/wiki/Pointer_machine</a>, accessed 2021-10-01 — Description of pointer machines, abstract machines which include Kolmogorov-Uspensky.</p>

<p>[wikipedia2021abstractmachine] Wikipedia, <i>Abstract machine - Wikipedia</i>, <a href="https://en.wikipedia.org/wiki/Abstract_machine" target="_blank">https://en.wikipedia.org/wiki/Abstract_machine</a>, accessed 2021-10-01 — Definition of the term “abstract machine” to which the Kolmogorov-Uspensky and the Turing machine belong.</p>
