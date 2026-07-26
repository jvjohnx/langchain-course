# Prompt engineering
## Zero shot prompting
Prompt does not contain explicit instructons or examples.  It relies on model's knowledge

## One/Few shot prompting
Prompt has a one/few examples.

## Chain of thought/COT
Breaking down of a problem into intermediate reasoning steps


Prompt:Question: ``` I bought 4 pens and each cost $2. How much did I spend?
"Answer: "First, you bought 4 pens. Next, you multiply the number of pens by the cost of each pen: 4 x 2 = 8. You spent $8.
"Question: "I bought 3 notebooks and each cost $5. How much did I spend?```

In the above prompt, it has an example in "Answer", so this is One Shot COT prompt

in one-shot COT, there will no example and usually has "let's think step by step"

## ReAct
Usually done programatically.  AI will reason, use tool, and uses the output of the tool.  
