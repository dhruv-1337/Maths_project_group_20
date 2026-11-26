POLLMATH - COMPLETE PROJECT (ASSIGNMENT VERSION)
================================================

This version preserves the original PollMath website theme and adds an
Assignment Lab for the requirements in the supplied Project 20 brief.

FILES
-----
PollMath_Complete.py
    Main Flask website. The SQLite population database is created
    automatically the first time the application starts.

HOW TO RUN
----------
1. Install Python 3.10 or newer.
2. Open Command Prompt / Terminal in the folder containing this file.
3. Install dependencies:

       pip install flask numpy scipy

4. Start the website:

       python PollMath_Complete.py

5. Open this address in your browser:

       http://127.0.0.1:5000

NEW ASSIGNMENT LAB
------------------
Use the new "Assignment Lab" link in the top navigation.

It includes:
- A fixed simulated population with known preferences.
- 10,000 repeated polls and 95% confidence-interval coverage.
- A random-sample versus phone-owner-only bias experiment.
- A weighted average poll aggregator.
- A Central Limit Theorem sampling-distribution experiment.
- SQLite population and sample_records tables.
- SQL random sampling and proportional stratified sampling.
- Reservoir sampling (Algorithm R).

DATABASE
--------
On first run, the application creates:
    pollmath_assignment.db

It contains:
    population      The simulated population.
    sample_records  A log of records selected by sampling experiments.

The existing responses.csv file continues to store live responses.

PUBLIC SURVEY DATA
------------------
The original Vote and data page still supports CSV import. For a real
survey example, use a legitimate public survey dataset and map its fields
to the accepted columns:
    party, area, age, news_hours, interest

No real public survey data is fabricated or bundled with this project.
The parties in the simulator remain fictional.

IMPORTANT
---------
This is an educational demonstration, not a real election forecast.
The phone-owner-only sample is deliberately biased to demonstrate how
a large sample can still be misleading when the sampling method is biased.
