Here are some examples of expressions.

# Basic calculation
An expression in three forms (infix, prefix and postfix):
- 4*(10+15-50/2)
- *(4 -(+(10 15) /(50 2)))
- (4 ((10 15)+ (50 2)/)-)*

Here are some complex expressions:
- (12-5*i)/|12-5|
- 2-4*i*8+2*i

By the way, the second and third expressions are similar to those without the multiplication operator. For example, the calculator interprets the expression _(0.2 88.3)_ as _0.2*88.3_. Here, we can write _(4 ((10 15)+ (50 2)/)-)._ Moreover, note that division in integer mode is Euclidean division. For example, the expression 4784/11 returns:
- 434 in integer mode
- 434.9090909 in real and complex mode
- 4784/11 in rational mode

# Use of some functions
These are some prefix expressions equal to zero:
- (789 |-789|)-
- (9mod2 (120032 0)**)-

To compute them, you must switch to real mode. **Please click on the "REAL" button.** 
- (12.3e3 ln(1))*
- (((5! log(1e120))- (2 3 55 6)mod3)+ (cos(pi) 5)*)+

# Approximation
According to Java25, the approximation of a constant number does not match the expression.
For example, _(1+5**(1/2))/2-phi_  or _sin(pi)_.

# Random number
Depending on the user's seed and the domain mode, the behavior of the random generator changes:
- INTEGER & RATIONAL: random(n)
- REAL & COMPLEX: random

Naturally, we can use this generator in expressions:
- -(random(40) 40)
- *(random 1e4)

# Advice
Do not forget to click on the seed and precision buttons when you change the value. The "Help" button shows an overview of the application's possibilities.