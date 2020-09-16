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
* Static numbers can be decimals or integers; ex: `10`

**Examples:**
* `a == b` means `a` is (approximately) same distance from the cell as `b` is.
* `a > b and c < d` means the cell receives more `a` signal than `b`, and less `c` signal than `d`.
* `a == b or a > b and c > b` **Without using parenthesis, `or` has higher precedence, so it is interpreted as: `(a == b) or ((a > b) and (c > b))`**
* `a == 10` means signal `a` is ~10, creating a circle around leader cell `a`.
* `(not(a > b or c <= d)) or (g == d and c == f)`

## Set Operations:
* Parenthesis `()`
* `union` or `join`
* `intersection` or `intersect`
* `difference` or `minus`


**Examples:**
* `groupC = groupA union groupB` Where the population `groupC` is created from the union of `groupA` and `groupB`.
* `groupD = (groupA union groupB) intersection groupC` Where the population `groupD` is created from the intersection of the union of `groupA` and `groupB` combined, and `groupC`. 