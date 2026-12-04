# 1. Interest rates

[Back to contents](../README.md)

## Summary
### 1.Interest Rates
If we borrow or invest an amount P, at nominal interest r, after one year we pay the original plus interest which is $P + rP = P(1+r)$. However when interest is compounded n times per year, interest is charged at rate r/n, once every 1/nth of a year, which means after one year the amount grows to $P(1+\frac{r}{n})^n$. 

The total amount owed or earned is higher when interest is compounded because interest is being charged on top of interest that has already been added. To compare interest rates with different compounding frequencies fairly, we use the effective interest rate which shows the actual percentage growth over a full year. 

The formula is $r_{eff} = \left(1+\frac{r}{n}\right)^n - 1$. The effective rate $r_{eff}$ is bigger than $r$ whenever $n > 1$.
### 2. Continuous Compounding
If interest is added more and more often in a year, the number of compounding periods increases towards infinity and we say interest is continuously compounded. This means interest is continuously building over time, with each new amount of interest being included in the balance straight away.

The formula for continuously compounded interest is: $A = Pe^{rT}$, where P is the initial amount, r is the annual nominal interest rate and T is the time in years. 

The effective interest rate for continuously compounded interest rate is: $r_{eff}=e^r - 1$. This shows the actual yearly increase after accounting for continuous compounding.
### 3. Doubling Rule and Rule of 72
If an investment grows constantly at an interest rate r, the doubling rule tells us how many years it takes for the original amount to become twice as large. To find T which represents the number of years it takes the investment to double we start with the equation: $Pe^{rT} =2P$, then dividing both sides by P we get $e^{rT} = 2$ then taking natural logs we get $rT = \ln 2$ and then finally solving for T gives: $T = \frac{\ln 2}{r} \approx \frac{0.693}{r}$.

Also, we can use the Rule of 72 to get a quick estimate of how many years it takes for an investment to double by dividing 72 by the interest rate given as a percentage. The formula is: $T \approx\frac{72}{R}$. For example, if r = 0.12 then $R=12$, where R is the rate as a percentage, so $T \approx 72/12 = 6$ years.
### 4. Variable Interest Rates and the Yield Curve

Interest rates do not always stay the same over time and they can increase or decrease, so we use $r(t)$ to show the interest rate at a particular moment in time. This is called the instantaneous rate. We assume that interest is continuously compounded, meaning that interest is added constantly. The initial amount deposited or borrowed is $P(0)$ and $P(t)$ represents the amount after time $t$. We use the formula:

$$P'(t) = P(t)r(t)$$

This means the speed at which your money grows depends entirely on how much money is currently in the account and what the instantaneous interest rate is right at that exact moment.

To solve this differential equation, we rearrange it to put the P terms on one side:

$$\frac{P'(t)}{P(t)} = r(t)$$

Next, we integrate both sides from $0$ to $t$ (using $u$ as our time variable):

$$\int_0^t \frac{P'(u)}{P(u)}\,du = \int_0^t r(u)\,du$$

Integrating the left side gives $\ln P(t) - \ln P(0)$, which lets us take exponentials of both sides to get the general formula for the amount of money at time $t$ when interest rates change:

$$P(t) = P(0)\exp\left(\int_0^t r(u)\,du\right)$$

If $r$ is constant, the formula becomes $P(t) = P(0)e^{rt}$, which is the standard continuous compounding formula.

The yield curve $\bar{r}(t)$ represents the average rate if I replaced the changing rate with one constant rate over the period, meaning the single steady rate that ends up with the exact same balance. The formula for the yield curve is:

$$\bar{r}(t) = \frac{1}{t}\int_0^t r(u)\,du$$

Using the yield curve, the total bank balance at time $t$ can be written as:

$$P(t) = P(0)e^{t\bar{r}(t)}$$

From this, the effective interest rate over the period is given by:

$$r_{eff}(t) = e^{t\bar{r}(t)} - 1$$


### 5. Inflation

Inflation means prices go up across the board over time, so our cash doesn't stretch as far as it used to. We usually keep track of this by following the price changes of everyday goods we buy using an index like the Retail Price Index (RPI). If we let $r_{inf}$ be the annualised inflation rate, it means 1 pound today has the same purchasing power as $1 + r_{inf}$ pounds in a year. For example, at a 3% inflation rate, a £4 coffee today would cost £4.12 next year.

When we want to see how an investment performs once we factor in inflation, we use the real or inflation adjusted interest rate $r_a$, which shows how much our purchasing power actually grows. For a simple quoted interest rate, we calculate this real rate by adjusting the future value of a deposit into today's money using the formula: 

$$r_a = \frac{r - r_{inf}}{1 + r_{inf}}$$

If we are dealing with compounding interest, we simply replace the nominal rate with the effective interest rate, so the formula becomes:

$$r_a = \frac{r_{eff} - r_{inf}}{1 + r_{inf}}$$

Furthermore, because the inflation rate is usually small (like 2% or 3%), we can often use a quick approximation:

$$r_a \approx r_{eff} - r_{inf}$$


## My example

### Savings account
Suppose I deposit £3,500 into a savings account offering a nominal interest rate of 5%, compounded monthly. I leave the money in the account for 4 years without making any withdrawals or additional deposits.

I want to investigate how much the savings will grow, how the effective interest rate compares with the nominal rate, and how inflation affects the value of the savings.

##Questions:**

1. How much will I have in my account after 4 years?
2. What is the effective annual interest rate?
3. How much would I have if the interest was continuously compounded instead?
4. If inflation is 3% per year, what is the real interest rate?

## Solutions

**1) Amount after 4 years**
Interest is compounded monthly so I use the formula:
$$A = P\left(1+\frac{r}{n}\right)^{nT}$$

So using the values:

$$A = 3500\left(1+\frac{0.05}{12}\right)^{12(4)}$$

$$A = 3500(1.0041667)^{48}$$

$$A = £4273.13$$

Therefore, after 4 years, my savings will grow to approximately £4,273.13.

**2) Effective interest rate**

