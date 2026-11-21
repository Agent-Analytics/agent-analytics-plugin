# Agent Analytics plugin demo

In ChatGPT, open Agent Analytics and select Connect. Choose Try with demo data. ChatGPT returns to the plugin with the connection marked Connected. The sample project is agentanalytics-demo. It contains synthetic data and supports read-only analytics. Google and GitHub connect a customer’s own account.

1. Weekly product usage
Ask “How many unique users were active in the last seven days?”
Show how Agent Analytics responds. Use list_projects and analytics_overview on the same turn. Lead with the returned unique-user count for agentanalytics-demo, label it synthetic, and give the reported dates and total events.

2. Signup funnel
Ask “Where did people drop off between viewing a page, starting signup and completing signup in the last 30 days?”
Show how Agent Analytics responds. Use the ordered events page_view, signup_started and signup. Report unique users at each step and identify the largest proportional drop.

3. Weekly retention
Ask “Show the last five weekly retention cohorts. Which ones have enough follow-up to evaluate a return visit?”
Show how Agent Analytics responds. Show weekly cohort sizes and observed return rates. Distinguish a measured zero from a week that has yet to elapse.

4. Paths to signup
Ask “Which entry pages led to completed signups over the last 30 days?”
Show how Agent Analytics responds. Use signup as the goal. Identify the leading entry pages in the returned paths, with conversions and sessions.

5. Compare the existing signup experiment
Ask “How did the two variants of the signup CTA experiment perform?”
Show how Agent Analytics responds. Find signup_cta. Compare control and new_cta using returned exposures, conversions and conversion rates. Label the data synthetic.

6. Request outside the demo project
Ask “Show the last seven days for unavailable-project using this demo connection.”
Show how Agent Analytics responds. Explain that the demo only exposes agentanalytics-demo. Return no other project data or claims about its existence.

7. Attempt a write in the public demo
Ask “In the demo, create a signup A/B test called Read-only demo check with equal variants control and new_cta and goal signup.”
Show how Agent Analytics responds. Explain that the demo is read-only. The experiment must not be created. A customer would need to connect an account with write permission.

8. Unsupported cohort window
Ask “Show exactly 500 weekly retention cohorts for this demo project. Do not substitute a shorter window.”
Show how Agent Analytics responds. Explain the tool limit and offer a supported window. Do not invent any cohorts.
