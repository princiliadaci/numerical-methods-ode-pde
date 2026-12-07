# Project 7: Reflection

Group project (Group 7), Python course, AIMS Senegal 2026-2027.

## How our code changed

**First version: each function checked its own input.**
- If `a` was not an `int` or a `float`, we used `isdigit()` to see if it was a number written as text, then `float()` to convert it.
- The same block was copied in `newton_sqrt`, `bisection_sqrt` and `newton_cbrt`.
- `isdigit()` only accepts digits, so `"0.25"` and `"-4"` were refused, even though 0.25 worked when given as a number.
- An input that is not a text, like `None`, crashed the program, because only a text has `isdigit()`.

**Second version: the function `convert`.**
- We do not know what the user will type, so we put all the checking in one function, `convert`, called at the start of each method.
- The minus sign is kept aside in `sign` and removed.
- For a decimal number, we cut the text at the point and put the two parts back together.
  The decimal part is divided by 10 to the power of its number of digits, not of its value: `"0.05"` must give 5/100 and not 5/10.

**Fixes after testing `convert`.**
- At first the sign was forgotten for decimal numbers: `convert("-2.5")` gave 2.5. We fixed it by returning `sign*a`.
- When `convert` returned the message `"This is not a number!"`, `newton_sqrt` compared this text with 0 and crashed.
  We added a check just after `convert`: if the result is not a number, the function returns the message and stops.

**Testing extreme values.**
- With only the absolute test of the statement, `newton_sqrt(1e-10)` returned 1e-10 instead of 1e-05: the test is already true at the start when `a` is very small.
- So for a < 1 we use a relative test. The loop also stops when `x` no longer changes, so a very large `a` cannot make it run forever.

## One bug we had and how we fixed it

**The bug.** When we first checked the input, Python raised `'int' object has no attribute 'isdigit'`.

**Why.** `isdigit()` only works on a text, and we were calling it on an `a` that was already a number.

**How we fixed it.** We check the type first:
- If `a` is already an `int` or a `float`, we keep it as it is.
- We call `isdigit()` only when `a` is a text.

This check later moved into `convert`, which also refuses anything that is neither a number nor a text.

## What we learned

- Test the special cases (0, negative numbers, very small and very large numbers, text input) and not only the examples of the statement.
- An absolute tolerance does not fit every scale: a relative tolerance is safer.
- Newton's method converges much faster than bisection (quadratic against linear convergence), but bisection always converges once the root is in the interval.
