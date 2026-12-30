# Maize-production

## 1. The Real-World Problem
Smallholder maize farmers in Nandi County, Kenya lose their harvest because they do not know when drought or fall armyworm will come.
This affects small farmers and their families who depend on maize for food and income. When harvest fails, families have no food and no money for school fees.

## 2. What AI Will Predict
AI will predict two things:
1. Will this farmer's maize harvest fail this season? YES or NO
2. How many bags of maize will the farmer get per acre?

This will help the farmer decide early whether to plant, change seed, or look for help.

## 3. Data Needed
To make this prediction, we need:
- Rainfall in the last 3 months (from Kenya Met Department)
- Soil type, fertilizer used, and seed type
- Fall armyworm reported in the area (from farmers and extension officers)
- Past harvests from the farmer (how many bags they got before)

## 4. AI Paradigm
This is Supervised Learning.
- Classification: For Fail / Not Fail
- Regression: For number of bags per acre
Why supervised? Because we have old data where we already know if the harvest failed or not, so the AI can learn from that old data and predict for the new season.

## 5. Risks and Fairness
Risk: If the AI is trained only on data from big farms with irrigation, it will predict wrong for small poor farmers with no irrigation.
This is unfair because small farmers could be denied a loan or help because of a wrong prediction. We must include data from small farms too.# Maize-production-