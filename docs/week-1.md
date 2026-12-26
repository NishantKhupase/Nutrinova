Individual Submission:
1.Nishant Khupase
# Real-World Problem Discovery & Literature Context

## Core Problem Identified
- Modern food delivery platforms prioritize dish popularity, high ratings, and fast delivery over individual nutritional suitability and medical safety.
- Users with calorie targets, food allergies, or chronic conditions (e.g., diabetes, hypertension) lack reliable tools to filter menus by real health impact.
- Conversely, academic nutrition models rarely connect recommendations to practical restaurant selection, pricing, and food delivery workflows.

## Supporting Research Papers
- **Paper 1:** *A unified approach to designing sequence-based personalized food recommendation systems: tackling dynamic user behaviors* (Zhang et al., 2023)
  Link: https://doi.org/10.1007/s13042-023-01808-7
  Summary: Uses LSTM and collaborative filtering to track shifting short-term cravings and long-term dietary habits over time.
- **Paper 2:** *Healthy Food Recommendation Using a Time-Aware Community Detection Approach and Reliability Measurement* (Ahmadian et al., 2022)
  Link: https://doi.org/10.1007/s44196-022-00168-4
  Summary: Combines time-aware community detection with reliability scoring so recommendations stay nutritionally healthy rather than purely popularity-driven.

## Key Takeaway
- Bridging dynamic user behavior tracking with reliability-weighted health scoring solves the core real-world gap in everyday food ordering.


2.Parth Bhagat
# Project Idea Brainstorming & Final Selection

## Three Brainstormed Project Ideas
1. **Generic Restaurant Rating Aggregator**
   - Compares local restaurants strictly on price, average star rating, and estimated delivery time.
   - *Drawback:* Offers no personalization, allergy safety, or nutritional guidance.
2. **Static Diet Chart Generator**
   - Creates fixed weekly meal charts based on basic BMI inputs without adapting to user tastes.
   - *Drawback:* Ignores evolving cravings and provides no restaurant ordering or delivery integration.
3. **Nutrinova: AI-Based Personalized & Health-Aware Food Recommendation and Delivery System (Selected)**
   - Unifies taste personalization, nutritional scoring, hard allergy filtering, explainable AI reasons, and ordering/delivery workflows.

## Supporting Research Papers
- **Paper 3:** *"Tell Me Why": using natural language justifications in a recipe recommender system to support healthier food choices* (Starke et al., 2024)
  Link: https://doi.org/10.1007/s11257-023-09377-8
  Summary: Demonstrates that plain-language explanations nudge users toward healthier meal choices.
- **Paper 4:** *A healthy and reliable rating profile expansion approach to address data sparsity in food recommendation systems* (Ahmadian et al., 2025)
  Link: https://doi.org/10.1007/s10115-024-02331-z
  Summary: Uses healthy virtual ratings to solve cold-start and data sparsity for new users.

## Final Decision
- After review with the project guide, **Nutrinova** was selected as the most practical, impactful, and technically balanced capstone project.\


3.Kunal Tayskar
# Problem Description & Project Goals

## Short Problem Description
Current food delivery platforms focus heavily on dish popularity and past ratings while overlooking individual nutritional requirements, calorie limits, and food allergies. At the same time, existing health-aware recommendation studies rarely extend into real-world restaurant selection and ordering. Nutrinova addresses this gap by combining user taste preferences, nutritional analysis, health constraints, and explainable AI inside a unified food recommendation and delivery prototype.

## Clear Project Goals
1. **Personalized Preference Modeling:** Deliver meal suggestions aligned with individual tastes, cuisines, and past interaction history.
2. **Health-Aware & Allergy-Safe Filtering:** Enforce dietary restrictions and allergies as hard filters while ranking dishes by nutritional suitability.
3. **Hybrid Scoring Engine:** Balance preference match, health score, nutritional value, and community rating through a unified weighted formula.
4. **Explainable Recommendations:** Provide simple, natural-language justifications answering *"why this food?"* for every suggested item.
5. **Integrated Delivery Workflow:** Connect top recommendations directly with restaurant pricing, availability, order placement, and delivery tracking.

