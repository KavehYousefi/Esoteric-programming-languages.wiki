<h1>Introduction</h1>
<p>
  The <code>TPK</code> algorithm represents a program suitable for testing selected capabilities of programming languages.
</p>


<h1>History and Context</h1>
<p>
  In order to exhibit and juxtapose the characteristics of several historically interesting programming languages in the course of their work <i>The Early Development of Programming Languages</i>, published in 1976, Donald E. Knuth and Luis Trabb Pardo introduced the TPK algorithm. The name itself is established upon a calembour, alluding to the word “typical”, probably reflecting the commonality of the involved tasks.
</p>
<p>
  As an exhibitory tool, the TPK algorithm partakes of a nature innate to all sample programs, that is, the substantiation of a testee's conformance with the established requirements, the most prominent participant of which ought to be the <i>Hello, World!</i> program, already introduced in the year 1974 as a companion to the language <i>B</i>. In the particular field of esoteric programming languages, the <a href="https://esolangs.org/wiki/Category:Program_forms" target="_blank">program forms</a> listing hosted at <a href="https://esolangs.org/wiki/Main_Page" target="_blank">Esolang</a> provides tasks embued with the purpose of proving basic language features as an exposure of pragmatism in the rather debonair context of their occurrence.
</p>
<p>
  TPK differentiates itself by the gamut of traits grazed during a series of operations as variegated as arithmetic, input and output, data structures, and error handling, limining a sophistication not shared by the kinship related of above. Upon consideration of the compass and its exclusions, the feature set probed by the algorithm might convey the prima facie assessment of a product of arbitrariness; it is, however, an unalienable requisite to assay the criteria in the context of Knuth's and Pardo's intentions. The authors' work originated in the middle of the 1970s, contemporaneous with the now long deprecated language <i>Algol 60</i>, while the languages under scrutinity were located at the temporal incipience of modern computation — sometimes forty years further into the preterite —, thus not expected to accomplish any more advanced objectives. The settlement for these types of data and instructions was fitted for the circumstances of TPK's conception and purposes.
</p>


<h1>Concept</h1>
<p>
  The algorithm allocates a sequence <i>a = (a<sub>1</sub>, a<sub>2</sub>, …, a<sub>11</sub>)</i> of a size sufficient to accommodate eleven real-valued elements and initializes these by prompting the user for data. Relying on a function <i>f(t) = sqrt(abs(t)) + 5 &middot; t<sup>3</sup></i>, defined as <i>f:real&rarr;real</i>, each element <i>a<sub>i</sub></i>, traversing from the sequence end to the start, is induced as a parameter to <i>f</i>, and the result <i>y = f(a<sub>i</sub>)</i> is further indagated. If eventuating an error by overflowing the system memory, a dedicated signal informs about the abnormality in behavior, without, however, aborting the program; otherwise, if successfully calculated, <i>y</i> is printed to an output channel.
</p>
<p>
  Expressed in pseudocode, the process can be extracted from below:
</p>

<pre>
{ The function to apply on each element of sequence "a". }
function f(t)
  INPUT:
    t ∈ real
  OUTPUT:
    y ∈ real
  let y ← sqrt(abs(t)) + 5 · t³
  return y
end function

procedure TPK ()
  INPUT:
    None.
  OUTPUT:
    None.
  let a ← (a[1], a[2], …, a[11]), with a[i] ∈ real
  
  for i ← 1 up to 11
    a[i] ← read a number x from user, with x ∈ real
  end for
  
  for i ← 11 down to 1
    let y ← call f(a[i]), with y ∈ real
    if y overflows then
      signal error
    else
      print y
    end if
  end for
end procedure
</pre>

<p>
  The below Common Lisp code offers an exemplary implementation of the algorithm:
</p>

<pre>
(declaim (ftype (function (real) real)     f))
(declaim (ftype (function ()     (values)) TPK))

(defun f (tee)
  "Computes a series of rather expensive arithmetic operations involving
   the parameter TEE and yielding a large result, which is returned."
  (declare (type real tee))
  (the real (+ (sqrt (abs tee)) (* 5 (expt tee 3)))))

