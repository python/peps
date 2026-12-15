:orphan:

.. _824-original-proposal:

=====================================
Appendix: PEP 824 - Original proposal
=====================================

.. important::

    This is the original proposal for :pep:`824` **- None-coalescing
    operators** as submitted to the Steering Council for deliberation.
    It decided to only accept ``??``, while rejecting ``??=``. Please
    see :ref:`PEP 824<824-acceptance-notice>` for the acceptance notice.

Abstract
========

This PEP proposes adding two new operators.

* The "``None``-coalescing" operator ``??``
* The "``None``-coalescing assignment" operator ``??=``

The general idea is to provide a conditional operator, similar to ``or``,
which instead of truthiness, checks for ``None`` values.

The "``None``-coalescing" operator evaluates the left-hand side,
checks whether it is ``not None``, and if not, returns the result.
If the value is ``None``, the right-hand side is evaluated and returned.

The "``None``-coalescing assignment" operator will only assign the
right-hand side to the left-hand side if the left-hand side evaluates
to ``None``.

They are roughly equivalent to:

.. code-block:: python

    # a ?? b
    _t if ((_t := a) is not None) else b

    # a ??= b
    if a is None:
        a = b


Motivation
==========

First officially proposed over ten years ago in (the now deferred) :pep:`505`,
the idea to add ``None``-coalescing operators has been along for some
time now, discussed at length in numerous threads, most recently in
[#discuss_revisit_505]_ and [#discuss_none_coalescing]_.
This PEP aims to capture the current state of
discussion and proposes a specification for addition to the Python
language. In contrast to :pep:`505`, it will only focus on the two
``None``-coalescing operators. See the `Deferred Ideas`_ section for
more details.

``None``-coalescing operators are not a new invention. Several other
modern programming languages have so called "``null`` coalescing"
operators, including TypeScript [#ts]_, ECMAScript (a.k.a. JavaScript)
[#js_1]_ [#js_2]_, C# [#csharp]_, Dart [#dart_1]_ [#dart_2]_,
Swift [#swift]_, Kotlin [#kotlin]_, PHP [#php_1]_ [#php_2]_ and more.

The general idea is to provide a conditional operator, similar to ``or``,
which instead of truthiness, checks for ``None`` values.

Explicit checks for ``None``
----------------------------

It is common in Python to use ``None`` as a default value that cannot
be confused with other inherent default values like ``[]``, ``""`` or
``0``. Most code working with such functions either does some kind
of validation to make sure a valid value is actually returned, maybe
returning early or raising an exception if it is not, or provides
a default / fallback value. To do this, it is common to use
``is None`` /  ``is not None`` checks.

.. code-block:: python

    class User:
        name: str | None
        @property
        def age(self) -> int | None: ...

    def show_user_age(user: User):
        age = user.age
        if age is None:
            age = "unknown"
        print(f"The user age is {age}")

Though the intent is clear, it is quite verbose. The target name has to
be repeated multiple times just to be able to assign a default value
to the target variable. It is possible to write this in a more concise
form using a conditional expression. However, that has its own issues.

.. code-block:: python

    def show_user_age(user: User):
        age = user.age if user.age is not None else "unknown"
        print(f"The user age is {age}")

Especially for fairly simple value expressions, it is not uncommon to
just repeat them, like in the example above, instead of using an
assignment expression. This could cause problems if the value expression
has side effects which would be executed twice now. Furthermore, there
is not a single agreed upon way to write these expressions. Instead of
putting the value first, some might prefer to invert the check to use
``is None`` instead. Reader need to constantly be aware of these
challenges, increasing the mental load.

Using the "``None``-coalescing" operator ``??`` instead, helps to keep
the expression short and predictable while still clearly communicating
the intent.

.. code-block:: py824

    def show_user_age(user: User):
        age = user.age ?? "unknown"
        print(f"The user age is {age}")

Overwrite ``None`` values
-------------------------

Sometimes it might be necessary to assign a fallback value inside an
object. To do so, the expression is usually written twice. Once for
the ``is None`` check, and again for the assignment.

.. code-block:: python

    def fix_user_name(user: User):
        if user.name is None:
            user.name = "unknown"

Using the "``None``-coalesce assignment" operator ``??=`` helps to
avoid repeating the expression. Especially for more complex once,
this will make it easier to read and write.

.. code-block:: py824

    def fix_user_name(user: User):
        user.name ??= "unknown"

Defaults for function arguments
-------------------------------

Function argument defaults are evaluated in the parent scope.
That is a common issue in cases where the default value is a
mutable object or depends on the function context itself.
In these cases, a typical solution is to allow ``None`` as argument
and assign the fallback value inside the function itself.

.. code-block:: python

    def show_user_name(user: User | None):
        if user is None:
            user = create_default_user()
        print(f"The user name is {user.name}")

This could be rewritten as:

.. code-block:: py824

    def show_user_name(user: User | None):
        user ??= create_default_user()
        print(f"The user name is {user.name}")


Specification
=============

The ``None``-coalescing operator
--------------------------------

The ``??`` operator is added. It first evaluates the left-hand side.
The result is cached, so that the expression is not evaluated again.
If the value is ``not None``, the cached result is returned. If it is
``None``, the right-hand side expression is evaluated and returned instead.

.. code-block:: python

    # a ?? b
    _t if ((_t := a) is not None) else b

.. _824-original-spec-chaining:

Chaining
********

An expression like ``a ?? b ?? c ?? d`` evaluates its subexpressions
(``a``, ``b``, etc.) from left to right until it finds a value that is
not ``None`` or reaches the end. If all values are ``None``, the result
is ``None``.

Like ``and`` and ``or``, ``??`` is **associative**: ``(a ?? b) ?? c``
has the same meaning as ``a ?? (b ?? c)``.

Precedence
**********

The precedence of ``??`` will be lower than ``or`` but higher than
conditional expressions. Parentheses can be added as necessary to
modify the precedence of individual expressions. Setting the precedence
like this means ``or`` can easily be replaced with ``??`` where
appropriate without any surprises. A few examples of how implicit
parentheses would be placed:

.. code-block:: py824

    # x or y ?? 2
    (x or y) ?? 2

    # a ?? b if c else d
    (a ?? b) if c else d

AST changes
***********

A new ``Coalesce`` operator is added to ``boolop`` for use in ``BoolOp``
nodes.

.. code-block:: ASDL

    expr = BoolOp(boolop op, expr* values)
        | ...

    boolop = And | Or | Coalesce

Grammar changes
***************

A new ``??`` token is added, as well as a new ``coalesce`` rule. Every
rule which previously referenced the ``disjunction`` rule is updated
to refer to the ``coalesce`` rule instead.

.. code-block:: PEG

    coalesce:
        | disjunction ('??' disjunction)+
        | disjunction

    disjunction:
        | conjunction ('or' conjunction)+
        | conjunction


The ``None``-coalescing assignment operator
-------------------------------------------

The ``??=`` operator is added. It performs a conditional assignment.
As such it will first evaluate the left-hand side and check that the
value is ``None`` and only then evaluate and assign the result from
the right-hand side. If the first value is ``not None``, the evaluation
and assignment of the right-hand side are skipped.

.. code-block:: python

    # a ??= b
    if a is None:
        a = b

This has the same effect as ``a = a ?? b``, except that there is no
assignment when ``a`` is not ``None``.

Subexpression caching
*********************

Subexpressions on the left-hand side are only evaluated once before
being cached. This is similar to augmented assignments.

.. code-block:: python

    # a.b.c ??= d
    if (_t1 := a.b).c is None:
        _t1.c = d

    # func().var[other()] ??= x
    if (_t2 := func().var)[(_t3 := other())] is None:
        _t2[_t3] = x

AST changes
***********

A new ``BoolAssign`` AST node is added. Similar to ``AugAssign``,
it stores a ``target`` and ``value`` expression as well as
the boolean operator ``Coalesce``.

.. code-block:: ASDL

    stmt = ...
        | AugAssign(expr target, operator op, expr value)
        | BoolAssign(expr target, boolop op, expr value)

Grammar changes
***************

A new ``??=`` token is added. Additionally, the ``assignment`` rule
is extended to include the "``None``-coalesce assignment".

.. code-block:: PEG

    assignment:
        | NAME ':' expression ['=' annotated_rhs]
        | ('(' single_target ')'
            | single_subscript_attribute_target) ':' expression ['=' annotated_rhs]
        | (star_targets '=')+ annotated_rhs !'=' [TYPE_COMMENT]
        | single_target augassign ~ annotated_rhs
        | single_target boolassign ~ annotated_rhs

    boolassign:
        | '??='


Backwards Compatibility
=======================

Existing programs will continue to run as is. So far code which used
either ``??`` or ``??=`` raised a ``SyntaxError``.


Security Implications
=====================

There are no new security implications from this proposal.

.. _824-original-how-to-teach:

How to Teach This
=================

Prerequisites
-------------

Students should already know how the short-circuit operators ``and`` and
``or`` work, and what counts as truthy and falsy values.

Basics
------

The ``??`` operator is a short-circuit operator like ``and`` and ``or``
that only checks whether its left argument is ``None``. The others check
for truthiness or falsiness, and treat values like ``0``, ``""`` and ``[]``
as falsy.

``a ?? b`` is equivalent to ``a if a is not None else b``, except that
``a`` is only evaluated once. Similarly, ``a or b`` is equivalent to
``a if a else b``, with ``a`` evaluated only once.

For example, ``d.get(key) ?? make_default()`` calls ``make_default()``
only when the key is missing or its value is ``None``. By contrast,
``d.get(key, make_default())`` always evaluates ``make_default()``, and
still returns ``None`` when the key is present with a ``None`` value.

The ``??=`` operator is the conditional assignment operator derived from
``??``. ``a ??= b`` has the same effect as ``a = a ?? b``, except that
there is no assignment when ``a`` is not ``None``. Like augmented
assignment, it evaluates the target only once. For example, in
``a[index()] ??= b``, ``index()`` is called only once. The right-hand
side is evaluated only when the target's value is ``None``.

.. _824-original-how-to-chaining:

Chaining
--------

An expression like ``a ?? b ?? c ?? d`` evaluates its subexpressions
(``a``, ``b``, etc.) from left to right until it finds a value that is
not ``None`` or reaches the end. If all values are ``None``, the result
is ``None``.

Like ``and`` and ``or``, ``??`` is **associative**: ``(a ?? b) ?? c``
has the same meaning as ``a ?? (b ?? c)``.

Operator precedence
-------------------

The ``??`` operator has a lower precedence than ``or`` and ``and``.
Thus, ``a ?? b or c`` means ``a ?? (b or c)``, and ``a and b ?? c``
means ``(a and b) ?? c``. To get the opposite grouping, use explicit
parentheses.

This precedence is a convention. For clarity, we recommend always adding
parentheses when mixing ``??`` with ``and`` or ``or``.

When to use
-----------

This is useful when you find yourself writing expressions like
``a if a is not None else b`` a lot. It can also replace
``a if a else b`` and ``a or b`` when a ``None`` check is intended:
use ``a ?? b`` for either.

The ``??=`` operator is handy for providing defaults for arguments.
For example:

.. code-block:: python

    def add_default_user(users: list[User] | None = None) -> list[User]:
        if users is None:
            users = []
        users.append(create_default_user())
        return users

This can be compacted to:

.. code-block:: py824

    def add_default_user(users: list[User] | None = None) -> list[User]:
        users ??= []
        users.append(create_default_user())
        return users

When not to use
---------------

Do not use these operators when you also want to check for other falsy
values. For example, ``name ?? "unknown"`` preserves an empty string,
whereas ``name or "unknown"`` replaces ``""`` with ``"unknown"``.

Reading expressions out loud
----------------------------

Reading expressions out loud is always lossy. This PEP does not
intent to define an unambiguous way of speaking these operators.
The following is therefore merely meant as a suggestion.

``None``-coalescing operator
****************************

+---------------------------+--------------------------+----------------------------+
| Code                      | Pattern                  | Example                    |
+===========================+==========================+============================+
| .. code-block:: py824     | "... or ... if None"     | "user dot age ``or``       |
|                           |                          | unknown ``if None``"       |
+     user.age ?? "unknown" +--------------------------+----------------------------+
|                           | "... coalesce with ..."  | "user dot age              |
|                           |                          | ``coalesce with`` unknown" |
+---------------------------+--------------------------+----------------------------+

``None``-coalescing assignment operator
***************************************

+-----------------------------+------------------------------+------------------------------------+
| Code                        | Pattern                      | Example                            |
+=============================+==============================+====================================+
| .. code-block:: py824       | "if ... is None, assign ..." | "``if`` user dot name ``is None``, |
|                             |                              | ``assign`` unknown"                |
+     user.name ??= "unknown" +------------------------------+------------------------------------+
|                             | "assign ... to ... if None"  | "``assign`` unknown ``to`` user    |
|                             |                              | dot name ``if None``"              |
+-----------------------------+------------------------------+------------------------------------+


Reference Implementation
========================

A reference implementation is available here:
`diff <https://github.com/python/cpython/compare/7d6e165ae77afeb73ed088c635151007d799a819...7ed41935f2f42141355f7eebe4d3abf9995f78ea>`__.


Deferred Ideas
==============

``None``-aware access operators
-------------------------------

:pep:`505` also suggest the addition of the "``None``-aware access"
operators ``?.`` and ``?[ ]``. As the "``None``-coalescing" operators
have their own use cases, the "``None``-aware access" operators were
moved into a separate document, see :pep:`823`. Both proposals can be
adopted independently of each other, though they do work well together.

Other conditional assignment operators
--------------------------------------

While this PEP is focused on the "``None``-coalescing assignment"
operator, it is worth pointing out that the logic behind it could easily
be extended to cover ``and=`` / ``or=``. This would match the existing
conditional assignment operators ``&&=`` and ``||=`` in other programming
languages such as ECMAScript (a.k.a. JavaScript) [#js_and_assign]_
[#js_or_assign]_, Ruby [#ruby]_ and Perl [#perl]_.

Add ``operator.coalesce``
-------------------------

It was suggested to add a new ``coalesce`` function to the ``operator``
module. This was deferred since the other boolean operators ``and`` and
``or`` do not have a corresponding function either yet.
:py:func:`operator.and_` and :py:func:`operator.or_` exist but those
map to the binary operations ``&`` and ``|``.

Add a combined ``??:=`` operator
--------------------------------

Another idea was to add an operator which combines ``??=`` and ``:=``
into one: ``??:=``. It could be used like an assignment expression but
would only assign values if the target is ``None``. This is outside the
scope of this PEP.


Rejected Ideas
==============

Add new (soft-) keyword
-----------------------

Python does have a history of preferring keywords over symbols. For
example, though a lot of languages use ``&&`` and ``||`` as conditional
operators, Python uses ``and`` and ``or`` respectively. As such it was
suggested to use a new (soft-) keyword, e.g. ``otherwise``, instead of
``??``.

While the keywords ``and`` and ``or`` help avoid ambiguity with the
binary operators ``&`` and ``|``, there is not a corresponding binary
operator for ``??``. Furthermore, both keywords are well established
in spoken and written language and therefore immediately obvious to the
reader. Not to mention they are also quite short with just two and three
characters.

In comparison, a new (soft-) keyword would likely not have the same
benefits. There is no established short name for it, so while ideas
like ``otherwise`` could be added, they do not convey an inherent
meaning and for that reason do not provide an immediate advantage.
In contrast, the ``??`` operator is well-known from other major
programming languages.

Lastly, using a (soft-) keyword for the "``None``-coalescing assignment"
operator poses additional questions and readability concerns.

.. code-block:: py824

    a = otherwise b

    a otherwise= b

Add ``??`` as a binary operator
-------------------------------

:pep:`505` originally suggested to add ``??`` as another binary operator.
As such it would have bound more tightly than the proposed
`specification <Precedence_>`_.

Though this would have worked fine, it would have suggested that ``??``
is similar to other binary operators like ``+`` or ``**``. This is not
the case. While binary operators first evaluate the left- **and**
right-hand side before performing the operation, for ``??`` only the
left-hand side is evaluated if the values is ``not None``. The
"``None``-coalescing" operator is much more closely related to the
conditional operators ``or`` and ``and`` which also short-circuit the
expression for truthy and falsy values respectively.

Due to their similarities, it is even fair to describe ``??`` as just
a specialized variant of ``or``. While ``or`` checks for all falsy
values, ``??`` only checks for the narrower ``None``. For truthy values
and ``None``, they will output the same:

.. code-block:: py824-console

    >>> a = None
    >>> a or 2
    2
    >>> a ?? 2
    2

Use different precedence for ``??``
-----------------------------------

It was discussed what the precedence for ``??`` should be, in particular
in relationship to ``or``.

Looking at the other modern programming languages which have "``null``
coalescing" operators, two options for the precedence emerge.

1. A precedence between binary and comparison operators as seen in
   both Swift [#swift_precedence]_ and Kotlin [#kotlin_precedence]_
   for their "Nil-Coalescing" and "Elvis" operators respectively.

2. A precedence between the logical ``OR`` and conditional / ternary
   operators, see C# [#csharp_precedence]_, Dart [#dart_precedence]_ and
   PHP [#php_precedence]_. JS / TS [#js_precedence]_ is similar, though
   parentheses are required when mixing ``??`` with either ``||`` or
   ``&&``. (See the next `section <Require parentheses when mixing ??
   with and and or_>`_ for more details on that.)

The relationship of the ``None``-coalescing operator proposed in this
PEP to other programming languages is by design. Therefore, it does not
make sense to choose yet another precedence only for Python.

With the decision to add ``??`` as a boolean operator, see the rejected
idea `Add ?? as a binary operator`_ for the rational, only a precedence
close to ``and`` and ``or`` makes sense. As such, option (1) is
rejected.

The ``??`` operator only handles a subset of values compared to ``or``,
just ``None`` instead of all falsy values. By assigning a precedence
lower than ``or``, option (2), it is guaranteed that a ``not None``
but falsy result of the more specific check ``??`` is preserved and
does not get overwritten by the broader ``or`` check.

.. code-block:: py824

    args = {"user_name": ""}  # str or None (if not given as input)
    config = {"default_name": "Alice"}

    args["user_name"] ?? config["default_name"] or "Guest"

In the example above the user explicitly supplied an empty string,
a falsy value, which should be passed on. Assuming a precedence for
``??`` lower than ``or``, the expression would short-circuit and
return ``""`` directly after evaluating ``args["user_name"]``
because ``"" is not None``. Changing the precedence to be equal or
higher than ``or`` would mean that ``or "Guest"`` is evaluated even
though a valid value was already supplied.

The altered precedence would break the assumption that ``??`` can
short-circuit a boolean expression also containing ``or`` for
``not None`` but falsy values, without explicit parentheses. Thus,
a precedence lower than ``or`` is chosen, option (2), see
`Precedence`_ specification.

Require parentheses when mixing ``??`` with ``and`` and ``or``
--------------------------------------------------------------

As explained `before <Use different precedence for ??_>`_, JavaScript
requires parentheses when mixing ``??`` with ``&&`` or ``||``. It was
suggested that Python could do the same.

The PEP acknowledges that combining different boolean operators can
be confusing and explicitly recommends the use of parentheses for added
clarity in the `How to teach this <Operator precedence_>`_ section.
The question to answer therefore is not whether parentheses are useful
but rather if they should be enforced by the language grammar.

This is rejected. For one, the benefit from strict enforcement would
be minimal. Not only will both ``a ?? b or c`` and ``a or b ?? c``
expressions evaluate as a reader expects without having to think
about grouping or precedence -- they will short-circuit after each
operand if the condition is met -- but developers are likely to add
parentheses on their own anyway just to make it more obvious.
A larger ecosystem trend can also be seen in the increasing
prevalence of linter and auto-formatter rules requiring or outright
adding parentheses for boolean expressions automatically, e.g. for
Ruff ``RUF021`` [#ruf021]_.

Furthermore, strict enforcement would add a new special case compared
to ``and`` and ``or`` which would need to be thought and remembered
every time instead of the more general recommendation to just always
use parentheses when mixing any boolean operators, which already exists.

Lastly, while JavaScript requires parentheses, the other languages
with similar precedence only do so when it is required by their type
system. Python itself does not require explicit parentheses for any
other operator either. Even for assignment expressions which
almost always require parentheses, it is not a strict enforcement but
rather a necessity created by the low precedence of ``:=``.

Add ``??=`` as ``AugAssign``
----------------------------

:pep:`505` also suggested to add ``??=`` as an ``AugAssign`` node.

So far ``AugAssign`` is only used for binary operators, including
``??=`` which is a conditional assignment operator would therefore
be confusing. Furthermore, ``AugAssign`` statements always evaluate
the left- **and** right-hand side, without any short-circuiting.
This is a major difference compared to "``None``-coalescing" assignments.

Make ``??=`` atomic
-------------------

It was proposed to make the "``None``-coalescing" assignment operator
atomic to avoid race conditions when different threads try to use
``??=`` on the same target. As the operator first checks if the
left-hand side evaluates to ``None`` before assigning a value, it is
possible that two threads see ``None`` and try to overwrite one another.

This was rejected since other operators with multiple steps, for example
``+=``, are not atomic either. In cases where race conditions are an
issue, existing synchronization primitives like locks should be used
instead.

Add protocol to customize coalesce behavior
-------------------------------------------

It was discussed to make the coalesce behavior customizable via a
protocol.

One of the advantages of ``??`` is that it is limited to only ``None``.
This avoids the ambiguity that would come with using ``or`` where it is
not always immediately obvious if a value will be truthy, especially
considering that objects can define a custom :py:meth:`object.__bool__`
method.


Common objections
=================

Just use a conditional expression
---------------------------------

The "``None``-coalescing" operators can be considered syntactic sugar
for existing conditional expressions and statements. As such some
questioned whether they would add anything meaningful to the
language as a whole.

As shown in the `Motivation`_ section, there are clear benefits to
using the "``None``-coalescing" operators. To summarize them again:

- They help avoid repeating the variable expression or having to
  introduce a temporary variable.

- Clear control flow, no more ``if ... is not None else ...`` and the
  inverse ``if ... is None else ...`` in the same code blocks,
  reducing the mental load while reading code.

- More concise while also being more explicit.

Proliferation of ``None`` in code bases
---------------------------------------

One of the reasons why :pep:`505` stalled was that some expressed their
concern how "``None``-coalescing" and "``None``-aware" operators will affect
the code written by developers. If it is easier to work with ``None``
values, this will encourage developers to use them more. They believe that
e.g. returning an optional ``None`` value from a function is usually an
anti-pattern. In their ideal world the use of ``None`` would be limited as
much as possible, for example with early data validation.

It is certainly true that new language features affect how the language
as a whole develops. Therefore any changes should be considered carefully.
However, just because ``None`` represents an anti-pattern for some, has
not prevented the community as a whole from using it extensively. Rather
the lack of "``None``-coalescing" operators has stopped developers from
writing concise expressions and instead often leads to more complex code
which is more difficult to read than necessary, see the `Motivation`_
section for more details.

``None`` is not special enough
------------------------------

Some mentioned that ``None`` is not special enough to warrant dedicated
operators.

"``None``-coalescing" operators have been added to a number of other
modern programming languages. Furthermore, adding ``??`` and ``??=``
is something which was suggested numerous times since :pep:`505` was
first proposed over ten years ago.

In Python ``None`` is frequently used to indicate the absence of
something better or a missing value. As such it is common to look
specifically for ``None`` values, for example, to provide a default
or fallback value.

There are better default values than ``None``
---------------------------------------------

It was pointed out that there are better domain-specific values to
signal the absence of a value. For example using ``""`` or an empty
collection as default where appropriate can eliminate unnecessary code.

While this is helpful to keep in mind, it does have its limitations
whenever the inherent default value is also a valid one. As example,
for number values ``0`` often cannot be used since there is no way
to differentiate it between being used as a default or as an actual
value.

It also does not work for custom types since those often do not
have default types at all.

Use custom sentinels instead of ``None``
----------------------------------------

In Python 3.15, :pep:`661` added the option to define custom sentinels
using :py:class:`sentinel`. This addressed an issue in cases where
``None`` itself is a valid value and thus could not be used as sentinel.

In general though, ``None`` will still be preferred if a sentinel is
needed, simply because it already exists for that exact purpose and
is easier to use.

Late-bound function argument defaults
-------------------------------------

Some suggested :pep:`671`, currently in draft and last updated 2022,
might be a better solution for the problem describe in
`Defaults for function arguments`_. While it arguably could be helpful
in some cases, using the syntax suggested in :pep:`671` here just
shifts the responsibility upstream because the function signature itself
would need to be changed. Instead of ``user: User | None`` as argument,
it would be ``user: User => create_default_user()``. It would be up to
the caller now to make sure ``None`` is never passed to the function
and the argument is omitted instead.

:pep:`671` cannot help though with other use cases like overwriting
``None`` values inside an object, as shown in `Overwrite None values`_.


Footnotes
=========

.. [#discuss_revisit_505] discuss.python.org: Revisiting PEP 505 - None-aware operators
   (https://discuss.python.org/t/revisiting-pep-505-none-aware-operators/74568)
.. [#discuss_none_coalescing] discuss.python.org: None-coalescing operator and null-coalescing assignment
   (https://discuss.python.org/t/none-coalescing-operator-and-null-coalescing-assignment/107510)
.. [#ts] TypeScript: Nullish Coalescing
   (https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html#nullish-coalescing)
.. [#js_1] JavaScript: Nullish coalescing operator (??)
   (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
.. [#js_2] JavaScript: Nullish coalescing assignment (??=)
   (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_assignment)
.. [#js_and_assign] JavaScript: Logical AND assignment (&&=)
   (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_AND_assignment)
.. [#js_or_assign] JavaScript: Logical OR assignment (||=)
   (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_OR_assignment)
.. [#js_precedence] JavaScript: Operator precedence
   (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table)
.. [#csharp] C# Reference: ?? and ??= operators
   (https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator)
.. [#csharp_precedence] C# Reference: Operator precedence
   (https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/#operator-precedence)
.. [#dart_1] Dart: Conditional expressions
   (https://dart.dev/language/operators#conditional-expressions)
.. [#dart_2] Dart: Assignment operators
   (https://dart.dev/language/operators#assignment-operators)
.. [#dart_precedence] Dart: Operators
   (https://dart.dev/language/operators)
.. [#swift] Swift: Nil-Coalescing Operator
   (https://docs.swift.org/swift-book/documentation/the-swift-programming-language/basicoperators/#Nil-Coalescing-Operator)
.. [#swift_precedence] Swift Operator precedence
   (https://www.programiz.com/swift-programming/operator-precedence-associativity)
.. [#kotlin] Kotlin: Elvis operator
   (https://kotlinlang.org/docs/null-safety.html#elvis-operator)
.. [#kotlin_precedence] Kotlin: Precedence
   (https://kotlinlang.org/grammar/#expressions)
.. [#php_1] PHP: Null Coalesce Operator
   (https://wiki.php.net/rfc/isset_ternary)
.. [#php_2] PHP: Null Coalescing Assignment Operator
   (https://wiki.php.net/rfc/null_coalesce_equal_operator)
.. [#php_precedence] PHP: Operator precedence
   (https://www.php.net/manual/en/language.operators.precedence.php)
.. [#ruby] Ruby: Abbreviated Assignment
   (https://ruby-doc.org/3.2/syntax/assignment_rdoc.html#label-Abbreviated+Assignment)
.. [#perl] Perl: Assignment Operators
   (https://perldoc.perl.org/perlop#Assignment-Operators)
.. [#ruf021] Ruff: parenthesize-chained-operators (RUF021)
   (https://docs.astral.sh/ruff/rules/parenthesize-chained-operators/)


Change History
==============

* 15-Dec-2026:

  - Replaced `Reference implementation`_ with link to diff with CPython.
    Removed link to online demo.

* 04-Nov-2026:

  - Updated `Add ?? as a binary operator`_
    and added `Use different precedence for ??`_
    and `Require parentheses when mixing ?? with and and or`_
    as rejected ideas.

* 31-Oct-2026:

  - Added section on `Chaining <824-original-spec-chaining_>`_ to the specification.
  - Added `Add operator.coalesce`_ and `Add a combined ??:= operator`_
    as deferred ideas.
  - Added `Add protocol to customize coalesce behavior`_ as rejected
    idea.

* 20-Oct-2026: Turned :ref:`824-original-how-to-teach` into a mini-tutorial.


Copyright
=========

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.
