#Circle Size Calculation

##What does Circle Size mean in Catch the Beat?

Although CS (circle size) changes the apparent size of the falling fruits and the catcher's dish, only the catcher's size changes when catching fruit. Thus the CS stat of a beatmap changes only the width of the catcher's dish.

##How does Circle Size correspond to the Catcher's size?

For integer CS, the catcher's size is related by the formula `size = 144 - 12 * CS`, where size is the width of the catcher's dish in pixels.

However, decimal CS to catcher size is calculated differently. Take `CS=2.5` as an example. First, the integer portion of CS is calculated, which results in `size = 144 - 12 * 2 = 120`. Then, the catcher size is subtracted by 2 whenever `CS=2.2, 2.3, 2.5, 2.7, 2.8, 3.0`. In our example, since `CS=2.5`, the catcher size is reduced by two 3 times, since the catcher size is reduced when `CS=2.2, 2.2, and 2.5`. The table below will make this kind of calculation more clear.

| CS  | Catcher Size |
|-----|--------------|
| 2.0 | 120          |
| 2.1 | 120          |
| 2.2 | 118          |
| 2.3 | 116          |
| 2.4 | 116          |
| 2.5 | 114          |
| 2.6 | 114          |
| 2.7 | 112          |
| 2.8 | 110          |
| 2.9 | 110          |
| 3.0 | 108          |

As you can see, the difference between the integer CS is still 12, maintaining the original integer equation