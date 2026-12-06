# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

1. **Define and validate the shop.** The supplied model specifies the finite stock states and legal orders, demand outcomes and probabilities, daily reward, and discount factor. I first need to understand that contract and confirm the supplied checks run, because every route relies on the same shop definition.
2. **Find the best order-up-to rule by simulation.** For each candidate target stock S, simulate the shop and estimate its score; choose the best tested S. This route needs samples, but not the transition table.
3. **Solve the model with value iteration.** Use the transition probabilities and expected rewards to repeatedly apply the Bellman optimality backup until the value vector converges; extract the greedy action for each state. This route needs the model and returns the exact optimal policy for the modeled problem, up to the convergence tolerance.
4. **Learn from sampled days with Q-learning.** Choose legal actions using ε-greedy exploration and update Q(s,a) from each observed reward and next state. The output is a greedy policy learned without using the transition table.
5. **Compare routes and costs under controlled conditions.** Score the sweep policy, value-iteration policy, and learned Q policy with the same exact expected discounted return from starting stock 5. Repeat stochastic routes on the same seeds, and report regret, variability, sample days, backups, and runtime.
6. **Change one shop condition and recommend a route.** Repeat the comparison with the specified fixed delivery fee and across the requested day budgets. Use the observed accuracy, spread, information requirements, and cost to make a conditional recommendation and state its limits.
7. **Package reproducible evidence.** Save the executed notebook outputs and the generated results.json, then complete this explanation and the justification from those outputs.

These boundaries are complete because they cover the path from the shop's rules to a policy, a common measurement, the changed condition, and a reproducible hand-in. The routes do not overlap in how they obtain a policy: the sweep searches a restricted policy family, value iteration uses the model, and Q-learning estimates action values from experience. They do share the shop and scorer, which is necessary for a fair comparison. The reporting/package step consumes results but does not change the policies. Combining the three routes into one undifferentiated “optimization” step would hide the key difference—what information each route needs—and make the comparison hard to interpret.

## 2. Inputs, outputs and data flow

| Part | Inputs | Outputs | Failure or validity check |
|---|---|---|---|
| Shop contract | State/action definitions; transition probabilities P; rewards R; γ; optional order_fixed_cost | A finite Markov decision process and legal-action bounds | Check probability rows and legal action ranges; use the supplied Bellman and Q-learning checks before comparing results. |
| Order-up-to sweep | Shop simulator; candidate integer targets S; starting stock; simulation horizon/seeds | Best tested S and its policy; estimated training return | Reject targets outside the capacity/action bounds; compare policies later with the exact scorer, not only noisy training returns. |
| Value iteration | P and expected rewards R; γ; initial V; tolerance and iteration limit | Value vector V, greedy policy, iteration/convergence information | Stop at the tolerance; if the iteration limit is reached without convergence, report that and do not label the result optimal. Check selected actions are legal. |
| Q-learning | Simulator; legal state/action bounds; α schedule; ε; episode/day budget; seed | Q table, greedy policy, learning/return summaries | Keep actions legal; use the update's observed transition and continuing-task bootstrap; test choice and update functions and repeat across seeds. |
| Common evaluation | Each route's policy; P/R; γ; starting stock 5 | Exact discounted score and regret relative to value iteration | Apply the same score_policy to all policies. Verify score ≤ optimum within numerical tolerance and regret is nonnegative up to rounding. |
| Changed-condition/budget study | Baseline setup; fixed fee K; requested budgets and shared seeds | Scores/regrets, spread, days, backups, elapsed time for each setting | Record K, seeds and actual days beside every result; do not infer a trend from a single seed or compare different budgets as if equal-cost. |
| Reporting | Notebook outputs, checks, run settings and results.json | Written comparison and reproducible submitted artifacts | Every reported number must match a notebook output; retain outputs and ensure the JSON reflects the final run. |

The flow is: **shop contract → route-specific policy → common exact scorer → baseline and changed-condition tables → recommendation and saved artifacts**. P and R go to value iteration and exact evaluation; the simulator goes to the sweep and Q-learning; all three policies go to the same evaluator. The evaluator's optimum supplies the reference for regret. The report takes its numbers and run conditions from the printed tables and results.json.

## 3. Constraints, assumptions and the reason for the split

- The baseline comparison must keep the shop, γ, starting stock, exact scoring rule, and seed set fixed. The sweep and Q-learning consume simulated days; value iteration consumes the model and therefore uses no sampled shop days. Their information and computational costs must be reported separately.
- The shop is finite-state and its transition table and expected rewards are correct and stationary. Demand is drawn according to the supplied distribution. The fixed fee is charged exactly on days with a positive order. The discount factor is the same across routes.
- The simulator and model describe the same process. If they disagree, exact evaluation may rank policies under a different shop from the one sampled by the learning routes.
- The sweep only searches order-up-to policies, so it can miss a better state-dependent policy. Value iteration is optimal only for the supplied model, legal actions, reward definition, and convergence tolerance. Q-learning's finite-sample result depends on its exploration, step-size schedule, seeds, and budget; passing unit checks does not prove convergence in every setting.
- I keep policy generation separate from evaluation so that each route can use its appropriate information while all policies are judged on one noise-free score. I keep the fee experiment separate from the baseline so the effect of changing one condition is interpretable, and the budget experiment separate so that accuracy can be weighed against sample cost.
- I considered using simulation returns as the score for every route. I rejected that split because it would add evaluation noise and make small differences hard to distinguish; the provided model supports the same exact expected-return calculation for all policies.
- The most consequential assumption is that the supplied transition model and simulator agree. If this is false, value iteration may be exactly optimal for the wrong shop, while the sampled routes experience another process; the measured ranking would then not support a real recommendation.
