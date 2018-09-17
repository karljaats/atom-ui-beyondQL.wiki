

== Fridge Computation ==

In the Beyond world, data can be stored in various ways.  From a syntactic point of view there are the following storage specifiers:

;<code>constexpr</code>
: This specifier indicates data which is known at compile time.

;<code>fridge</code>
: This indicates data which is stored in or on the "Fridge". Since quantum information has to be isolated from external influences, including light and heat, the qubits are held in a special container called the fridge. In the Beyond thinking, results of measurement are stored in or on the fridge (before they are processed further).  Similarly, classical data which influences a quantum circuit while it is running is stored in or on the fridge.

== Introduction ==

In general there are 3 types of data at compiletime and runtime of the to-compile beyond programm. Namely cold bits (cold data, corresponding to the modifier "constexpr"), Fridge bits (Fridge data, corresponding to the modifier "fridge") and qubits. Where cold and Fridge bits are classical bits, which can only be in state 0 or 1, and qubits are quantum bits, which can be in superposition and entangled according to the laws of quantum mechanics. The name "Fridge" bits come from the fact, that the Fridge bits are stored and processed in or next to the actual quantum computer. And the quantum computer in cooled down to temperatures near absolute zero, so the Fridge bits are physically located in some kind of fridge.

== Control flow ==

If-s, While-s and For-s also exist in two form although the syntax for both is the same. Namely it can be a constexpr-if or a fridge-if. It's a constexpr-if if the condition involves only references and constepxr-primitives, while the condition of fridge-if can contain fridge-primitives. Because of a limitation of current quantum computers, inside the if-block and the else-block of a fridge-if there are no assignments allowed. So the following code will give an error: (The same holds for <code>while</code> and <code>for</code> as well not only for <code>if</code>)

<source>
//counter example won't compile
fridge boolean b = ...;
QuBit x = ...;
QuBit y = ...;
if(b) {
    x = y;
}
</source>

==Hardware restrictions==
Since all the computations on Fridge bits have to be done in the "fridge", most hardwares (= backends = quantum computers) allow using Fridge bits only in very severely restricted ways. Mostly fridge bits come in so-called classical registers containing several fridge bits at once, and they can in <code>if</code>-conditions only be used together. We hope that the hardware company will allow way more flexibility regarding Fridge bits soon, however now the compiler has to "live" with the limited support.
