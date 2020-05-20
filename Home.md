# Welcome to the cell-population-manipulation wiki!

## Statements/Functions:
* [main](main)
* [select](select)
* [leader_elect](leader_elect)
* [place_leader](place_leader)

**Additionally, before every line, a hex code color can be specified to color that item a specific color.** Ex: `#fff a = select(...)`

## Conditions:
* Parenthesis `()`
* `or`
* `and`
* `not`
* `<`, `>`, `<=`, `>=`, `==`
* Static numbers to create circles, can be decimals or integers; ex: `10`

**Examples:**
* `a == b` Where `a` is the same distance from the cell as `b` is.\
* `a > b and c < d` Pretty obvious, where `a` is greater than `b` from the cell, and `c` must also be less than `d` from the cell.
* `a == b or a > b and c > b` **Without using parenthesis, `or` has higher precedence, so it is interpreted as: `(a == b) or ((a > b) and (c > b))`**
* `a == 10` Where `a` is ~10 units away from the cell, creating a circle around leader cell `a`.
* `(not(a > b or c <= d)) or (g == d and c == f)`

## Set Operations:
* Parenthesis `()`
* `union` or `join`
* `intersection` or `intersect`
* `difference` or `minus`

_PS: Each like does the same thing, where for example, either `union` or `join` can be used to describe an intersection with no difference._

**Examples:**
* `groupC = groupA union groupB` Where the population `groupC` is created from the union of `groupA` and `groupB`.
* `groupD = (groupA union groupB) intersection groupC` Where the population `groupD` is created from the intersection of the union of `groupA` and `groupB` combined, and `groupC`. 