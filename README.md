<img src="animations/banner.svg" alt="A contribution grid spells Vansh over a pink, purple and yellow sunset, then turns into a candlestick chart" width="100%">

<p align="center">
  <a href="https://www.linkedin.com/in/itsvchauhan"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://devpost.com/vanshc-ca"><img src="https://img.shields.io/badge/Devpost-003E54?style=for-the-badge" alt="Devpost"></a>
  <a href="https://github.com/itsvchauhan"><img src="https://img.shields.io/badge/GitHub-24292F?style=for-the-badge" alt="GitHub"></a>
</p>

## About Me

Hi, my name's Vansh and I'm majoring in computer science and finance at the University of Waterloo. I like building things where the two meet. So far that's included Tandem, a cheaper way to send money abroad (top 8 of 60 teams), a robo-advisor that builds investment portfolios, and flight search algorithms during my internship at Rove Miles.

Currently seeking a spring/summer 2027 co-op in software, quant or fintech.

## Projects

<p align="center">
  <a href="https://github.com/itsvchauhan/tandem"><img src="animations/tandem.svg" alt="Coins travel from both countries and meet in the middle. 60 is paid locally on each side and only 40 crosses the border as USDC." width="48%" align="top"></a>
  &nbsp;
  <a href="https://github.com/itsvchauhan/Stock-Portfolio-Generator"><img src="animations/two-portfolios.svg" alt="Growth returned 149.4% against 86.5% for the S&P 500. Low risk had daily swings of 0.65% against 0.99%." width="48%" align="top"></a>
</p>
<p align="center">
  <a href="https://github.com/itsvchauhan/sp500-death-cross-strategy"><img src="animations/death-cross.svg" alt="A chart of the 1962 bear market, the strategy's best trade: it sold after the 50-day average fell below the 200-day, and bought back 19.5% lower" width="48%" align="top"></a>
  &nbsp;
  <a href="https://github.com/itsvchauhan/Rove-Miles-Optimizer"><img src="animations/rove-routes.svg" alt="A map checks flights from New York to nearby airports, then further out, picks the best route in gold, and a plane flies it to Los Angeles" width="48%" align="top"></a>
</p>

Click a banner to see the code, or a name below to read more.

<details>
<summary><h3>Tandem · cheaper cross-border transfers</h3></summary>
<br>

<a href="https://github.com/itsvchauhan/tandem"><img src="animations/tandem.svg" alt="Coins travel from both countries and meet in the middle. 60 is paid locally on each side and only 40 crosses the border as USDC." width="100%"></a>

Sending money abroad costs the most when cash gets converted at each end. Tandem matches people sending in opposite directions, pays the matched part locally, and sends only the rest across the border on Stellar.

- **My part:** wrote the Python algorithms that match transfers between two and three countries, designed the Soroban contract, and connected the React front end to the SQL database
- **Built with:** React, Python, FastAPI, SQLite and a Rust smart contract
- **Tested with:** 579 Python tests, plus 11 for the contract
- **Top 8 of 60 teams**, Waterloo Velocity Blockchain Innovation Challenge