## Supporting Research Papers
- **Paper 5:** *Suggestion and invention of recipes using bi-directional LSTMs-based frameworks* (Gona & Marellapudi, 2021)
  Link: https://doi.org/10.1007/s42452-021-04548-x
  Summary: Shows how deep sequence models jointly handle taste attributes and calorie-related health constraints.
- **Paper 6:** *Towards interactive explanation-based nutrition virtual coaching systems* (Buzcu et al., 2024)
  Link: https://doi.org/10.1007/s10458-023-09634-5
  Summary: Validates ontology-driven, explainable nutrition coaching with strong user preference over traditional recommenders.


4. Om Vaidya 
# Target Users, System Scope & Limitations

## Target Users
- **Health-Conscious Diners:** Everyday users seeking balanced meals that still match their flavor preferences.
- **Students & Working Professionals:** Busy individuals ordering food frequently who need quick, budget- and calorie-aware options.
- **Users with Dietary Restrictions:** People managing vegetarian/vegan diets, food allergies, or specific fitness and macro goals.

## What the Project Will Do
- Collect user profiles (age, height, weight, goals, allergies, preferences) and match them against a structured food and nutrition database.
- Generate ranked, allergy-safe meal recommendations with clear nutritional breakdowns and human-readable explanations.
- Link chosen meals to simulated or integrated restaurant selection, cart checkout, and order tracking.

## Project Limitations
- Serves strictly as an informational project prototype—not for clinical medical diagnosis, prescription, or treatment.
- Recommendation quality depends directly on the completeness and accuracy of available food and nutritional datasets.
- Live third-party restaurant inventory and real-time courier APIs remain future scope beyond the core prototype.

## Supporting Research Papers
- **Paper 7:** *MOPI-HFRS: A Multi-objective Personalized Health-aware Food Recommendation System with LLM-enhanced Interpretation* (Zhang et al., 2025)
  Link: https://arxiv.org/html/2412.08847v1
  Summary: Balances preference, personalized healthiness, and diversity while cutting hallucinations in LLM explanations.
- **Paper 8:** *AI nutrition recommendation using a deep generative model and ChatGPT* (Papastratis et al., 2024)
  Link: https://doi.org/10.1038/s41598-024-65438-x
  Summary: Combines VAE-GRU modeling with portion optimization and EFSA/WHO alignment for accurate meal planning.


## Group Report Submission:
## 1. Real-World Problem Identified
Modern food delivery applications make it easy to browse menus and place orders, but they rank dishes almost entirely by popularity, past orders, price, and ratings. As a result, individual nutritional targets, calorie limits, and food allergies are largely overlooked. On the other hand, most health-aware food recommendation research focuses only on suggesting recipes or diet charts without connecting those recommendations to real-world restaurant selection, ordering, and delivery.

## 2. Brainstormed Project Ideas & Selection Decision
After identifying the real-world gap, the team brainstormed three project ideas and discussed them with guide **Ku. S. S. Patil**:

- **Nutrinova (Selected):** An AI-based personalized, health-aware food recommendation and delivery system that integrates taste preferences, nutritional scoring, hard allergy filtering, explainable AI, and restaurant/delivery workflows.
- **Restaurant Price Comparator:** A web aggregator comparing dish prices and delivery times across platforms without any nutritional or health-aware scoring.
- **Static Meal Planner:** A fixed diet-chart generator based on simple rules, lacking dynamic user preference learning or ordering integration.

**Final Selection:** **Nutrinova** was chosen as the most practical and impactful solution because it bridges both personalization and health-aware nutrition inside a single end-to-end food delivery prototype.

## 3. Short Problem Description (3–4 Lines)
Traditional food delivery applications prioritize dish popularity, past orders, and ratings while overlooking individual nutritional goals, calorie limits, and food allergies. Conversely, many health-aware recommendation prototypes stop at suggesting recipes without integrating restaurant selection, ordering, or delivery. Therefore, there is a need for an AI-driven system that unifies personal taste preferences, nutritional suitability, hard allergy filtering, and explainable reasoning inside a single end-to-end food delivery workflow.