(defun TPK ()
  "Implements the TPK algorithm and returns no value."
  (let ((a (make-array 11 :element-type 'real :initial-element 0.0)))
    (declare (type (vector real 11) a))
    
    ;; Initialize the vector "a" with user-supplied data.
    (loop for i of-type (integer 0 11) from 0 upto 10 by 1 do
      (setf (aref a i) (read)))
    
    ;; Compute the result of the function "f" applied to each element of
    ;; the vector "a" and react appropriately.
    (loop for i of-type (integer -1 10) from 10 downto 0 by 1 do
      (let ((y (f (aref a i))))
        (declare (type real y))
        (if (> y 400)
          (format T "~&~a TOO LARGE" i)
          (format T "~&~a ~a" i y)))))
  (values))
</pre>


<h1>Variability</h1>
<p>
  <p>
    The above delineated version incorporates a thoroughly general and abstract view of the TPK. In order to accommodate for commonly encountered limitations of potential target machines, certain aspects have been homologated by the originators to deviate.
  </p>
  
  <h2>Integers in lieu of Real Numbers</h2>
  <p>
    Imprimis, the constraint regarding real-valued input may be alleviated for systems with integers as only numeric objects to resort to the native type. A ramification of the simplified number set, the only operation affected by this modification, <i>sqrt</i>, must be redefined in its specification. Let <i>isqrt(x)</i> be a square root computation function, accepting an integer argument <i>x</i> and returning a non-negative integer result. If defined on such a restricted machine, <i>isqrt(x)</i> must yield a result less than or equal to the real-valued analog <i>sqrt(t)</i>, with a real-typed input <i>t</i> corresponding to the integer version <i>x</i>; that is: <i>isqrt(x) &le; sqrt(t)</i>.
  </p>
  
  <h2>Numerical Messages</h2>
  <p>
    For systems impounded to numeric output only, the error signaling, whether by a condition mechanism or visual display, can be substituted by the sentinel value 999.
  </p>
  
  <h2>Alternative Input</h2>
  <p>
    An utter lack of input and output facilities may be countered by obtaining the input sequence <i>a</i> from a different source, or even pretending its external provision while literally composing the data. The concrete provenance resolves to the system's capacities and may subsume into such primitive exertions as fixed literals, as well as the more aleatory choice of random numbers.
  </p>
  
  <h2>Collocation of Results in the Data Vector instead of Outputs</h2>
  <p>
    The output messages' lacuna will then be rectified with the help of a dedicated result vector of 22 elements <i>b = (b<sub>1</sub>, b<sub>2</sub>, …, b<sub>22</sub>)</i>. Objects at the eleven odd indices, namely <i>b<sub>1</sub>, b<sub>3</sub>, b<sub>5</sub>, b<sub>7</sub>, b<sub>9</sub>, b<sub>11</sub>, b<sub>13</sub>, b<sub>15</sub>, b<sub>17</sub>, b<sub>19</sub>, b<sub>21</sub></i>, contain copies of the input data of <i>a</i>; the second moeity, comprising the eleven even-indexed places <i>b<sub>2</sub>, b<sub>4</sub>, b<sub>6</sub>, b<sub>8</sub>, b<sub>10</sub>, b<sub>12</sub>, b<sub>14</sub>, b<sub>16</sub>, b<sub>18</sub>, b<sub>20</sub>, b<sub>22</sub></i>, carry the result values for the preceding odd-indexed input elements. The structure hence conforms to: <i>b = (a<sub>1</sub>, f(a<sub>1</sub>), a<sub>2</sub>, f(a<sub>2</sub>), …, a<sub>11</sub>, f(a<sub>11</sub>))</i>. In conformance with the above stated sentinel for overflows, an inflicted function result in <i>b</i> is set to 999.
  </p>
  
  <h2>Overflow Simulation</h2>
  <p>
    Finally, the overflow behavior, if not accomplishable by a system under the conditions limned in the pseudocode, for instance by reporting an exceptional situation or returning a special entity such as <i>infinity</i> (&infin;) or <i>not a number</i> (NaN), can be simulated by choice of a certain threshold whose transgression will be regarded tantamount to an unsound occasion. Knuth and Pardo established the constant integer value 400 as the supremum for a function result of <i>f(x)</i>, above which an overflow shall be imputed.
  </p>
  
  <p>
    <p>
      A pseudocode expression is the following:
    </p>
    
<pre>
{ The function to apply on each element of sequence "a". }
function f(t)
  INPUT:
    t ∈ integer
  OUTPUT:
    y ∈ integer
  let y ← isqrt(abs(t)) + 5 · t³
  return y
end function

{ Note that "TPK_integer" is marked as a function because the data }
{ vector containing the input data and function results will be    }
{ returned rather than printed.                                    }
function TPK_integer ()
  INPUT:
    None.
  OUTPUT:
    The twenty-two elements data vector, composed of each actual
    datum followed either by its f function result when employed
    as its input, or by the sentinel 999 which designates an
    overflow during the computation of f.
  let a ← (a[1], a[2], …, a[22]), with a[i] ∈ integer
  
  for i ← 1 up to 21 by 2
    a[i] ← retrieve or generate some number x, with x ∈ integer
  end for
  
  for i ← 21 down to 1 by 2
    let y ← call f(a[i]), with y ∈ integer
    if y overflows then
      a[i+1] ← 999
    else
      a[i+1] ← y
    end if
  end for
  
  return a
end function
</pre>

  <p>
    This implementation in Common Lisp relies on the aforementioned principles, administering to the input data creation a randomization algorithm.
  </p>

<pre>
(declaim (ftype (function (integer) integer)             f))
(declaim (ftype (function ()        (vector integer 22)) TPK))

(defun f (tee)
  "Computes a series of rather expensive arithmetic operations in the
   space of integer numbers involving the parameter TEE and yielding
   a large result, which is returned."
  (declare (type integer tee))
  (the integer (+ (isqrt (abs tee)) (* 5 (expt tee 3)))))

(defun TPK ()
  "Implements the TPK algorithm using integer arithmetic and
   substituting outputs by storage in the data vector, finally returning
   this vector."
  (let ((a (make-array 22 :element-type 'integer :initial-element 0)))
    (declare (type (vector integer 22) a))
    
    ;; Initialize the input sequence A.
    (loop for i of-type (integer 0 23) from 0 upto 21 by 2 do
      (setf (aref a i) (random 10)))
    
    (loop for i of-type (integer -2 21) from 20 downto 0 by 2 do
      (let ((y (f (aref a i))))
        (declare (type integer y))
        (if (> y 400)
          (setf (aref a (+ i 1)) 999)
          (setf (aref a (+ i 1)) y))))
    
    (the (vector integer 22) a)))
</pre>
  </p>
</p>


<h1>Capabilities</h1>
<p>
  The TPK program inquires into several features of programming languages, either proving their existence or divulging their absence, demarcating in the former case the extent or limitations.
</p>
<ul>
  <li>
    <strong>Floating-point numbers:</strong>
    <ul>
      <li>
        Purpose: Exhibit the faculty of handling floating-point numbers.
      </li>
      <li>
        Description: All data subject to storage and transfer is defined in terms of real numbers, also known as floating-point values. Ensuing from this, an implementing programming language requires access to the respective representation. Languages and systems eschewing this set may yet be able to fulfil the less potent integer variant of the TPK algorithm.
      </li>
    </ul>
  </li>
  <li>
    <strong>Arithmetic operations:</strong>
    <ul>
      <li>
        Purpose: Test the provision of arithmetic operations.
      </li>
      <li>
        Description: A set of basic and extended arithmetic operations is required to satisfy the algorithm: addition, multiplication, square root calculation, exponentiation, and obtention of the absolute value. The deployment or implementation thereof attests the language's practical nature. Considering the original formulation for real-typed values, the focus is basically laid upon floating-point arithmetic. Supplementing these instructions, comparison operators, exemplified in <i>greater than</i> and, in explicit iteration control involving the indexing variable, <i>equal</i> and <i>less than</i>, are necessitated.
      </li>
    </ul>
  </li>
  <li>
    <strong>Collections:</strong>
    <ul>
      <li>
        Purpose: Demonstrate the ability to store ordered, randomly accessible numeric data.
      </li>
      <li>
        Description: The vector <code>a</code> imposes the necessity to maintain a fixed-size data sequence capable of random read and write access. While no essential requirement, tenability resides in the assumption that the collection concords to insertion ordering.
      </li>
    </ul>
  </li>
  <li>
    <strong>Variables and parameters:</strong>
    <ul>
      <li>
        Purpose: Check availability of variables and parameters.
      </li>
      <li>
        Description: Several uses of variables accompany the algorithm. Beside the general occasions as references to the array <code>a</code>, “global” to the TPK procedure, <code>y</code> operates strictly locally in a loop body. An iteration variable, <code>i</code>, is intended chiefly as an array traversal mechanism, bound in close conceptual proximity to the loop control. Despite the Procrustean specification of all these varieties in Knuth's and Pardo's original algorithm description, many especially modern programming languages discriminate the three cases at least partially — local/global, iteration driver, and iteration body variables. Further, the special case of parameters as “input variables” inhabits the auxiliary function <code>f</code> in the form of its only argument <code>t</code>.
      </li>
    </ul>
  </li>
  <li>
    <strong>Conditional expressions:</strong>
    <ul>
      <li>
        Purpose: Apply the faculty of conditional expressions.
      </li>
      <li>
        Description: A bipartite conditional expression imposes a prequisite to the error handling in the context of overflow detection. Beside this explicit application, at least two further employments for case distinguishments can be traced: The first, usually perfectly invisible, obtention of the absolute value in the <code>abs</code> function can be assumed an intrinsical part of the language library itself. If already exceeding the boundaries of supplied avails, the initial encounter is testified in this function's custom implementation. Betwixt these two contrasting use cases, imposed as an optional or adscititious concomitant, the validation of the user input while populating the vector <code>a</code> can be inserted in the form of a data type check, a proviso concerning the reliable inducement of either real or integer items.
      </li>
    </ul>
  </li>
  <li>
    <strong>Iteration:</strong>
    <ul>
      <li>
        Purpose: Test the repetition facility.
      </li>
      <li>
        Description: Both the data initialization and its processing depend upon iterating the vector <code>a</code>. The ordained programming language thus must supply a construct for repeated execution of arbitrary code. The fashion of its realization — whether by specialized access of the iterated constructor, thus directly traversing the collection, or coincidental means, such as integer variables as indices — offers more detailed intelligence on the language capabilities. Supplementing the fact of its existence, navigation in the reverse direction — from a collection tail to its head, or from a larger index descending to a lower —, is included in TPK.
      </li>
    </ul>
  </li>
  <li>
    <strong>Custom routines:</strong>
    <ul>
      <li>
        Purpose: Demonstrate the capability to define custom routines.
      </li>
      <li>
        Depending upon the language's repertoire, the code section <code>f</code> can be defined as a function, procedure, or other instruction storage, additionally requiring arguments, local, or globally operating data for input and output. <i>COBOL</i>, for example, while permitting the definition of procedures, is restricted to global variables in its <i>working-storage section</i>, coercing input and output to flow along these channels. In languages destitute of instruction modularization the code must perforce be stated in-line in the location of its necessity.
      </li>
      <li>
        <strong>Additional note — functional objects:</strong> The repeatedly invoked function <code>f</code> commits in the most general case to a functional object, inducible into the program as a parameter. If a programming language is capable of supporting higher-order functions, same capability can be demonstrated in this locus. A design thus endowed expresses a more flexible view on instruction definitions. <i>Common Lisp</i> belongs to the languages able to accept functions as parameters.
      </li>
    </ul>
  </li>
  <li>
    <strong>Input:</strong>
    <ul>
      <li>
        Purpose: Attest the modes of human-to-machine communication by prompting and accepting numeric data; probe conversion from external formats to internal representations.
      </li>
      <li>
        In order to initialize the vector <code>a</code> a facility must exist to import user-supplied data. If interactive features elude the language's compass, either parametrization or, in the most primitive case, literal element statement must be adduced. A transcription is necessitated from the nature of the user input value to the real number domain defined as the sequence element type.
      </li>
    </ul>
  </li>
  <li>
    <strong>Output:</strong>
    <ul>
      <li>
        Purpose: Attest the modes of machine-to-human communication by displaying numeric and textual data; probe conversion from internal representations to external formats.
      </li>
      <li>
        The program reaction to processing elements of the vector <code>a</code> is transmitted to an output conduit. In corollary, some type of communication from the machine to the user ought to be reserved. In the face of lacking textual output, a numeric sentinel of 999 is allowed to simulate the error signaling. Disrespondency to this requirement can be alleviated by storing this particular value in a second result sequence, corresponding to the input data <code>a</code>. In any case a conversion, either implicit by the output instruction itself or explicity through the programmer's effort, from the internal integer index <code>i</code> and real-valued sequence element of <code>a</code> to a visual representation for the display must be exercised.
      </li>
    </ul>
  </li>
  <li>
    <strong>Error handling:</strong>
    <ul>
      <li>
        Purpose: Explore the inquiry into and reaction to exceptional situations.
      </li>
      <li>
        The original description of the TPK algorithm concurs on the reaction to success and failure on operation upon the data in <code>a</code>. Languages granted more sophisticated error handling mechanisms may substitute the failure message by signaling the condition according to the available means.
      </li>
    </ul>
  </li>
</ul>


<h1>Deficiencies</h1>
<p>
  As stated in the introductory portion, the TPK algorithm's design specifically targets a certain set of capabilities of programming languages for indagation and qualification. While the selection is relatable, its compass is by some degree culpable of arbitrariness. A few features eluded from capture are enumerated below, forming a list without exhaustion:
</p>
<ul>
  <li><strong>Scope:</strong> The involvement of variables establishes the only occasion where TPK, implicitly, verges on the topic of scopes, a subject not restricted to data but also overlapping instructions. The material tightly associates with advanced features, such as closures, and whence with philosophies promoted by a language.</li>
  <li><strong>Parameter types:</strong> Covering a wide range of possibilities, of paravaunt significance accounts the distinction of input and output parameters, or “read-only” juxtaposed to “read-and-write” inputs to a custom routine. The <i>C</i> programming language possesses an extensive record of usage regarding the latter by aid of pointers. TPK, in its only function <code>f</code>, demonstrates exclusively the former case.</li>
  <li><strong>Recursion:</strong> With the inclusion of functions and loops, the compital treatment of recursion as in necessity of the former and in contest with the latter does not integrate into the algorithm's compass.</li>
</ul>


<h1>Conclusion</h1>
<p>
  Several frailties have been adduced in the choice of tested features. It attends to propriety to consider TPK in the context of its conception and utility. Its deployment was intended to apply to a broad suite of <strong>early</strong> programming languages — anticipated naturally to be of primitive to inchoate substance.
</p>
<p>
  The distinguishment betwixt the manifold variable uses ultimately form an inquiry into opinions, and inclinations even today act as attractor towards or repellents from global or local variables. Multiple values as a language feature frequently deprecate output parameters; lacking of such, records and classes aid as composites in their stead.
</p>
<p>
  Recursion, as an implement the application of which valorizes the extant infrastructure of functions, superimposes, in the face of iteration instructions, a kind of “luxurious” facility. Even modern practice frequently eschews recursive solutions for looping constructs, based upon efficiency and comfort. Tail recursion, granted as an indeed more recondite specimen, while able to administer performance gains as compared to the general variant, does neither warrant ubiquitous effectivity, nor does it levy little of complexity to its device instead of simple recursion or loops.
</p>
<p>
  The TPK algorithm, while destitute of certain features, accomplishes with respect to contemporary developments still a basic measure of a programming language's usefulness. The modest impositions encumbered upon the candidate's requirements perform <i>a fortiori</i> a deictic function for those languages advancing in the incipient stage of evolution, the epitome of which enumerate esoteric languages.
</p>


<h1>References</h1>

<p>[johnson1997langB] S. C. Johnson, B. W. Kernighan, <i>The Programming Language B</i>, <a href="https://www.bell-labs.com/usr/dmr/www/bintro.html" target="_blank">https://www.bell-labs.com/usr/dmr/www/bintro.html</a>, accessed 2021-11-02 — Describes the programming language <i>B</i>.</p>

<p>[knuth1976early] Donald E. Knuth, Luis Trabb Pardo, <i>The Early Development of Programming Languages</i>, 1976, page 3–5.</p>

<p>[wikipedia2021helloworld] Wikipedia, <i>"Hello, World!" program - Wikipedia</i>, <a href="https://en.wikipedia.org/wiki/%22Hello,_World!%22_program" target="_blank">https://en.wikipedia.org/wiki/%22Hello,_World!%22_program</a>, accessed 2021-11-02 — Describes the “Hello, World!” program.</p>

<p>[wikipedia2021tpk] Wikipedia, <i>TPK algorithm - Wikipedia</i>, <a href="https://en.wikipedia.org/wiki/TPK_algorithm" target="_blank">https://en.wikipedia.org/wiki/TPK_algorithm</a>, accessed 2021-11-02 — Describes the TPK algorithm.</p>