[Try it live](https://tandem-c0xe.onrender.com/) · [Watch the demo](https://www.youtube.com/watch?v=CfVpqylcWQw) · [Read the full README](https://github.com/itsvchauhan/tandem#readme)

</details>

<details>
<summary><h3>Stock Portfolio Generator · a robo-advisor that builds two portfolios</h3></summary>
<br>

<a href="https://github.com/itsvchauhan/Stock-Portfolio-Generator"><img src="animations/two-portfolios.svg" alt="Growth returned 149.4% against 86.5% for the S&P 500. Low risk had daily swings of 0.65% against 0.99%." width="100%"></a>

Give it a list of stocks and it picks the best ones, sets the weights and builds two portfolios: Portfolio A for growth and Portfolio B for low risk.

- **Portfolio A, growth:** 149.4% over a three-year backtest (35.6% a year), against 86.5% for the S&P 500
- **Portfolio B, low risk:** 0.65% daily volatility, against 0.99% for the S&P 500
- **My part:** designed the 6-factor growth score and 4-factor risk score, and wrote the algorithms that pick stocks, weight them and work out fees
- **Built with:** Python, pandas and NumPy, in a team of three

Backtests use the same three years the stocks were chosen from, so they don't predict future returns.

[Read the full README](https://github.com/itsvchauhan/Stock-Portfolio-Generator#readme)

</details>

<details>
<summary><h3>S&P 500 Death Cross Trading Strategy</h3></summary>
<br>

<a href="https://github.com/itsvchauhan/sp500-death-cross-strategy"><img src="animations/death-cross.svg" alt="A chart of the 1962 bear market, the strategy's best trade: it sold after the 50-day average fell below the 200-day, and bought back 19.5% lower" width="100%"></a>

Can you sell the S&P 500 at the start of a downturn and buy it back at the bottom? I tested this on 99 years of prices. My strategy sells at a **death cross**, when the 50-day average falls below the 200-day, then buys back on the day my model predicts the bottom, or when the 50-day average rises back above the 200-day, if that comes first.

- **Result:** 7.7% a year from 1947 to 2026, against 6.9% for trading only at the crosses and 8.0% for buy-and-hold
- **How I built it:** compared four models that predict the bottom, fitted to 50 death crosses since 1929, and used the one with the smallest average miss
- **How I tested it:** a 79-year backtest that counts trading costs and only uses data available at the time
- **What I learned:** beating a simpler strategy isn't enough, because buy-and-hold still came out ahead
- **Built with:** Python, pandas, NumPy, Matplotlib and Jupyter, after a first version in Excel and Desmos

[Read the full README](https://github.com/itsvchauhan/sp500-death-cross-strategy#readme) · [Open the notebook](https://github.com/itsvchauhan/sp500-death-cross-strategy/blob/main/bear_market_analysis.ipynb)

</details>

<details>
<summary><h3>Rove Miles Optimizer · cheaper ways to fly</h3></summary>
<br>

<a href="https://github.com/itsvchauhan/Rove-Miles-Optimizer"><img src="animations/rove-routes.svg" alt="A map checks flights from New York to nearby airports, then further out, picks the best route in gold, and a plane flies it to Los Angeles" width="100%"></a>

Built around two ways to fly for less: **synthetic routing** (two tickets that cost less than one) and **hidden city** (a cheaper, longer flight you leave at the stop). It then ranks your options by what each airline mile is worth.

- **My part:** helped write the search and optimization algorithms for synthetic routing and hidden city, helped design the SQL database and wrote the code that talks to it, worked on the booking dashboard, and pitched the project to Rove's President
- **Built with:** Python, Streamlit and SQLite, for the HUVTSP Rove internship

[Read the full README](https://github.com/itsvchauhan/Rove-Miles-Optimizer#readme)

</details>


## Tech Stack

<img src="animations/skills.svg" alt="A stock ticker of my skills" width="100%">

| Category | Technologies |
| --- | --- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-E76F00?style=for-the-badge&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![C](https://img.shields.io/badge/C-5C6BC0?style=for-the-badge&logo=c&logoColor=white) ![C#](https://img.shields.io/badge/C%23-68217A?style=for-the-badge) ![SQL](https://img.shields.io/badge/SQL-0F80CC?style=for-the-badge) ![Rust](https://img.shields.io/badge/Rust-8A4B2A?style=for-the-badge&logo=rust&logoColor=white) |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0B7FB0?style=for-the-badge&logo=tailwindcss&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=for-the-badge&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-3B3B3B?style=for-the-badge&logo=flask&logoColor=white) |
| **Cloud & Databases** | ![SQLite](https://img.shields.io/badge/SQLite-0F5A8A?style=for-the-badge&logo=sqlite&logoColor=white) ![Render](https://img.shields.io/badge/Render-4A4A4A?style=for-the-badge&logo=render&logoColor=white) |
| **Data / ML** | ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-3B2A8C?style=for-the-badge&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge) ![Jupyter](https://img.shields.io/badge/Jupyter-C8560F?style=for-the-badge&logo=jupyter&logoColor=white) |
| **Blockchain** | ![Stellar](https://img.shields.io/badge/Stellar-3E3E3E?style=for-the-badge&logo=stellar&logoColor=white) ![Soroban](https://img.shields.io/badge/Soroban-5B3FD6?style=for-the-badge) |
| **3D / Graphics** | ![Unity](https://img.shields.io/badge/Unity-222222?style=for-the-badge&logo=unity&logoColor=white) ![Roblox Studio](https://img.shields.io/badge/Roblox%20Studio-0A74C4?style=for-the-badge&logo=robloxstudio&logoColor=white) |
| **Tools / DevOps** | ![Git](https://img.shields.io/badge/Git-D9411E?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white) |