## 4. Project Goals & Objectives
1. **Personalized Preference Learning:** Recommend dishes tailored to each user's taste profile, past orders, and evolving habits using hybrid filtering.
2. **Health-Aware Scoring & Filtering:** Enforce hard filters for allergies and dietary restrictions while scoring meals on calories and macronutrients.
3. **Explainable Recommendations:** Provide clear, natural-language reasons (*"Why this food?"*) explaining why each suggested dish fits the user.
4. **End-to-End Ordering Integration:** Connect ranked recommendations directly to restaurant selection, pricing, ordering, and simulated/integrated delivery tracking.
5. **Measurable Evaluation:** Validate recommendation quality and safety using Precision@K, Recall@K, NDCG@K, and allergy-violation rate.

## 5. Target Users, System Scope & Limitations

### Who Will Use the Project
- **Health-Conscious Consumers:** Users tracking daily calories, protein, or balanced nutrition.
- **College Students & Working Professionals:** Busy diners needing quick, affordable, healthy meal orders.
- **Users with Dietary Restrictions:** Individuals managing food allergies, vegetarian/vegan diets, or sodium/sugar limits.

### What the Project Will Do
- Collect user profiles (age, height, weight, goals, allergies, dietary rules, taste preferences, and past orders) and apply hybrid scoring: `Final Score = w1(Preference Score) + w2(Health Score) + w3(Nutrition Score) + w4(Rating Score)`, where `w1 + w2 + w3 + w4 = 1`.
- Display ranked food recommendations alongside simple natural-language explanations and nutritional breakdowns.
- Support restaurant selection, cart checkout, order placement, and delivery status tracking.

### Limitations
- **Not Medical Advice:** Provides informational dietary guidance only; not intended for medical diagnosis or treatment.
- **Dataset Dependency:** Recommendation accuracy depends on complete, accurate nutritional and allergen metadata.
- **Cold-Start Sensitivity:** Initial suggestions for brand-new users remain limited until sufficient feedback or order history is recorded.

## 6. Team Work Partition
- **Nishant Khupase** — Problem Identification & Project Brainstorming — Literature Reviewed: Papers 1 & 2
- **Parth Bhagat** — Problem Statement & Explainability Research — Literature Reviewed: Papers 3 & 4
- **Kunal Tayskar** — Project Goals & Interactive Coaching Research — Literature Reviewed: Papers 5 & 6
- **Om Vaidya** — Target Users, Scope, Limitations & AI Benchmarks — Literature Reviewed: Papers 7 & 8

## 7. Literature Review References
1. J. Zhang et al. (2023), *"A unified approach to designing sequence-based personalized food recommendation systems: tackling dynamic user behaviors,"* *Int. J. Mach. Learn. Cybern.*, 14(9), pp. 2903–2912. https://doi.org/10.1007/s13042-023-01808-7
2. S. Ahmadian et al. (2022), *"Healthy Food Recommendation Using a Time-Aware Community Detection Approach and Reliability Measurement,"* *Int. J. Comput. Intell. Syst.*, 15:105. https://doi.org/10.1007/s44196-022-00168-4
3. A. D. Starke et al. (2024), *"Tell Me Why: Using Natural Language Justifications in a Recipe Recommender System to Support Healthier Food Choices,"* *User Model. User-Adap. Inter.*, 34, pp. 407–440. https://doi.org/10.1007/s11257-023-09377-8
4. S. Ahmadian et al. (2025), *"A healthy and reliable rating profile expansion approach to address data sparsity in food recommendation systems,"* *Knowl. Inf. Syst.* https://doi.org/10.1007/s10115-024-02331-z
5. S. N. R. Gona & H. Marellapudi (2021), *"Suggestion and invention of recipes using bi-directional LSTMs-based frameworks,"* *SN Appl. Sci.*, 3:553. https://doi.org/10.1007/s42452-021-04548-x
6. B. Buzcu et al. (2024), *"Towards interactive explanation-based nutrition virtual coaching systems,"* *Auton. Agents Multi-Agent Syst.*, 38:5. https://doi.org/10.1007/s10458-023-09634-5
7. Z. Zhang et al. (2025), *"MOPI-HFRS: A Multi-objective Personalized Health-aware Food Recommendation System with LLM-enhanced Interpretation,"* *Proc. KDD '25*. https://arxiv.org/html/2412.08847v1
8. I. Papastratis et al. (2024), *"AI nutrition recommendation using a deep generative model and ChatGPT,"* *Sci. Rep.*, 14:14620. https://doi.org/10.1038/s41598-024-65438-x
