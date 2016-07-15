#Hyper-dash mechanics

##How does osu! decide if a jump is a hyper-dash?

Instead of a set distance over time that a jump must exceed to become a hyper-dash, osu! uses a constant number that it compares to `distance-time`. For example, when `CS=4`, this constant becomes 57, so what osu! does is it checks if `(distance-time)>57`. If this expression is true, then the jump becomes a hyper-dash, otherwise no hyper-dash is added.

##How is the Hyper Constant calculated?

First, assume that if `CS=0`, then `hyper_constant=86`. Calculating the Hyper Constant then depends on whether an integer CS is used or if a decimal CS is used.

###Calculating the Hyper Constant with integer CS

The Hyper Constant decreases differently depending on whether the CS is even or odd.

If the CS is odd, then the Hyper Constant for that CS is equal to the Hyper Constant for the previous CS minus 7. For example, the Hyper Constant for `CS=1` is equal to the Hyper Constant for `CS=0` minus 7, or `86-7=79`. Thus the Hyper Constant for `CS=1` is 79.

If the CS is even, then the Hyper Constant for that CS is equal to the Hyper Constant for the previous CS minus 8, instead of 7. For example, the Hyper Constant for `CS=2` is equal to the Hyper Constant for `CS=1` minus 8, or `79-8=71`. Thus the Hyper Constant for `CS=2` is 71.

This pattern continues, with a table of CS and the resulting Hyper Constant below

| CS | Hyper Constant |
|----|----------------|
| 0  | 86             |
| 1  | 79             |
| 2  | 71             |
| 3  | 64             |
| 4  | 56             |
| 5  | 49             |
| 6  | 41             |
| 7  | 34             |
| 8  | 26             |
| 9  | 19             |
| 10 | 11             |

###Calculating the Hyper Constant with decimal CS

Because the Hyper Constant changes differently depending on whether the CS is even or odd, the amount that the Hyper Constant changes between decimal CS depends on whether the integer part of CS is even or odd.

If the integer portion of CS is odd, then (assuming that `CS=1`) the Hyper Constant decrements by 1 when `CS=1.1, 1.2, 1.3, 1.5, 1.6, 1.7, 1.9, 2.0`. If the integer portion of CS is even, then (assuming that `CS=2`) the Hyper Constant decrements by 1 when `CS=2.1, 2.3, 2.4, 2.5, 2.7, 2.8, 2.9`. This is shown more clearly in the two tables below.

| CS  | Hyper Constant |
|-----|----------------|
| 1.0 | 79             |
| 1.1 | 78             |
| 1.2 | 77             |
| 1.3 | 76             |
| 1.4 | 76             |
| 1.5 | 75             |
| 1.6 | 74             |
| 1.7 | 73             |
| 1.8 | 73             |
| 1.9 | 72             |
| 2.0 | 71             |

| CS  | Hyper Constant |
|-----|----------------|
| 2.0 | 71             |
| 2.1 | 70             |
| 2.2 | 70             |
| 2.3 | 69             |
| 2.4 | 68             |
| 2.5 | 67             |
| 2.6 | 67             |
| 2.7 | 66             |
| 2.8 | 65             |
| 2.9 | 64             |
| 3.0 | 64             |

As you can see, the original rules for integer CS are maintained with the Decimal CS decrementing rules.