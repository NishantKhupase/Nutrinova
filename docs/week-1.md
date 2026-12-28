## Individual Submission
# 1.Nishant Khupase
# M1 – Real-World Problem & Project Selection
## Real-World Problem Identified
- Most food delivery platforms rank dishes strictly by popularity, ratings, price, and past orders.
- Individual nutritional targets, calorie limits, and food allergies are largely overlooked.
- Existing health-aware tools rarely connect personalized meal suggestions directly to ordering and delivery.
- Users lack a unified system that balances everyday taste preferences with dietary safety.
## 3 Brainstormed Project Ideas
1. **Nutrinova (Selected):** AI-based personalized, health-aware food recommendation and delivery system.
2. **Restaurant Price Comparator:** Web aggregator comparing dish prices and delivery times without health scoring.
3. **Static Meal Planner:** Fixed diet-chart generator lacking dynamic preference learning or ordering integration.
## Idea Evaluation & Selection
- All three ideas were evaluated for real-world usefulness, technical feasibility, and capstone scope.
- **Idea 2** lacked AI personalization and health impact for users with dietary needs.
- **Idea 3** offered no dynamic preference learning, adaptability, or restaurant delivery workflow.
- **Idea 1 (Nutrinova)** solved both personalization and nutritional gaps within one practical platform.
## Final Decision
- After discussing all three ideas with project guide **Ku. S. S. Patil**, **Nutrinova** was finalized.
- Selected as the most practical, impactful, and end-to-end solution for the project timeline.
- Moves forward into problem definition, system design, and prototype planning.


# 2.Parth Bhagat
# M1 – Problem Description
## Short Problem Description (3–4 Lines)
Traditional food delivery applications prioritize dish popularity, past orders, and ratings while overlooking individual nutritional goals, calorie limits, and food allergies. Conversely, many health-aware recommendation tools stop at suggesting recipes without integrating restaurant selection, ordering, or delivery. Therefore, there is a need for an AI-driven system that unifies personal taste preferences, nutritional suitability, hard allergy filtering, and explainable reasoning inside a single end-to-end food delivery workflow.
## Core Challenges Identified
- **Taste vs. Health Trade-Off:** Popular, highly rated dishes frequently conflict with calorie or nutrition goals.
- **Allergy & Dietary Safety:** Soft suggestions are unsafe; strict dietary rules and allergens need hard filtering.
- **Cold-Start & Sparse Data:** New users lack enough past orders for reliable personalized recommendations.
- **Lack of Transparency:** Users hesitate to pick healthier dishes without clear reasons behind suggestions.
- **Disconnected Workflow:** Existing nutrition apps rarely link meal advice directly to real restaurant ordering.
## Why This Problem Matters
- Helps everyday diners make safer, healthier choices without sacrificing convenience or taste.
- Reduces the risk of accidentally ordering meals containing restricted ingredients or excess calories.
- Bridges the practical gap between AI-driven nutrition awareness and online food delivery.


# 3.Om Vaidya
# M1 – Target Users, System Scope & Limitations
## Who Will Use the Project
- **Health-Conscious Consumers:** Users actively tracking daily calories, protein intake, or balanced nutrition.
- **College Students & Working Professionals:** Busy diners needing quick, affordable, and healthier meal orders.
- **Users with Dietary Restrictions:** Individuals managing food allergies, vegan/vegetarian diets, or sugar/sodium limits.
## What the Project Will Do (System Scope)
- Collect user profiles including goals, allergies, dietary rules, taste preferences, and past orders.
- Apply hard filtering for allergens and dietary constraints before hybrid preference and health ranking.
- Display ranked dishes alongside simple natural-language explanations and nutritional breakdowns.
- Support restaurant selection, cart checkout, order placement, and simulated/integrated delivery tracking.
## Limitations & Boundaries
- **Not Medical Advice:** Provides informational dietary guidance only; not for medical diagnosis or treatment.
- **Dataset Dependency:** Recommendation accuracy depends on complete, accurate nutrition and allergen data.
- **Cold-Start Sensitivity:** Initial suggestions for brand-new users stay limited until feedback is recorded.
- **Delivery Simulation:** Live third-party restaurant/delivery APIs are treated as future scope.
- **Scope Boundary:** Focuses on a practical capstone prototype rather than clinical nutrition management.


# 4.Kunal Tayskar
# M1 – Project Goals & Objectives
## 5 Clear Goals for Nutrinova
1. **Personalized Preference Learning:** Recommend dishes tailored to user taste profiles, past orders, and habits.
2. **Health-Aware Scoring & Filtering:** Enforce hard allergy/diet filters while scoring calories and macronutrients.
3. **Explainable Recommendations:** Provide clear, simple reasons (*"Why this food?"*) for each suggested dish.
4. **End-to-End Ordering Integration:** Connect ranked suggestions to restaurant selection, pricing, and delivery tracking.
5. **Measurable Evaluation:** Validate quality and safety via Precision@K, Recall@K, NDCG@K, and allergy-violation rate.
## Hybrid Scoring Direction
- Candidate dishes are evaluated using a balanced weighted formula combining taste and nutrition:
  `Final Score = w1(Preference Score) + w2(Health Score) + w3(Nutrition Score) + w4(Rating Score)`
- Weights sum to 1 (`w1 + w2 + w3 + w4 = 1`) and will be tuned during testing.
- Hard constraints (allergies, vegan/vegetarian rules) are applied strictly before final ranking.
## Expected Outcome
- Deliver a unified prototype balancing enjoyment, nutritional compliance, and ordering convenience.
- Zero-tolerance filtering for explicitly declared allergens and restricted ingredients.
- Clear, trustworthy recommendations that help users make informed daily food choices.


