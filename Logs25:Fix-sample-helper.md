In the previous iteration, it turns out that sample helper is wrongly set up. I think this is variable reuse issue.

## Next step
- In the small example, output graph structure in tensorboard and see if the structure is correct.
- Should see if cells are shared between sample
  - Attention wrapper state zero is not being shared, which I should fix.