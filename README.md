# Insertion Sort

Practice insertion sort by arranging seven playing cards from ace to seven. The game runs offline in a single HTML file.

## Play

Download [insertion-sort.html](insertion-sort.html) using GitHub’s **Download raw file** button, then open it in a browser.

The gold card is the **key** you’re inserting into the sorted cards on the left. Compare it with the white-outlined card. An ace counts as 1, and suits have no effect.

| Key | Action | When to use it |
| --- | --- | --- |
| **S** | Shift right | The white card is higher than the key. |
| **I** | Insert key | The white card is lower than or equal to the key. |
| **N** | New game | Shuffle and start over at any time. |

If the key reaches the left edge, the game inserts it automatically. Switch between **Pseudocode** and **Python** to follow the current step without restarting.

Each shuffle requires at least eight shifts. Finish all six passes without a mistake to earn three stars.
