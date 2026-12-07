# Project 7: Square roots with Newton and bisection

Group project, Python course (Block 1), AIMS Senegal 2026-2027. The code is in [`project.ipynb`](project.ipynb).

## 1. What our program does

Our program finds the square root of a number with two methods, Newton and bisection. Both start with a guess and improve it
again and again, until the guess is close enough. Each function returns the answer and the number of steps it needed,
so we can see which method is faster.

We do not know what the user will type, so a function `convert` first turns the input into a number. The user can give a number,
or a number written as text, such as `"3"`, `"-0.25"`, `"+7"` or `".5"`. If the input is not a number at all, the user gets a message instead of an error.

## 2. How the code works

**`convert`**
- If the input is already an `int` or a `float`, `convert` returns it unchanged.
- If it is neither a number nor a text, `convert` returns `"This is not a number!"`.
- For a text, it first removes the spaces and keeps aside a `-` or `+` sign.
- If only digits are left, it returns `sign*int(a)`.
- If there is exactly one point, it splits the text into the integer part and the decimal part, then puts them back together.
  - The decimal part is divided by 10 to the power of its number of digits: `"3.25"` gives 3 + 25/100.
  - An empty part counts as 0, so `".5"` gives 0.5 and `"3."` gives 3.0.

**`newton_sqrt`**
- It first calls `convert`.
- A negative number gets a message: the square root does not exist.
- For `a = 0` it returns `(0, 0)`.
- Otherwise it starts with `x = a` and repeats `x = (x + a/x) / 2` until `x*x` is close enough to `a`.
- The test is `abs(x*x - a) < 0.000001` for a ≥ 1, and the relative test `abs(x*x - a) < 0.000001 * a` for a < 1.
  Otherwise a tiny number like 1e-10 would be accepted as its own square root.
- The loop also stops when `x` no longer changes (at most 100 steps), so a huge number like 1e20 cannot make it run forever.

**`bisection_sqrt`**
- It starts like Newton, then keeps the root between `low` and `high`.
- At each step it takes the middle `mid`.
  - If `mid*mid < a`, the root is on the right, so `low = mid`.
  - Otherwise `high = mid`.
- It stops when `high - low < 0.000001`.
- When `a < 1` it starts with `high = 1`, because then √a > a (√0.25 = 0.5 > 0.25).

## 3. Example results

| a | Newton (answer, steps) | Bisection (answer, steps) |
|---|---|---|
| 3 | (1.73205081, 4) | (1.732051, 22) |
| 5 | (2.23606798, 5) | (2.236068, 23) |
| 100 | (10.0, 7) | (10.0, 27) |
| 0.25 | (0.50000002, 4) | (0.499999, 20) |

Special cases:

| Call | Result |
|---|---|
| `newton_sqrt(-4)` | `The square root of -4 doesn't exist` |
| `newton_sqrt(0)` | `(0, 0)` |
| `newton_sqrt("0.25")` | `(0.50000002, 4)`, the same as with the number 0.25 |
| `newton_sqrt("abc")` | `This is not a number!` |

## 4. Think and explain

**Which method needs fewer steps?** Newton: for `a = 3`, it needs 4 steps against 22 for bisection.

**Correct digits for `a = 2`.** The successive values are 1.5, 1.41667, 1.414216 and 1.41421356, while √2 = 1.41421356237…
After each step they have about 1, 3, 6 and 12 correct decimals.
The number of correct digits roughly doubles at each step, because the error is squared: x_new − √a = (x − √a)² / (2x).
This is called quadratic convergence.

Bisection only halves the interval at each step. It needs about log₂(a / 10⁻⁶) steps, which is 22 for a = 3.
So it gains one digit every 3.3 steps or so.

## 5. Extra: cube root

`newton_cbrt` uses x_new = x − (x³ − a) / (3x²).

We first tried the square-root tolerance (0.000001). For 27 it gave 3.000000001793672. Adding one zero changed nothing.
With two more zeros (0.00000001) the function did one more step and gave exactly 3.0, so we kept that tolerance.

There is no special case for negative numbers, because a negative number has a cube root: `newton_cbrt("-8")` gives -2.0.
