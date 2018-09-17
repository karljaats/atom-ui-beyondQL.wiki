
== Ctrl and Dagger ==

A ctrl-statement follows the pattern <code>ctrl([some expression of type QuBit]) [some unitary statement i.e. statement not calling procedures]</code> and a dagger-statement follows the pattern <code>dagger [some unitary statement i.e. statement not calling procedures]</code>. So they might look like:
<source>
QuBit x = new QuBit();
ctrl(x) {
    some_unitary();
}
</source>
and
<source>
dagger {
    some_unitary();
}
</source>
