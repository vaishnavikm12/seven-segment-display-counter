# Seven-segment display counter

The Arduino code in the report maps each digit from 0 to 9 to a pattern of seven outputs. The `displayDigit(num)` function selects the pattern with a switch statement.

[Open the project report](7%20segment%20display.docx) · DOCX

## Pin assignment

| Segment | a | b | c | d | e | f | g |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Arduino pin | D2 | D3 | D4 | D5 | D6 | D7 | D8 |

## Trace the digit zero

For `case 0`, the code sets **a–f HIGH** and **g LOW**. The outer segments form a loop and the centre bar stays dark. Turning on the centre bar as well produces 8 on an active-high display.

The sketch is embedded in the Word document. Check the display polarity before adapting the output table.

[See the seven-segment reference guide](https://github.com/vaishnavikm12/seven-segment-display-guide)

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