The formula for the effective interest rate is:

$$r_{eff} = \left(1+\frac{r}{n}\right)^n -1$$

Using the values:

$$r_{eff} = \left(1+\frac{0.05}{12}\right)^{12} - 1$$

$$r_{eff} = 0.05116$$

$$r_{eff} = 5.1162\%$$

The effective interest rate is approximately 5.1162%, which is slightly higher than the nominal rate of 5% because interest is added monthly.

**3) Continuous Compounding**

Formula for continuously compounded interest:

$$A = Pe^{rT}$$

So:

$$A = 3500e^{0.05(4)}$$

$$A = 3500e^{0.2}$$

$$A = £4274.91$$

This is slightly higher than monthly compounding because interest builds up continuously.

**4) Real interest rate**

Inflation reduces the purchasing power of money, so I use the Formula for real interest rate:

$$r_a = \frac{r_{eff} - r_{inf}}{1 + r_{inf}}$$

where $r_{inf}$ is the inflation rate.

So, substituting the values give me:

$$r_a = \frac{0.0511619 - 0.03}{1 + 0.03} = 0.0205455$$

$$r_a = 2.0546\%$$

Therefore, after accounting for inflation, the real annual return on my savings is approximately 2.0546%.

## Solved exercises

### Exercise 6 (Week 1 exercise sheet): Credit card companies

**Question:** Company A charges a 23.4% nominal rate compounded daily, company B charges a 23.5% compounded monthly, and company C charges 24.2% compounded annually. Which company offers the best deal?

**Solution:**

In order to compare which company has the best deal, we have to use the effective annual interest rate formula:

$$r_{eff} = \left(1+\frac{r}{n}\right)^n -1$$

The best deal is the one with the lowest effective interest rate, as it means paying the least total interest over a year.

**Company A:** nominal rate $r = 23.4\% = 0.234$, compounded daily so $n = 365$.

$$r_{eff,A} = \left(1+\frac{0.234}{365}\right)^{365} - 1\approx (1.000641)^{365} -1 = 0.263550 = 26.36\%$$

**Company B:** nominal rate $r = 23.5\% = 0.235$, compounded monthly so $n = 12$.

$$r_{eff,B} = \left(1+\frac{0.235}{12}\right)^{12} - 1 \approx (1.019583)^{12} - 1 = 0.26204 = 26.20\%$$

**Company C:** nominal rate $r = 24.2\% = 0.242$, compounded annually so $n = 1$.

$$r_{eff,C} = \left(1+\frac{0.242}{1}\right)^{1} - 1 = 0.24200 = 24.20\%$$

**Conclusion:**


| Company | Effective rate |
|---|---|
| A | 26.36% |
| B | 26.20% |
| C | 24.20% |


Therefore, company C offers the best deal because it has the lowest effective interest rate.

### Exercise 11 (Week 1 exercise sheet)

**Question:** In 1626 Peter Minuit bought Manhattan for goods worth 24 dollars. Find the value of this sum in the year 2026 at 5% compounded (a) continuously and (b) annually.

**Solution:**

The time is $T = 2026 - 1626 = 400$ years, the principal is $P = 24$ and the rate is $r = 5\% = 0.05$.

**(a) Continuously compounded**

The formula for continuously compounded interest is:

$$A = Pe^{rT}$$

$$A = 24 \times e^{0.05 \times400}$$

$$A = 24e^{20}$$

$$e^{20} \approx 485{,}165{,}195.41$$

$$A = 24 \times 485{,}165{,}195.41 \approx 11{,}643{,}964{,}689.83$$

So the value is approximately 11.64 billion dollars.

**(b) Compounded annually**

The formula for annual compounding is:

$$A = P(1+r)^T$$

$$A = 24 \times (1+0.05)^{400}$$

$$A = 24 \times (1.05)^{400}$$

$$(1.05)^{400} \approx 299{,}033{,}351.25$$

$$A = 24 \times 299{,}033{,}351.25 \approx 7{,}176{,}800{,}429.97$$

So the value is approximately 7.18 billion dollars.

**Conclusion:**

Compounding continuously gives a noticeably bigger total than annual compounding, showing how compounding more frequently makes a massive difference over long periods of time.



## Spreadsheet

[My interest rate spreadsheet](../spreadsheets/01-InterestRates.xlsx)

This spreadsheet compares how an initial sum of money grows over time under simple, compound, and continuous interest using my Week 1 example. The yellow cells are my inputs: a £3,500 principal, a 5% annual rate, 4 years, 12 compounding periods per year (monthly), and a 3% inflation rate.

My green output cells show the three final amounts after 4 years: £4,273.13 with monthly compounding, £4,274.91 with continuous compounding, and £4,200.00 with simple interest. They also work out my effective annual rate of 5.12% (the actual yearly rate I earn after monthly compounding) and my real interest rate of 2.05% after taking inflation into account.

Below that, the table and chart track my money each year from Year 0 to Year 4. Looking at the chart, I can see that monthly and continuous compounding stay very close together and curve upwards, while simple interest grows in a straight line and falls behind. One limitation is that the table and chart are fixed for 4 years, so changing my Years input updates the green answers but does not add or remove rows in the table.