## Group-Report Submission
## 1. Real-World Problem Identified
Modern food delivery applications make it convenient to browse restaurants and place orders, yet their ranking systems rely almost entirely on popularity, ratings, price, and previous orders. As a result, individual nutritional targets, daily calorie limits, specific macronutrient needs, and food allergies are largely overlooked. At the same time, many health-aware meal planning tools stop at generating generic diet charts or recipe lists without connecting those suggestions to real-world restaurant selection, ordering, and delivery. Users therefore lack a single practical platform that helps them order food matching both their taste preferences and their dietary safety requirements.

## 2. Brainstormed Project Ideas & Selection Decision
After analyzing everyday challenges in food ordering and nutrition, the team brainstormed three project ideas and evaluated them based on real-world usefulness, technical feasibility, and scope within the capstone timeline:

1. **Nutrinova (Selected):** An AI-based personalized, health-aware food recommendation and delivery system that combines user taste preferences, nutritional scoring, hard allergy filtering, explainable recommendations, and an end-to-end restaurant ordering and delivery workflow.
2. **Restaurant Price Comparator:** A web aggregator that compares dish prices and delivery times across platforms, but lacks AI personalization, dietary filtering, and nutritional health impact.
3. **Static Meal Planner:** A rule-based diet-chart generator offering fixed daily meal plans, but lacking dynamic user preference learning, adaptability, and restaurant ordering integration.

**Final Selection Decision:** After discussing all three ideas with project guide **Ku. S. S. Patil**, the team finalized **Nutrinova** as the most practical and impactful solution because it bridges personalization, nutritional awareness, and ordering convenience in a single prototype.

## 3. Short Problem Description (3–4 Lines)
Traditional food delivery applications prioritize dish popularity, past orders, and ratings while overlooking individual nutritional goals, calorie limits, and food allergies. Conversely, many health-aware recommendation tools stop at suggesting recipes without integrating restaurant selection, ordering, or delivery. Therefore, there is a need for an AI-driven system that unifies personal taste preferences, nutritional suitability, hard allergy filtering, and explainable reasoning inside a single end-to-end food delivery workflow.

## 4. Project Goals & Objectives
1. **Personalized Preference Learning:** Recommend dishes tailored to each user's taste profile, past orders, and evolving eating habits using a hybrid filtering approach.
2. **Health-Aware Scoring & Hard Filtering:** Strictly enforce hard filters for food allergies and dietary restrictions (such as vegetarian, vegan, or gluten-free) before ranking dishes on calories and macronutrients.
3. **Explainable Recommendations:** Provide clear, plain-language reasons (*"Why this food?"*) explaining why each suggested dish matches the user's preferences and nutritional targets.
4. **End-to-End Ordering Integration:** Connect ranked recommendations directly to restaurant selection, pricing, cart checkout, order placement, and simulated/integrated delivery status tracking.
5. **Measurable Evaluation:** Validate recommendation quality and safety using standard metrics including Precision@K, Recall@K, NDCG@K, and allergy-violation rate.

### Conceptual Hybrid Scoring Formula
Candidate meals that pass hard allergy and dietary filtering are ranked using a weighted scoring model:
`Final Score = w1(Preference Score) + w2(Health Score) + w3(Nutrition Score) + w4(Rating Score)`
where `w1 + w2 + w3 + w4 = 1`, with weights tuned experimentally to balance user enjoyment with nutritional suitability.

## 5. Target Users, System Scope & Limitations

### Who Will Use the Project
- **Health-Conscious Consumers:** Individuals actively tracking daily calories, protein intake, sugar/sodium limits, or balanced nutrition.
- **College Students & Working Professionals:** Busy diners looking for quick, affordable, and healthier meal options when ordering online.
- **Users with Dietary Restrictions:** People managing food allergies, intolerances, or specific dietary preferences (vegetarian, vegan, low-carb, etc.).

### What the Project Will Do (System Scope)
- **User Profile Intake:** Collect age, height, weight, health goals, allergies, dietary rules, taste preferences, and past order history.
- **Hard Filtering & Hybrid Ranking:** Filter out unsafe allergens and restricted ingredients, then rank remaining dishes using preference, health, nutrition, and rating scores.
- **Explainable Output:** Display recommended meals alongside simple explanations and clear nutritional breakdowns (calories, protein, carbs, fats, etc.).
- **Ordering & Delivery Workflow:** Allow users to choose a restaurant, add items to cart, place an order, and view simulated or integrated delivery tracking.

### Limitations & Boundaries
- **Not Medical Advice:** Provides informational dietary guidance only; it is not intended for medical diagnosis, clinical nutrition therapy, or treatment.
- **Dataset Dependency:** Recommendation accuracy and safety depend on the completeness and accuracy of the underlying food, nutrition, and allergen dataset.
- **Cold-Start Sensitivity:** Initial suggestions for brand-new users may be less personalized until sufficient profile details or interaction history are recorded.
- **Delivery Simulation:** Live integration with external third-party restaurant and delivery APIs is treated as future scope unless implemented during development.

## 6. Team Work Partition
- **Nishant Khupase:** Real-world problem identification, 3 brainstormed project ideas, idea evaluation, and final selection with guide.
- **Parth Bhagat:** Short 3–4 line problem description, core challenges identified, and why the problem matters.
- **Kunal Tayskar:** 5 clear project goals, conceptual hybrid scoring direction, and expected outcomes.
- **Om Vaidya:** Target user segments, system scope, limitations, and project boundaries.
