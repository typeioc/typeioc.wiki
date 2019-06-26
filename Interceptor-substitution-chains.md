When multiple substitutions for the same member are provided, they form an execution chain. Every predecessor in the chain can pass a result of the execution to its successor. Every successor in the chain can receive a result of predecessor execution. If substitution does not invoke its successor, execution chain stops. Let's consider situations where multiple interceptions can occur:

* Multiple substitutions for the same method name.<br/>
    The simplest scenario. We deliberately specify multiple interceptors for the same member.

* Multiple substitutions with no member name.<br/>
    Substitutions with no member name specified, apply to all members.

