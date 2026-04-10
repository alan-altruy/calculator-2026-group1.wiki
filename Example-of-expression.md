Here some examples of expression.

# Basic calculation
An expression in three forms (infix, prefix and postfix):
- 4*(10+15-50/2)
- *(4 -(+(10 15) /(50 2)))
- (4 ((10 15)+ (50 2)/)-)*

Here, some complex expressions:
- (12-5*i)/|12-5|
- 2-4*i*8+2*i

By the way, the second and third expression are similar with to them without times operator. For example, the calculator interprets the expression _(0.2 88.3)_ as follows _0.2*88.3_. Here, we can write _(4 ((10 15)+ (50 2)/)-)._ Moreover, note that the division in integer mode is an entire division. For example, the expression 4784/11 returns:
- 434 in integer mode
- 434.9090909 in real and complex mode
- 4784/11 in rational mode

# Use of some functions
This some prefix expressions equals to zero:
- (789 |-789|)-
- (9mod2 (120032 0)**)-

To compute them, you must pass to real mode. **Please click on the button "REAL".** 
- (12.3e3 ln(1))*
- (((5! log(1e120))- (2 3 55 6)mod3)+ (cos(pi) 5)*)+

# Approximation
According to Java25, the approximation of constant number does not match the expression.
For example, _(1+5**(1/2))/2-phi_  or _sin(pi)_.

# Random number
Following the user's seed and the domain mode, the behaviour of the random generator changes:
- INTEGER & RATIONAL : random(n)
- REAL & COMPLEX : random

Naturally, we can use this generator for expression:
- -(random(40) 40)
- *(random 1e4)

# Advices
Do not forget to click on the seed and precision button when you change the value. "Help" button shows an overview with the possibilities of the application.