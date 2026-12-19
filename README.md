# Pizza Command Centre

**Work in progress** · [Try the live timing example](https://yuvrajriyar.vercel.app/projects/pizza-command-centre)

I started with a problem in my kitchen. If I finish mixing late, the recipe on paper still tells me to shape the dough at the original time. I wanted a plan that moved with me.

[![Public case study preview](preview.png)](https://yuvrajriyar.vercel.app/projects/pizza-command-centre)

## A 30-minute delay

| Step | Planned | After logging the actual start |
|---|---|---|
| Start cold bulk | Thursday 18:00 | Thursday 18:30 |
| Divide and shape after 19 hours | Friday 13:00 | Friday 13:30 |

The plan preserves the rest rather than quietly cutting it short. A timer measures elapsed time. It cannot tell you whether the dough is mature.

## Inside the prototype

```mermaid
flowchart LR
  A[Menu and serving time] --> B[Dough formula]
  B --> C[Shopping list]
  B --> D[Bake schedule]
  D --> E[Cook mode]
  E --> F[Bake journal]
  E -->|Actual times| D
```

- **Plan:** Edit individual pizzas, scale ingredients, subtract pantry stock and estimate costs.
- **Make:** Split flour and water between the preferment and final mix without counting either twice.
- **Learn:** Record notes, photographs and ratings. Compare batches while changing one variable at a time.

## Check the arithmetic

Five 270 g dough balls require 1,350 g of dough. Here is a standalone JavaScript check for a simplified formula with 65% water, 2.8% salt and 0.1% yeast, all relative to flour weight.

```js
const target = 5 * 270;
const flour = target / (1 + 0.65 + 0.028 + 0.001);
console.log(flour.toFixed(1)); // 804.1 g
```

This is a mass balance example, not a yeast recommendation. Next I want to compare handling and gas retention across repeated bakes.

**TypeScript · JavaScript · Browser storage**  
This showcase documents a private prototype. The public demo illustrates timing only. Photo diagnosis and calibrated fermentation predictions are future work.
