# Prompt 01: prompt_structure

**Task:** classification - query ,complaint or feedback

## zero shot (before)
```
classify as complaint , query or a feedback
"my order has not arrived"
```

## few shot (after)
```
classify as complaint , query or a feedback
"where is my invoice?" -> query
"grate service , thanks !" -> feedback
"item arrived broken" -> complaint
user -message-to- classify : "my order has not arrived
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT |zero |5  |4  | 3 | 5 |
| ChatGPT | few  | 5 | 5 | 4 | 5  |
| Gemini | zero | 5 |3  | 2 |4  |
| Gemini | few  |  5|  5|  4|4  |
| Claude | zero  |  4|  4| 4 |3  |
| Claude | few | 3 | 3 |4  |4  |
| Copilot | zero  | 4 |4  | 5 |5  |
| Copilot | after | 4 |5  |5  | 5 |

## Failure observed
pmjgkpij
## Change made
hugjlblhlgknhi
## Result after change
Improved / No change / Worse

## Honest conclusion
