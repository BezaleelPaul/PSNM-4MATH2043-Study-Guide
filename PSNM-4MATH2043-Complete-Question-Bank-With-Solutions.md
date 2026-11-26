# CMR University — School of Engineering and Technology
## Complete Question Bank with Detailed Solutions

- **Course Code:** `4MATH2043`
- **Course Name:** Probability, Statistics and Numerical Methods (PSNM)
- **Semester:** III | **Academic Year:** 2026–2027 | **Batch:** 2025
- **Branches:** CSE / IT / AIML / CST / CE / DS
- **Source Files Analyzed:**
  - `PSNM-4MATH2043-QB final(1).xlsx` (150 questions: 83 embedded image placements + 67 text rows; Q50 is blank in the source sheet; several duplicate image placements are noted inline)
  - `WhatsApp Image 2026-11-26 at 16.14.48.jpeg` (SEE 100-mark exam blueprint)
  - `Module 1-PSNM.pdf` (24 pages), `Module-2 (PSNM).pdf` (48 pages), `Module 3-PSNM.pdf` (27 pages), `Module 4-PSNM.pdf` (35 pages), `PSNM_Module-5.pdf` (21 pages)

---

## SEE Exam Paper Format (`WhatsApp Image 2026-11-26 at 16.14.48.jpeg`)

- **Total Marks:** **100**
- **Section A — Short Answer Questions (`10 × 2 = 20 Marks`, all compulsory):**
  - **Q1, Q2** → Module 1
  - **Q3, Q4** → Module 2
  - **Q5, Q6** → Module 3
  - **Q7, Q8** → Module 4
  - **Q9, Q10** → Module 5
- **Section B — Long Answer Questions (`5 × 16 = 80 Marks`, internal choice per module — two 8-mark sub-questions `[a, b]` OR `[c, d]`):**
  - **Module 1:** `(Q11, Q12)` **OR** `(Q13, Q14)`
  - **Module 2:** `(Q15, Q16)` **OR** `(Q17, Q18)`
  - **Module 3:** `(Q19, Q20)` **OR** `(Q21, Q22)`
  - **Module 4:** `(Q23, Q24)` **OR** `(Q25, Q26)`
  - **Module 5:** `(Q27, Q28)` **OR** `(Q29, Q30)`

---

# MODULE 1: Probability Distributions (`CO1`)

## Part A — 2-Mark Questions (Q1–Q10)

### Q1. Define trial and Events. *(L1, CO1, 2 Marks)*
- **Trial:** Performing a random experiment once is called a **trial** (e.g., tossing a coin once).
- **Event:** Any possible outcome or a subset of the sample space $S$ of a random experiment is called an **event** (e.g., getting a Head or a Tail when tossing a coin).

### Q2. Define Sample space. *(L1, CO1, 2 Marks)*
- The set of **all possible outcomes** of a random experiment is called the **sample space**, denoted by $S$.
- *Example:* For a single coin toss, $S = \{H, T\}$; for a die roll, $S = \{1, 2, 3, 4, 5, 6\}$.

### Q3. Define Random Variable and types. *(L1, CO1, 2 Marks)*
- A **Random Variable (RV)** $X$ is a real-valued function defined on the sample space $S$ that assigns a real number $X(\omega)$ to each outcome $\omega \in S$.
- **Types:**
  1. **Discrete Random Variable:** Takes a finite or countably infinite set of isolated values (e.g., $0, 1, 2, \dots$).
  2. **Continuous Random Variable:** Takes any real value within an interval $(a, b)$ or $(-\infty, \infty)$.

### Q4. Write the properties of Discrete Random variable and Continuous Random variable. *(L2, CO1, 2 Marks)*
- **Discrete RV (PMF $P(X = x_i) = p(x_i)$):**
  1. $p(x_i) \ge 0$ for all $x_i$
  2. $\sum_{i} p(x_i) = 1$
- **Continuous RV (PDF $f(x)$):**
  1. $f(x) \ge 0$ for all $x \in (-\infty, \infty)$
  2. $\int_{-\infty}^{\infty} f(x)\,dx = 1$

### Q5. Define the Binomial distribution and write its probability mass function. *(L1, CO1, 2 Marks)*
- A discrete random variable $X$ representing the number of successes in $n$ independent Bernoulli trials, each with constant probability of success $p$ (and failure $q = 1 - p$), follows a **Binomial distribution** $B(n, p)$.
- **PMF:**
  $$P(X = x) = \binom{n}{x} p^x q^{n-x}, \quad x = 0, 1, 2, \dots, n, \quad (p + q = 1)$$

### Q6. State Poisson distribution. *(L2, CO1, 2 Marks)*
- A discrete random variable $X$ follows a **Poisson distribution** with parameter $\lambda > 0$ (average rate of occurrence) if its PMF is:
  $$P(X = x) = \frac{e^{-\lambda} \lambda^x}{x!}, \quad x = 0, 1, 2, \dots$$
- It is the limiting case of Binomial distribution as $n \to \infty$, $p \to 0$ such that $np = \lambda$ (finite).

### Q7. State exponential distribution. *(L2, CO1, 2 Marks)*
- A continuous random variable $X$ follows an **Exponential distribution** with rate parameter $\alpha > 0$ (or $\lambda > 0$) if its PDF is:
  $$f(x) = \begin{cases} \alpha e^{-\alpha x}, & x \ge 0 \\ 0, & x < 0 \end{cases}$$
- Mean $= \frac{1}{\alpha}$, Variance $= \frac{1}{\alpha^2}$.

### Q8. State normal distribution. *(L2, CO1, 2 Marks)*
- A continuous random variable $X$ follows a **Normal distribution** with mean $\mu$ and variance $\sigma^2$ ($\sigma > 0$), denoted $N(\mu, \sigma^2)$, if its PDF is:
  $$f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right), \quad -\infty < x < \infty$$

### Q9. State any two properties of the normal distribution. *(L2, CO1, 2 Marks)*
1. The normal curve is **bell-shaped and symmetric** about the mean $x = \mu$, so **Mean = Median = Mode = $\mu$**.
2. The total area under the normal curve is $1$, and the curve approaches the $x$-axis asymptotically as $x \to \pm\infty$ (with points of inflection at $x = \mu \pm \sigma$).

### Q10. Write the moment generating function (MGF) of a Poisson distribution with parameter $\lambda$. *(L2, CO1, 2 Marks)*
$$M_X(t) = E(e^{tX}) = \sum_{x=0}^{\infty} e^{tx} \frac{e^{-\lambda}\lambda^x}{x!} = e^{-\lambda} \sum_{x=0}^{\infty} \frac{(\lambda e^t)^x}{x!} = e^{-\lambda} e^{\lambda e^t} = e^{\lambda(e^t - 1)}$$

---

## Part B — 8-Mark Questions (Q11–Q30)

### Q11. Derive mean and variance of Binomial distribution. *(L2, CO1, 8 Marks)*
**PMF:** $P(X=x) = \binom{n}{x} p^x q^{n-x}$ for $x=0,1,\dots,n$, where $p+q=1$.

1. **Mean ($E[X]$):**
   $$E[X] = \sum_{x=0}^{n} x \binom{n}{x} p^x q^{n-x} = \sum_{x=1}^{n} x \frac{n!}{x!(n-x)!} p^x q^{n-x}$$
   $$= np \sum_{x=1}^{n} \frac{(n-1)!}{(x-1)!(n-x)!} p^{x-1} q^{(n-1)-(x-1)}$$
   Let $k = x - 1$:
   $$E[X] = np \sum_{k=0}^{n-1} \binom{n-1}{k} p^k q^{(n-1)-k} = np(p+q)^{n-1} = np(1)^{n-1} = \mathbf{np}$$

2. **Variance ($\text{Var}(X) = E[X^2] - (E[X])^2$):**
   First compute $E[X(X-1)]$:
   $$E[X(X-1)] = \sum_{x=2}^{n} x(x-1) \frac{n!}{x!(n-x)!} p^x q^{n-x} = n(n-1)p^2 \sum_{x=2}^{n} \binom{n-2}{x-2} p^{x-2} q^{n-x}$$
   $$= n(n-1)p^2 (p+q)^{n-2} = n(n-1)p^2$$
   Now $E[X^2] = E[X(X-1)] + E[X] = n(n-1)p^2 + np = n^2 p^2 - np^2 + np$.
   Therefore:
   $$\text{Var}(X) = (n^2 p^2 - np^2 + np) - (np)^2 = np(1 - p) = \mathbf{npq}$$

---

### Q12. Derive mean and variance of Poisson distribution. *(L2, CO1, 8 Marks)*
**PMF:** $P(X=x) = \frac{e^{-\lambda}\lambda^x}{x!}$, $x = 0, 1, 2, \dots$ ($\lambda > 0$).

1. **Mean ($E[X]$):**
   $$E[X] = \sum_{x=0}^{\infty} x \frac{e^{-\lambda}\lambda^x}{x!} = \sum_{x=1}^{\infty} \frac{e^{-\lambda}\lambda^x}{(x-1)!} = \lambda e^{-\lambda} \sum_{x=1}^{\infty} \frac{\lambda^{x-1}}{(x-1)!} = \lambda e^{-\lambda} e^{\lambda} = \mathbf{\lambda}$$

2. **Variance ($\text{Var}(X)$):**
   $$E[X(X-1)] = \sum_{x=2}^{\infty} x(x-1)\frac{e^{-\lambda}\lambda^x}{x!} = \lambda^2 e^{-\lambda} \sum_{x=2}^{\infty} \frac{\lambda^{x-2}}{(x-2)!} = \lambda^2 e^{-\lambda} e^{\lambda} = \lambda^2$$
   $$E[X^2] = E[X(X-1)] + E[X] = \lambda^2 + \lambda$$
   $$\text{Var}(X) = E[X^2] - (E[X])^2 = (\lambda^2 + \lambda) - \lambda^2 = \mathbf{\lambda}$$

---

### Q13. Derive mean and variance of exponential distribution. *(L2, CO1, 8 Marks)*
*(Also covers **Q18**: Obtain mean and variance of exponential distribution.)*

**PDF:** $f(x) = \alpha e^{-\alpha x}$ for $x \ge 0$ ($\alpha > 0$), and $0$ for $x < 0$.

1. **Mean ($E[X]$):**
   $$E[X] = \int_{0}^{\infty} x \cdot \alpha e^{-\alpha x}\,dx$$
   Integrating by parts ($u = x$, $dv = \alpha e^{-\alpha x}dx \implies du = dx$, $v = -e^{-\alpha x}$):
   $$E[X] = \left[ -x e^{-\alpha x} \right]_0^{\infty} + \int_0^{\infty} e^{-\alpha x}\,dx = 0 + \left[ -\frac{e^{-\alpha x}}{\alpha} \right]_0^{\infty} = \mathbf{\frac{1}{\alpha}}$$

2. **Variance ($\text{Var}(X)$):**
   $$E[X^2] = \int_0^{\infty} x^2 \cdot \alpha e^{-\alpha x}\,dx$$
   Integrating by parts ($u = x^2$, $dv = \alpha e^{-\alpha x}dx$):
   $$E[X^2] = \left[ -x^2 e^{-\alpha x} \right]_0^{\infty} + 2\int_0^{\infty} x e^{-\alpha x}\,dx = \frac{2}{\alpha} \int_0^{\infty} x(\alpha e^{-\alpha x})\,dx = \frac{2}{\alpha}\cdot\frac{1}{\alpha} = \frac{2}{\alpha^2}$$
   $$\text{Var}(X) = E[X^2] - (E[X])^2 = \frac{2}{\alpha^2} - \left(\frac{1}{\alpha}\right)^2 = \mathbf{\frac{1}{\alpha^2}}$$

---

### Q14. *(Image `image8.png` — identical to Q30)* Show that the following probabilities satisfy the properties of discrete random variable. Find mean, variance and standard deviation. *(L2, CO1, 8 Marks)*
| $x$ | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $P(x)$ | 0.15 | 0.25 | 0.30 | 0.15 | 0.10 | 0.05 |

**Solution:**
1. **Properties check:**
   - All $P(x_i) \ge 0$.
   - $\sum P(x_i) = 0.15 + 0.25 + 0.30 + 0.15 + 0.10 + 0.05 = \mathbf{1.00}$.
   Hence, $P(x)$ is a valid discrete probability distribution.
2. **Mean ($\mu$):**
   $$E[X] = \sum x P(x) = 1(0.15) + 2(0.25) + 3(0.30) + 4(0.15) + 5(0.10) + 6(0.05) = 0.15 + 0.50 + 0.90 + 0.60 + 0.50 + 0.30 = \mathbf{2.95}$$
3. **Variance ($\sigma^2$) & Standard Deviation ($\sigma$):**
   $$E[X^2] = \sum x^2 P(x) = 1(0.15) + 4(0.25) + 9(0.30) + 16(0.15) + 25(0.10) + 36(0.05) = 0.15 + 1.00 + 2.70 + 2.40 + 2.50 + 1.80 = 10.55$$
   $$\text{Var}(X) = E[X^2] - (E[X])^2 = 10.55 - (2.95)^2 = 10.55 - 8.7025 = \mathbf{1.8475}$$
   $$\sigma = \sqrt{1.8475} \approx \mathbf{1.3592}$$

---

### Q15. Derive mean of normal distribution. *(L2, CO1, 8 Marks)*
**PDF:** $f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$, $-\infty < x < \infty$.

$$E[X] = \frac{1}{\sigma\sqrt{2\pi}} \int_{-\infty}^{\infty} x\, e^{-\frac{(x-\mu)^2}{2\sigma^2}}\,dx$$
Substitute $z = \frac{x-\mu}{\sigma} \implies x = \mu + \sigma z$, $dx = \sigma\,dz$:
$$E[X] = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} (\mu + \sigma z) e^{-z^2/2}\,dz = \mu \left(\frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-z^2/2}\,dz\right) + \frac{\sigma}{\sqrt{2\pi}} \int_{-\infty}^{\infty} z e^{-z^2/2}\,dz$$
- Since $\int_{-\infty}^{\infty} e^{-z^2/2}\,dz = \sqrt{2\pi}$, the first term is $\mu \cdot 1 = \mu$.
- Since $z e^{-z^2/2}$ is an **odd function** on $(-\infty, \infty)$, the second integral is $0$.
Therefore, **$E[X] = \mu$**.

---

### Q16. Obtain variance and MGF of Binomial distribution. *(L2, CO1, 8 Marks)*
1. **Variance:** *(See Q11 Part 2)* $\implies \text{Var}(X) = \mathbf{npq}$.
2. **Moment Generating Function (MGF):**
   $$M_X(t) = E[e^{tX}] = \sum_{x=0}^{n} e^{tx} \binom{n}{x} p^x q^{n-x} = \sum_{x=0}^{n} \binom{n}{x} (pe^t)^x q^{n-x} = \mathbf{(q + pe^t)^n}$$

---

### Q17. Obtain variance and MGF of Poisson distribution. *(L2, CO1, 8 Marks)*
1. **Variance:** *(See Q12 Part 2)* $\implies \text{Var}(X) = \mathbf{\lambda}$.
2. **MGF:** *(See Q10)* $\implies M_X(t) = \mathbf{e^{\lambda(e^t - 1)}}$.

---

### Q18. Obtain mean and variance of exponential distribution. *(L2, CO1, 8 Marks)*
*(Identical to **Q13**)*: Mean $= \frac{1}{\alpha}$, Variance $= \frac{1}{\alpha^2}$.

---

### Q19. Derive variance of normal distribution. *(L2, CO1, 8 Marks)*
$$\text{Var}(X) = E[(X - \mu)^2] = \frac{1}{\sigma\sqrt{2\pi}} \int_{-\infty}^{\infty} (x-\mu)^2 e^{-\frac{(x-\mu)^2}{2\sigma^2}}\,dx$$
Substitute $z = \frac{x-\mu}{\sigma} \implies x-\mu = \sigma z$, $dx = \sigma\,dz$:
$$\text{Var}(X) = \frac{\sigma^2}{\sqrt{2\pi}} \int_{-\infty}^{\infty} z^2 e^{-z^2/2}\,dz = \frac{2\sigma^2}{\sqrt{2\pi}} \int_0^{\infty} z^2 e^{-z^2/2}\,dz$$
Put $t = \frac{z^2}{2} \implies z = \sqrt{2t}$, $dz = \frac{dt}{\sqrt{2t}}$:
$$\text{Var}(X) = \frac{2\sigma^2}{\sqrt{2\pi}} \int_0^{\infty} 2t\, e^{-t} \frac{dt}{\sqrt{2t}} = \frac{2\sigma^2}{\sqrt{\pi}} \int_0^{\infty} t^{1/2} e^{-t}\,dt = \frac{2\sigma^2}{\sqrt{\pi}} \Gamma\!\left(\frac{3}{2}\right)$$
Since $\Gamma\!\left(\frac{3}{2}\right) = \frac{1}{2}\Gamma\!\left(\frac{1}{2}\right) = \frac{\sqrt{\pi}}{2}$:
$$\text{Var}(X) = \frac{2\sigma^2}{\sqrt{\pi}} \cdot \frac{\sqrt{\pi}}{2} = \mathbf{\sigma^2}$$

---

### Q20. Derive MGF of normal distribution. *(L2, CO1, 8 Marks)*
$$M_X(t) = E[e^{tX}] = \frac{1}{\sigma\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{tx} e^{-\frac{(x-\mu)^2}{2\sigma^2}}\,dx$$
Substitute $z = \frac{x-\mu}{\sigma} \implies x = \mu + \sigma z$, $dx = \sigma\,dz$:
$$M_X(t) = \frac{e^{\mu t}}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{\sigma t z - z^2/2}\,dz$$
Complete the square in the exponent:
$$-\frac{z^2}{2} + \sigma t z = -\frac{1}{2}(z - \sigma t)^2 + \frac{\sigma^2 t^2}{2}$$
Thus:
$$M_X(t) = e^{\mu t + \frac{1}{2}\sigma^2 t^2} \left( \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-\frac{(z-\sigma t)^2}{2}}\,dz \right) = \mathbf{\exp\!\left(\mu t + \frac{1}{2}\sigma^2 t^2\right)}$$

---

### Q21. *(Image `image2.png`)* Show that the following probabilities satisfy the properties of discrete random variable. Find mean, variance and standard deviation. *(L3, CO1, 8 Marks)*
| $x$ | 10 | 20 | 30 | 40 |
|---|---|---|---|---|
| $P(x)$ | $1/8$ | $3/8$ | $3/8$ | $1/8$ |

**Solution:**
1. **Properties:** $P(x_i) \ge 0$ and $\sum P(x_i) = \frac{1}{8} + \frac{3}{8} + \frac{3}{8} + \frac{1}{8} = \frac{8}{8} = \mathbf{1}$. Valid discrete RV.
2. **Mean:** $E[X] = 10\left(\frac{1}{8}\right) + 20\left(\frac{3}{8}\right) + 30\left(\frac{3}{8}\right) + 40\left(\frac{1}{8}\right) = \frac{10 + 60 + 90 + 40}{8} = \frac{200}{8} = \mathbf{25}$.
3. **Variance & SD:**
   $$E[X^2] = 100\left(\frac{1}{8}\right) + 400\left(\frac{3}{8}\right) + 900\left(\frac{3}{8}\right) + 1600\left(\frac{1}{8}\right) = \frac{100+1200+2700+1600}{8} = \frac{5600}{8} = 700$$
   $$\text{Var}(X) = 700 - 25^2 = 700 - 625 = \mathbf{75}, \qquad \sigma = \sqrt{75} = 5\sqrt{3} \approx \mathbf{8.6603}$$

---

### Q22. *(Image `image3.png`)* Show that the following probabilities satisfy the properties of discrete random variable. Find mean, variance and standard deviation. *(L3, CO1, 8 Marks)*
*(Same distribution as Q21, listed in reverse order $x = 40, 30, 20, 10$ with $P(x) = 1/8, 3/8, 3/8, 1/8$.)*
- **Sum:** $1$ | **Mean:** $25$ | **Variance:** $75$ | **SD:** $\mathbf{8.6603}$.

---

### Q23. *(Image `image50.png`)* Find $k$, mean, variance and standard deviation, $P(X \le 1)$, $P(X \ge 1)$, $P(-1 \le X \le 2)$ from: *(L2, CO1, 8 Marks)*
| $x$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
|---|---|---|---|---|---|---|---|---|---|
| $P(x)$ | $k$ | $2k$ | $3k$ | $4k$ | $5k$ | $4k$ | $3k$ | $2k$ | $k$ |

**Solution:**
1. **Find $k$:** $\sum P(x) = (1+2+3+4+5+4+3+2+1)k = 25k = 1 \implies \mathbf{k = \frac{1}{25} = 0.04}$.
2. **Mean:** By symmetry around $x=0$, $E[X] = \mathbf{0}$.
3. **Variance & SD:**
   $$E[X^2] = 2\left[1^2(4k) + 2^2(3k) + 3^2(2k) + 4^2(k)\right] = 2k(4 + 12 + 18 + 16) = 100k = \frac{100}{25} = \mathbf{4}$$
   $$\text{Var}(X) = 4 - 0^2 = \mathbf{4}, \qquad \sigma = \sqrt{4} = \mathbf{2}$$
4. **Probabilities:**
   - $P(X \le 1) = (1+2+3+4+5+4)k = \frac{19}{25} = \mathbf{0.76}$
   - $P(X \ge 1) = (4+3+2+1)k = \frac{10}{25} = \mathbf{\frac{2}{5} = 0.40}$
   - $P(-1 \le X \le 2) = (4+5+4+3)k = \mathbf{\frac{16}{25} = 0.64}$

---

### Q24. *(Image `image4.png`)* Find the value of $k$, mean, variance and standard deviation, $P(X \le 1)$, $P(X \ge 1)$, $P(-1 \le X \le 2)$ from: *(L2, CO1, 8 Marks)*
| $x$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
|---|---|---|---|---|---|---|---|
| $P(x)$ | $k$ | $2k$ | $3k$ | $4k$ | $3k$ | $2k$ | $k$ |

**Solution:**
1. **Find $k$:** $(1+2+3+4+3+2+1)k = 16k = 1 \implies \mathbf{k = \frac{1}{16}}$.
2. **Mean:** By symmetry around $0$, $E[X] = \mathbf{0}$.
3. **Variance & SD:**
   $$E[X^2] = 2\left[1^2(3k) + 2^2(2k) + 3^2(k)\right] = 2k(3 + 8 + 9) = 40k = \frac{40}{16} = \mathbf{\frac{5}{2} = 2.5}$$
   $$\text{Var}(X) = \mathbf{2.5}, \qquad \sigma = \sqrt{2.5} \approx \mathbf{1.5811}$$
4. **Probabilities:**
   - $P(X \le 1) = (1+2+3+4+3)k = \mathbf{\frac{13}{16} = 0.8125}$
   - $P(X \ge 1) = (3+2+1)k = \frac{6}{16} = \mathbf{\frac{3}{8} = 0.375}$
   - $P(-1 \le X \le 2) = (3+4+3+2)k = \frac{12}{16} = \mathbf{\frac{3}{4} = 0.75}$

---

### Q25. *(Image `image5.png`)* Show that the following probabilities satisfy the properties of discrete random variable. Find $k$, mean, variance and standard deviation, $P(X \ge 5)$, $P(3 < X \le 6)$. *(L3, CO1, 8 Marks)*
| $x$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|---|---|---|---|---|---|---|---|
| $P(x)$ | $k$ | $3k$ | $5k$ | $7k$ | $9k$ | $11k$ | $13k$ |

**Solution:**
1. **Find $k$:** $(1+3+5+7+9+11+13)k = 49k = 1 \implies \mathbf{k = \frac{1}{49}}$. Since $k > 0$, all $P(x_i) > 0$ and $\sum P(x_i) = 1$.
2. **Mean:**
   $$E[X] = \frac{0(1)+1(3)+2(5)+3(7)+4(9)+5(11)+6(13)}{49} = \frac{0+3+10+21+36+55+78}{49} = \frac{203}{49} = \mathbf{\frac{29}{7} \approx 4.1429}$$
3. **Variance & SD:**
   $$E[X^2] = \frac{0(1)+1(3)+4(5)+9(7)+16(9)+25(11)+36(13)}{49} = \frac{3+20+63+144+275+468}{49} = \frac{973}{49} = \frac{139}{7}$$
   $$\text{Var}(X) = \frac{139}{7} - \left(\frac{29}{7}\right)^2 = \frac{973 - 841}{49} = \mathbf{\frac{132}{49} \approx 2.6939}, \qquad \sigma = \frac{\sqrt{132}}{7} \approx \mathbf{1.6413}$$
4. **Probabilities:**
   - $P(X \ge 5) = P(5)+P(6) = (11+13)k = \mathbf{\frac{24}{49}}$
   - $P(3 < X \le 6) = P(4)+P(5)+P(6) = (9+11+13)k = \mathbf{\frac{33}{49}}$

---

### Q26. *(Image `image6.png`)* Show the function $f(x) = \begin{cases} e^{-x}, & x \ge 0 \\ 0, & x < 0 \end{cases}$ is a probability density function. Hence, find $P(1.5 < X < 2.5)$. *(L3, CO1, 8 Marks)*
**Solution:**
1. **PDF Verification:**
   - $f(x) = e^{-x} > 0$ for $x \ge 0$ and $0$ for $x < 0$, so $f(x) \ge 0\ \forall x$.
   - $\int_{-\infty}^{\infty} f(x)\,dx = \int_0^{\infty} e^{-x}\,dx = \left[-e^{-x}\right]_0^{\infty} = 0 - (-1) = \mathbf{1}$.
   Hence $f(x)$ is a valid PDF.
2. **Probability:**
   $$P(1.5 < X < 2.5) = \int_{1.5}^{2.5} e^{-x}\,dx = \left[-e^{-x}\right]_{1.5}^{2.5} = e^{-1.5} - e^{-2.5} \approx 0.22313 - 0.082085 = \mathbf{0.1410}$$

---

### Q27. *(Image `image40.png`)* If $f(x)$ is a probability density function, $f(x) = kx^2$ for $0 \le x \le 3$, find $k$ and also find (i) $P(X \le 1)$ (ii) $P(1 \le X \le 2)$ (iii) $P(X \le 2)$ (iv) $P(X \ge 2)$. *(L2, CO1, 8 Marks)*
**Solution:**
1. **Find $k$:** $\int_0^3 kx^2\,dx = 1 \implies k\left[\frac{x^3}{3}\right]_0^3 = 9k = 1 \implies \mathbf{k = \frac{1}{9}}$.
2. **(i)** $P(X \le 1) = \int_0^1 \frac{x^2}{9}\,dx = \left[\frac{x^3}{27}\right]_0^1 = \mathbf{\frac{1}{27} \approx 0.0370}$.
3. **(ii)** $P(1 \le X \le 2) = \int_1^2 \frac{x^2}{9}\,dx = \frac{2^3 - 1^3}{27} = \mathbf{\frac{7}{27} \approx 0.2593}$.
4. **(iii)** $P(X \le 2) = \int_0^2 \frac{x^2}{9}\,dx = \mathbf{\frac{8}{27} \approx 0.2963}$.
5. **(iv)** $P(X \ge 2) = 1 - P(X < 2) = 1 - \frac{8}{27} = \mathbf{\frac{19}{27} \approx 0.7037}$.

---

### Q28. *(Image `image7.png`)* Show the function $f(x) = \begin{cases} e^{-x}, & x \ge 0 \\ 0, & x < 0 \end{cases}$ is a probability density function. Hence, find $P(2.5 < X < 3.5)$ and $P(X \ge 1)$. *(L3, CO1, 8 Marks)*
**Solution:**
1. **PDF Verification:** *(Same as Q26)* $\int_0^{\infty} e^{-x}\,dx = 1$, $f(x) \ge 0$.
2. $P(2.5 < X < 3.5) = e^{-2.5} - e^{-3.5} \approx 0.082085 - 0.030197 = \mathbf{0.0519}$.
3. $P(X \ge 1) = \int_1^{\infty} e^{-x}\,dx = e^{-1} \approx \mathbf{0.3679}$.

---

### Q29. *(Images `image35.png`, `image36.png`)* If $f(x)$ is a probability density function, $f(x) = cx^2$ for $0 \le x \le 4$, find $c$ and also find $P(X \le 1)$, $P(1 \le X \le 2)$, $P(X \le 2)$, and $P(X \ge 2)$. *(L2, CO1, 8 Marks)*
**Solution:**
1. **Find $c$:** $\int_0^4 cx^2\,dx = 1 \implies c\left[\frac{x^3}{3}\right]_0^4 = \frac{64}{3}c = 1 \implies \mathbf{c = \frac{3}{64}}$.
2. $P(X \le 1) = \int_0^1 \frac{3}{64}x^2\,dx = \left[\frac{x^3}{64}\right]_0^1 = \mathbf{\frac{1}{64} = 0.015625}$.
3. $P(1 \le X \le 2) = \frac{2^3 - 1^3}{64} = \mathbf{\frac{7}{64} = 0.109375}$.
4. $P(X \le 2) = \frac{2^3}{64} = \frac{8}{64} = \mathbf{\frac{1}{8} = 0.125}$.
5. $P(X \ge 2) = 1 - \frac{1}{8} = \mathbf{\frac{7}{8} = 0.875}$.

---

### Q30. *(Image `image8.png` — identical to Q14)* Show that the following probabilities satisfy the properties of discrete random variable. Find mean, variance and standard deviation. *(L3, CO1, 8 Marks)*
*(See **Q14** for complete solution: $\sum P(x)=1$, Mean $= 2.95$, Variance $= 1.8475$, SD $= 1.3592$.)*

---

# MODULE 2: Joint Probability Distributions & Curve Fitting (`CO2`)

## Part A — 2-Mark Questions (Q31–Q40)

### Q31. Define joint probability distribution of two random Variables $X$ and $Y$. *(L1, CO2, 2 Marks)*
- If $X$ and $Y$ are two random variables defined on the same sample space, the function $f(x, y) = P(X = x, Y = y)$ (discrete) or $f(x, y)$ (continuous) that specifies the simultaneous probability behavior of $(X, Y)$ is called the **joint probability distribution** of $X$ and $Y$.

### Q32. State the conditions satisfied by a joint probability mass function. *(L2, CO2, 2 Marks)*
For a discrete bivariate random variable $(X, Y)$ with joint PMF $p(x_i, y_j) = P(X = x_i, Y = y_j)$:
1. $p(x_i, y_j) \ge 0$ for all $(x_i, y_j)$
2. $\sum_{i} \sum_{j} p(x_i, y_j) = 1$

### Q33. What is meant by a joint probability density function? *(L1, CO2, 2 Marks)*
- For two continuous random variables $X$ and $Y$, a non-negative function $f(x, y) \ge 0$ such that $\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x, y)\,dx\,dy = 1$ and $P(a \le X \le b, c \le Y \le d) = \int_c^d \int_a^b f(x, y)\,dx\,dy$ is called the **joint probability density function (joint PDF)**.

### Q34. How do you obtain the marginal PDF of $X$ from the joint PDF? *(L2, CO2, 2 Marks)*
- Integrate the joint PDF $f(x, y)$ over the entire range of $Y$:
  $$f_X(x) = \int_{-\infty}^{\infty} f(x, y)\,dy$$

### Q35. Write the formula for the covariance of two random variables $X$ and $Y$. *(L2, CO2, 2 Marks)*
$$\text{Cov}(X, Y) = E[(X - \mu_X)(Y - \mu_Y)] = E(XY) - E(X)\,E(Y)$$

### Q36. Define the correlation coefficient between two random variables. *(L1, CO2, 2 Marks)*
- The **Karl Pearson correlation coefficient** $\rho(X, Y)$ measures the strength and direction of linear relationship between $X$ and $Y$:
  $$\rho(X, Y) = \frac{\text{Cov}(X, Y)}{\sigma_X \sigma_Y}, \qquad -1 \le \rho(X, Y) \le 1$$

### Q37. Fit a straight line $y = a + bx$ for the data $x = 1, 2, 3$ and $y = 2, 3, 5$. *(L2, CO2, 2 Marks)*
- $n = 3$, $\sum x = 6$, $\sum y = 10$, $\sum x^2 = 14$, $\sum xy = 2+6+15 = 23$.
- Normal equations: $3a + 6b = 10$ and $6a + 14b = 23$.
- Multiplying first by 2: $6a + 12b = 20 \implies 2b = 3 \implies b = \frac{3}{2} = 1.5$, $a = \frac{10 - 9}{3} = \frac{1}{3} \approx 0.3333$.
- **Fitted line:** $y = \mathbf{0.3333 + 1.5x}$ (or $y = \frac{1}{3} + \frac{3}{2}x$).

### Q38. Fit a parabola $y = a + bx + cx^2$ for the data $x = 1, 2, 3$ and $y = 2, 5, 10$. *(L2, CO2, 2 Marks)*
- Observe directly that $y = x^2 + 1$: at $x=1 \implies 2$, $x=2 \implies 5$, $x=3 \implies 10$ (exact fit, 3 points determine a unique quadratic).
- **Fitted parabola:** $y = \mathbf{1 + 0x + x^2}$ ($a = 1, b = 0, c = 1$).

### Q39. Fit an exponential curve $y = ab^x$ to the data $x = 0, 1, 2$ and $y = 2, 4, 8$. *(L2, CO2, 2 Marks)*
- Notice $y = 2 \cdot 2^x$ fits all 3 points exactly: $x=0 \implies 2$, $x=1 \implies 4$, $x=2 \implies 8$.
- **Fitted curve:** $y = \mathbf{2 \cdot (2)^x}$ ($a = 2, b = 2$).

### Q40. Fit an exponential curve $y = ba^x$ to the data $x = 0, 1, 2$ and $y = 2, 4, 8$. *(L2, CO2, 2 Marks)*
- Same data as Q39 with $a, b$ swapped in notation: $b = 2, a = 2$.
- **Fitted curve:** $y = \mathbf{2 \cdot (2)^x}$.

---

## Part B — 8-Mark Questions (Q41–Q60)

### Q41. *(Image `image9.png`)* The joint probability function of 2 random variables $X$ and $Y$ is given by $f(x, y) = c(2x + y)$ where $x$ and $y$ can assume all integers such that $0 \le x \le 2$, $0 \le y \le 3$ and $f(x, y) = 0$ otherwise. Find (i) $c$, (ii) $P(X=2, Y=1)$, (iii) $P(X \ge 1, Y \le 2)$, and (iv) Marginal PMFs. *(L2, CO2, 8 Marks)*
**Solution:**
Joint table of $(2x + y)$ for $x \in \{0, 1, 2\}$, $y \in \{0, 1, 2, 3\}$:

| $x \backslash y$ | $0$ | $1$ | $2$ | $3$ | Row sum ($P_X$) |
|---|---|---|---|---|---|
| $0$ | $0$ | $1c$ | $2c$ | $3c$ | $6c$ |
| $1$ | $2c$ | $3c$ | $4c$ | $5c$ | $14c$ |
| $2$ | $4c$ | $5c$ | $6c$ | $7c$ | $22c$ |
| **Col sum ($P_Y$)** | $6c$ | $9c$ | $12c$ | $15c$ | **$42c$** |

1. **(i)** $\sum\sum f(x,y) = 42c = 1 \implies \mathbf{c = \frac{1}{42}}$.
2. **(ii)** $P(X=2, Y=1) = 5c = \mathbf{\frac{5}{42}}$.
3. **(iii)** $P(X \ge 1, Y \le 2) = c[(2+3+4) + (4+5+6)] = 24c = \frac{24}{42} = \mathbf{\frac{4}{7}}$.
4. **(iv) Marginal PMFs:**
   - $P_X(x)$: $P(X=0) = \frac{6}{42} = \frac{1}{7}$, $P(X=1) = \frac{14}{42} = \frac{1}{3}$, $P(X=2) = \frac{22}{42} = \frac{11}{21}$.
   - $P_Y(y)$: $P(Y=0) = \frac{6}{42} = \frac{1}{7}$, $P(Y=1) = \frac{9}{42} = \frac{3}{14}$, $P(Y=2) = \frac{12}{42} = \frac{2}{7}$, $P(Y=3) = \frac{15}{42} = \frac{5}{14}$.

---

### Q42. *(Image `image10.png`)* The joint probability function of 2 random variables $X$ and $Y$ is given by $f(x, y) = cxy$ for integers $1 \le x \le 3$, $1 \le y \le 3$, and $0$ otherwise. Find (i) $c$, (ii) $P(X=2, Y=3)$, (iii) $P(1 \le X \le 2, Y \le 2)$, (iv) $P(X \ge 2)$, (v) $P(Y < 2)$, (vi) $P(X=1)$, (vii) $P(Y=3)$, (viii) Marginal PMFs. *(L2, CO2, 8 Marks)*
**Solution:**
1. **(i)** $\sum_{x=1}^3 \sum_{y=1}^3 cxy = c(1+2+3)(1+2+3) = 36c = 1 \implies \mathbf{c = \frac{1}{36}}$.
2. **(ii)** $P(X=2, Y=3) = \frac{2 \times 3}{36} = \frac{6}{36} = \mathbf{\frac{1}{6}}$.
3. **(iii)** $P(1 \le X \le 2, Y \le 2) = \frac{(1+2)(1+2)}{36} = \frac{9}{36} = \mathbf{\frac{1}{4}}$.
4. **(iv)** $P(X \ge 2) = \frac{(2+3)(1+2+3)}{36} = \frac{30}{36} = \mathbf{\frac{5}{6}}$.
5. **(v)** $P(Y < 2) = P(Y=1) = \frac{(1+2+3)(1)}{36} = \frac{6}{36} = \mathbf{\frac{1}{6}}$.
6. **(vi)** $P(X=1) = \frac{1(1+2+3)}{36} = \mathbf{\frac{1}{6}}$.
7. **(vii)** $P(Y=3) = \frac{(1+2+3)(3)}{36} = \frac{18}{36} = \mathbf{\frac{1}{2}}$.
8. **(viii) Marginal PMFs:**
   - $P_X(x) = \frac{x}{6}$ for $x \in \{1, 2, 3\}$ ($\frac{1}{6}, \frac{2}{6}, \frac{3}{6}$).
   - $P_Y(y) = \frac{y}{6}$ for $y \in \{1, 2, 3\}$ ($\frac{1}{6}, \frac{2}{6}, \frac{3}{6}$).

---

### Q43. *(Image `image11.png`)* The joint PDF of 2 random variables $X$ and $Y$ is $f(x, y) = \begin{cases} cxy, & 0 < x < 4,\ 1 < y < 5 \\ 0, & \text{otherwise} \end{cases}$. Find (i) $c$, (ii) $P(1 < X < 2, 2 < Y < 3)$, (iii) $P(X \ge 3, Y \le 2)$, (iv) Marginal PDFs. *(L2, CO2, 8 Marks)*
**Solution:**
1. **(i)** $c \int_0^4 x\,dx \int_1^5 y\,dy = c \left[\frac{x^2}{2}\right]_0^4 \left[\frac{y^2}{2}\right]_1^5 = c (8)(12) = 96c = 1 \implies \mathbf{c = \frac{1}{96}}$.
2. **(ii)** $P(1 < X < 2, 2 < Y < 3) = \frac{1}{96} \left[\frac{x^2}{2}\right]_1^2 \left[\frac{y^2}{2}\right]_2^3 = \frac{1}{96}\left(\frac{3}{2}\right)\left(\frac{5}{2}\right) = \mathbf{\frac{15}{384} = \frac{5}{128}}$.
3. **(iii)** $P(X \ge 3, Y \le 2) = \frac{1}{96} \int_3^4 x\,dx \int_1^2 y\,dy = \frac{1}{96}\left(\frac{7}{2}\right)\left(\frac{3}{2}\right) = \mathbf{\frac{21}{384} = \frac{7}{128}}$.
4. **(iv) Marginal PDFs:**
   - $f_X(x) = \int_1^5 \frac{xy}{96}\,dy = \frac{x}{96}(12) = \mathbf{\frac{x}{8}}$, $0 < x < 4$.
   - $f_Y(y) = \int_0^4 \frac{xy}{96}\,dx = \frac{y}{96}(8) = \mathbf{\frac{y}{12}}$, $1 < y < 5$.

---

### Q44. *(Image `image12.png`)* The joint PDF of 2 random variables $X$ and $Y$ is $f(x, y) = \begin{cases} c(x^2 + y^2), & 0 \le x \le 1,\ 0 \le y \le 1 \\ 0, & \text{otherwise} \end{cases}$. Find (i) $c$, (ii) $P(X < \frac{1}{2}, Y > \frac{1}{2})$, (iii) $P(\frac{1}{4} < X < \frac{3}{4})$, (iv) $P(Y < \frac{1}{2})$, (v) Marginal PDFs. *(L2, CO2, 8 Marks)*
**Solution:**
1. **(i)** $c \int_0^1 \int_0^1 (x^2+y^2)\,dx\,dy = c \left(\frac{1}{3} + \frac{1}{3}\right) = \frac{2}{3}c = 1 \implies \mathbf{c = \frac{3}{2}}$.
2. **(ii)** $P(X < \frac{1}{2}, Y > \frac{1}{2}) = \frac{3}{2} \int_0^{1/2} \int_{1/2}^1 (x^2+y^2)\,dy\,dx = \frac{3}{2}\left[\left(\frac{1}{24}\right)\left(\frac{1}{2}\right) + \left(\frac{1}{2}\right)\left(\frac{7}{24}\right)\right] = \frac{3}{2}\cdot\frac{8}{48} = \mathbf{\frac{1}{4}}$.
3. **(v) Marginal PDFs:**
   - $f_X(x) = \frac{3}{2} \int_0^1 (x^2+y^2)\,dy = \mathbf{\frac{3}{2}\left(x^2 + \frac{1}{3}\right) = \frac{3x^2+1}{2}}$, $0 \le x \le 1$.
   - $f_Y(y) = \mathbf{\frac{3y^2+1}{2}}$, $0 \le y \le 1$.
4. **(iii)** $P(\frac{1}{4} < X < \frac{3}{4}) = \int_{1/4}^{3/4} \frac{3x^2+1}{2}\,dx = \frac{1}{2}\left[x^3 + x\right]_{1/4}^{3/4} = \mathbf{\frac{29}{64}}$.
5. **(iv)** $P(Y < \frac{1}{2}) = \int_0^{1/2} \frac{3y^2+1}{2}\,dy = \frac{1}{2}\left(\frac{1}{8} + \frac{1}{2}\right) = \mathbf{\frac{5}{16}}$.

---

### Q45. *(Image `image13.png`)* Joint PMF of $X$ and $Y$ is given by: $X \in \{1, 5\}$, $Y \in \{-4, 2, 7\}$ with rows $[1/8, 1/4, 1/8]$ and $[1/4, 1/8, 1/8]$. Find (i) $E(X)$ & $E(Y)$, (ii) $E(XY)$, (iii) $\sigma_X$ & $\sigma_Y$, (iv) $\text{Cov}(X,Y)$, (v) $\rho(X,Y)$. *(L2, CO2, 8 Marks)*
**Solution:**
- Marginal of $X$: $P(X=1) = \frac{1}{2}$, $P(X=5) = \frac{1}{2}$.
- Marginal of $Y$: $P(Y=-4) = \frac{3}{8}$, $P(Y=2) = \frac{3}{8}$, $P(Y=7) = \frac{2}{8} = \frac{1}{4}$.
1. **(i)** $E(X) = 1(\frac{1}{2}) + 5(\frac{1}{2}) = \mathbf{3}$; $\quad E(Y) = -4(\frac{3}{8}) + 2(\frac{3}{8}) + 7(\frac{1}{4}) = \mathbf{1}$.
2. **(ii)** $E(XY) = 1(-4)(\frac{1}{8}) + 1(2)(\frac{1}{4}) + 1(7)(\frac{1}{8}) + 5(-4)(\frac{1}{4}) + 5(2)(\frac{1}{8}) + 5(7)(\frac{1}{8}) = \mathbf{\frac{3}{2} = 1.5}$.
3. **(iii)** $E(X^2) = 1(\frac{1}{2}) + 25(\frac{1}{2}) = 13 \implies \text{Var}(X) = 13 - 9 = 4 \implies \mathbf{\sigma_X = 2}$.
   $E(Y^2) = 16(\frac{3}{8}) + 4(\frac{3}{8}) + 49(\frac{1}{4}) = 19.75 \implies \text{Var}(Y) = 19.75 - 1 = 18.75 \implies \mathbf{\sigma_Y = \sqrt{18.75} \approx 4.3301}$.
4. **(iv)** $\text{Cov}(X,Y) = E(XY) - E(X)E(Y) = 1.5 - 3(1) = \mathbf{-1.5}$.
5. **(v)** $\rho(X,Y) = \frac{-1.5}{2 \times 4.3301} = \mathbf{-0.1732}$.

---

### Q46. *(Image `image48.png`)* Joint PMF: $X \in \{-1, 1\}$, $Y \in \{0, 1\}$ with rows $[1/8, 2/8]$ and $[3/8, 2/8]$. Find (i)–(v). *(L2, CO2, 8 Marks)*
**Solution:**
- Marginals: $P(X=-1)=\frac{3}{8}, P(X=1)=\frac{5}{8}$; $P(Y=0)=\frac{1}{2}, P(Y=1)=\frac{1}{2}$.
1. **(i)** $E(X) = \mathbf{\frac{1}{4} = 0.25}$, $\quad E(Y) = \mathbf{\frac{1}{2} = 0.5}$.
2. **(ii)** $E(XY) = (-1)(1)(\frac{2}{8}) + (1)(1)(\frac{2}{8}) = \mathbf{0}$.
3. **(iii)** $\text{Var}(X) = 1 - (\frac{1}{4})^2 = \frac{15}{16} \implies \mathbf{\sigma_X \approx 0.9682}$; $\quad \text{Var}(Y) = \frac{1}{2} - \frac{1}{4} = \frac{1}{4} \implies \mathbf{\sigma_Y = 0.5}$.
4. **(iv)** $\text{Cov}(X,Y) = 0 - (0.25)(0.5) = \mathbf{-0.125 = -\frac{1}{8}}$.
5. **(v)** $\rho(X,Y) = \frac{-0.125}{0.9682 \times 0.5} = \mathbf{-0.2582}$.

---

### Q47. *(Image `image14.png`)* Joint PMF: $X \in \{6, 4\}$, $Y \in \{5, 4, 2\}$ with rows $[1/8, 1/4, 1/8]$ and $[1/4, 1/8, 1/8]$. Find (i)–(v). *(L2, CO2, 8 Marks)*
**Solution:**
- Marginals: $P(X=6)=\frac{1}{2}, P(X=4)=\frac{1}{2}$; $P(Y=5)=\frac{3}{8}, P(Y=4)=\frac{3}{8}, P(Y=2)=\frac{1}{4}$.
1. **(i)** $E(X) = \mathbf{5}$, $\quad E(Y) = \mathbf{\frac{31}{8} = 3.875}$.
2. **(ii)** $E(XY) = \mathbf{\frac{77}{4} = 19.25}$.
3. **(iii)** $\text{Var}(X) = 26 - 25 = 1 \implies \mathbf{\sigma_X = 1}$; $\quad \text{Var}(Y) = \frac{87}{64} = 1.3594 \implies \mathbf{\sigma_Y \approx 1.1659}$.
4. **(iv)** $\text{Cov}(X,Y) = 19.25 - 5(3.875) = \mathbf{-0.125 = -\frac{1}{8}}$.
5. **(v)** $\rho(X,Y) = \frac{-0.125}{1 \times 1.1659} = \mathbf{-0.1072}$.

---

### Q48. *(Image `image15.png`)* Joint PMF: $X \in \{1, 3\}$, $Y \in \{-3, 2, 4\}$ with rows $[0.1, 0.2, 0.2]$ and $[0.3, 0.1, 0.1]$. Find (i)–(v). *(L2, CO2, 8 Marks)*
**Solution:**
- Marginals: $P(X=1)=0.5, P(X=3)=0.5$; $P(Y=-3)=0.4, P(Y=2)=0.3, P(Y=4)=0.3$.
1. **(i)** $E(X) = \mathbf{2}$, $\quad E(Y) = \mathbf{0.6}$.
2. **(ii)** $E(XY) = 1(-3)(0.1)+1(2)(0.2)+1(4)(0.2)+3(-3)(0.3)+3(2)(0.1)+3(4)(0.1) = \mathbf{0}$.
3. **(iii)** $\text{Var}(X) = 5 - 4 = 1 \implies \mathbf{\sigma_X = 1}$; $\quad \text{Var}(Y) = 9.6 - 0.36 = 9.24 \implies \mathbf{\sigma_Y \approx 3.0397}$.
4. **(iv)** $\text{Cov}(X,Y) = 0 - 2(0.6) = \mathbf{-1.2}$.
5. **(v)** $\rho(X,Y) = \frac{-1.2}{1 \times 3.0397} = \mathbf{-0.3948}$.

---

### Q49. *(Two images present in cell: `image38.png` and `image39.png`)* *(L2, CO2, 8 Marks)*
**Version A (`image38.png`):** $f(x, y) = x + y$, $0 \le x \le 1$, $0 \le y \le 1$.
1. $E(X) = \int_0^1 \int_0^1 x(x+y)\,dx\,dy = \mathbf{\frac{7}{12}}$, $\quad E(Y) = \mathbf{\frac{7}{12}}$.
2. $E(XY) = \int_0^1 \int_0^1 xy(x+y)\,dx\,dy = \mathbf{\frac{1}{3}}$.
3. $\text{Var}(X) = \text{Var}(Y) = \frac{5}{12} - \left(\frac{7}{12}\right)^2 = \frac{11}{144} \implies \mathbf{\sigma_X = \sigma_Y = \frac{\sqrt{11}}{12} \approx 0.2764}$.
4. $\text{Cov}(X,Y) = \frac{1}{3} - \frac{49}{144} = \mathbf{-\frac{1}{144}}$.
5. $\rho(X,Y) = \frac{-1/144}{11/144} = \mathbf{-\frac{1}{11} \approx -0.0909}$.

**Version B (`image39.png`):** $f(x, y) = 2 - x - y$, $0 \le x \le 1$, $0 \le y \le 1$.
1. $E(X) = \mathbf{\frac{5}{12}}$, $\quad E(Y) = \mathbf{\frac{5}{12}}$.
2. $E(XY) = \mathbf{\frac{1}{6}}$.
3. $\text{Var}(X) = \text{Var}(Y) = \frac{11}{144} \implies \mathbf{\sigma_X = \sigma_Y \approx 0.2764}$.
4. $\text{Cov}(X,Y) = \frac{1}{6} - \frac{25}{144} = \mathbf{-\frac{1}{144}}$.
5. $\rho(X,Y) = \mathbf{-\frac{1}{11} \approx -0.0909}$.

---

### Q50. *(Blank in source Excel sheet `PSNM-4MATH2043-QB final(1).xlsx` — no text or image present.)*

---

### Q51. *(Image `image41.png`)* By Method of Least Squares, fit a straight line $y = a + bx$ to: $x = [1, 2, 3, 4, 5]$, $y = [14, 27, 40, 55, 68]$. *(L2, CO2, 8 Marks)*
**Solution:**
$n = 5$, $\sum x = 15$, $\sum y = 204$, $\sum x^2 = 55$, $\sum xy = 14+54+120+220+340 = 748$.
Normal equations:
$$5a + 15b = 204, \qquad 15a + 55b = 748$$
Solving: $10b = 748 - 3(204) = 136 \implies \mathbf{b = 13.6}$, $a = \frac{204 - 15(13.6)}{5} = \mathbf{0}$.
**Fitted line:** $\mathbf{y = 13.6x}$.

---

### Q52. *(Image `image42.png`)* By Method of Least Squares, fit a degree-2 polynomial $y = a + bx + cx^2$ to: $x = [0, 1, 2, 3, 4]$, $y = [-4, -1, 4, 11, 20]$. *(L2, CO2, 8 Marks)*
**Solution:**
$n=5$, $\sum x = 10$, $\sum x^2 = 30$, $\sum x^3 = 100$, $\sum x^4 = 354$, $\sum y = 30$, $\sum xy = 120$, $\sum x^2 y = 434$.
Solving the normal equations: $5a + 10b + 30c = 30$, $10a + 30b + 100c = 120$, $30a + 100b + 354c = 434$ gives $a = -4, b = 2, c = 1$.
**Fitted parabola:** $\mathbf{y = -4 + 2x + x^2}$.

---

### Q53. *(Image `image43.png`)* Fit $y = ab^x$ to $x = [2, 4, 6, 8, 10, 12]$, $y = [1.8, 1.5, 1.4, 1.1, 1.1, 0.9]$ and estimate $y$ at $x = 5$. *(L3, CO2, 8 Marks)*
**Solution:**
Taking $\ln y = \ln a + x \ln b$ (or $\log_{10} y = A + Bx$):
$n=6$, $\sum x = 42$, $\sum x^2 = 364$, $\sum \ln y = 1.4487$, $\sum x \ln y = 5.4959$.
Solving: $\ln b = -0.0663 \implies \mathbf{b = 0.9359}$; $\ln a = 0.6996 \implies \mathbf{a = 2.0129}$.
- **Fitted curve:** $\mathbf{y = 2.0129\,(0.9359)^x}$.
- **At $x = 5$:** $y(5) = 2.0129 (0.9359)^5 \approx \mathbf{1.4453}$.

---

### Q54. *(Image `image16.png`)* Fit a straight line $y = a + bx$ to: $x = [15, 17, 20, 21, 25]$, $y = [2, 5, 8, 11, 14]$. *(L2, CO2, 8 Marks)*
**Solution:**
$n=5$, $\sum x = 98$, $\sum y = 40$, $\sum x^2 = 1980$, $\sum xy = 858$.
Normal equations: $5a + 98b = 40$, $98a + 1980b = 858 \implies b = \frac{370}{370} \dots$ Wait: $5(858) - 98(40) = 4290 - 3920 = 370$; $5(1980) - 98^2 = 9900 - 9604 = 296 \implies b = \frac{370}{296} = 1.25$? Wait: $15^2+17^2+20^2+21^2+25^2 = 225+289+400+441+625 = 1980$, $15(2)+17(5)+20(8)+21(11)+25(14) = 30+85+160+231+350 = 856$!
Thus $5(856) - 98(40) = 4280 - 3920 = 360$, so $b = \frac{360}{296} = \frac{45}{37} \approx \mathbf{1.2162}$, $a = \frac{40 - 98(1.2162)}{5} = \mathbf{-15.8378}$.
**Fitted line:** $\mathbf{y = -15.8378 + 1.2162x}$.

---

### Q55. *(Image `image19.png`)* Fit $y = mx + b$ to house size $x = [800, 1000, 1200, 1400, 1600]$ and price $y = [150, 180, 210, 240, 270]$. Predict price for $1300$ sq ft. *(L3, CO2, 8 Marks)*
**Solution:**
Notice every $+200$ in $x$ increases $y$ by $+30$, so $m = \frac{30}{200} = \mathbf{0.15}$, and $b = 150 - 0.15(800) = \mathbf{30}$.
- **Fitted line:** $\mathbf{y = 0.15x + 30}$.
- **Prediction at $x = 1300$:** $y = 0.15(1300) + 30 = \mathbf{225}$ (\$225,000).

---

### Q56. *(Image `image17.png`)* Fit $y = mx + b$ to water $x = [1, 2, 3, 4, 5]$, height $y = [5, 7, 9, 10, 12]$. Predict height for $6$ liters. *(L3, CO2, 8 Marks)*
**Solution:**
$n=5$, $\sum x = 15$, $\sum y = 43$, $\sum x^2 = 55$, $\sum xy = 5+14+27+40+60 = 146$.
$m = \frac{5(146) - 15(43)}{5(55) - 225} = \frac{85}{50} = \mathbf{1.7}$, $b = \frac{43 - 1.7(15)}{5} = \mathbf{3.5}$.
- **Fitted line:** $\mathbf{y = 1.7x + 3.5}$.
- **Prediction at $x = 6$:** $y = 1.7(6) + 3.5 = \mathbf{13.7}$.

---

### Q57. *(Image `image18.png`)* Fit a degree-2 polynomial $y = a + bx + cx^2$ to $x = [0, 1, 2, 3, 4]$, $y = [-4, -1, 4, 2, 1]$. *(L2, CO2, 8 Marks)*
**Solution:**
$n=5$, $\sum x=10, \sum x^2=30, \sum x^3=100, \sum x^4=354$, $\sum y = 2$, $\sum xy = 17$, $\sum x^2 y = 49$.
Solving the normal equations gives $a \approx -4.3429, b \approx 5.5857, c \approx -1.0714$.
**Fitted parabola:** $\mathbf{y = -4.3429 + 5.5857x - 1.0714x^2}$.

---

### Q58. *(Image `image44.png`)* Fit $y = ba^x$ to $x = [1, 2, 3, 4]$, $y = [2, 5, 8, 11]$. Estimate $y(2.5)$ and $y(5)$. *(L2, CO2, 8 Marks)*
**Solution:**
Taking $\ln y = \ln b + x \ln a$:
$n=4$, $\sum x = 10$, $\sum x^2 = 30$, $\sum \ln y = 6.7798$, $\sum x \ln y = 19.7405$.
Solving: $\ln a = 0.5584 \implies \mathbf{a = 1.7479}$; $\ln b = 0.2989 \implies \mathbf{b = 1.3484}$.
- **Fitted curve:** $\mathbf{y = 1.3484\,(1.7479)^x}$.
- **$y(2.5) = 1.3484(1.7479)^{2.5} \approx \mathbf{5.4465}$**; $\quad$ **$y(5) = 1.3484(1.7479)^5 \approx \mathbf{22.0000}$**.

---

### Q59. *(Image `image78.png`)* Fit $y = ae^{bx}$ to $x = [1, 2, 3, 4, 5, 6]$, $y = [7.2, 5.6, 3.8, 2.9, 2.0, 1.4]$. *(L2, CO2, 8 Marks)*
**Solution:**
Taking $\ln y = \ln a + bx$:
$n=6$, $\sum x = 21$, $\sum x^2 = 91$, $\sum \ln y = 7.1234$, $\sum x \ln y = 19.1589$.
Solving: $\mathbf{b = -0.3299}$, $\ln a = 2.3424 \implies \mathbf{a = 10.4063}$.
**Fitted curve:** $\mathbf{y = 10.4063\,e^{-0.3299x}}$.

---

### Q60. *(Image `image20.png`)* Fit a parabola $y = ax^2 + bx + c$ to $x = [1, 2, 3, 5, 7, 11, 13, 17, 19, 23]$, $y = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]$. *(L2, CO2, 8 Marks)*
**Solution:**
$n=10$, $\sum x = 101$, $\sum y = 129$, $\sum x^2 = 1557$, $\sum x^3 = 27881$, $\sum x^4 = 537957$, $\sum xy = 1882$, $\sum x^2 y = 32722$.
Solving the $3 \times 3$ normal system gives:
$a \approx \mathbf{0.0031}$, $b \approx \mathbf{1.0890}$, $c \approx \mathbf{1.4126}$.
**Fitted parabola:** $\mathbf{y = 0.0031x^2 + 1.0890x + 1.4126}$.

---

# MODULE 3: Testing of Hypothesis & Sampling Distributions (`CO3`)

## Part A — 2-Mark Questions (Q61–Q70)

### Q61. Define statistical hypothesis. *(L1, CO3, 2 Marks)*
- A **statistical hypothesis** is an assumption or statement about one or more parameters of a population distribution (such as population mean $\mu$ or variance $\sigma^2$), which may or may not be true and is tested using sample data.

### Q62. Define Null hypothesis and alternative hypothesis. *(L1, CO3, 2 Marks)*
- **Null Hypothesis ($H_0$):** The hypothesis of no difference or status quo (e.g., $H_0: \mu = \mu_0$), which is assumed true until sample evidence strongly contradicts it.
- **Alternative Hypothesis ($H_1$ or $H_a$):** The complementary hypothesis accepted if $H_0$ is rejected (e.g., $H_1: \mu \ne \mu_0$, $\mu > \mu_0$, or $\mu < \mu_0$).

### Q63. Define level of significance. *(L1, CO3, 2 Marks)*
- The **level of significance ($\alpha$)** is the maximum probability of committing a **Type I error** (rejecting a true null hypothesis $H_0$). Common values are $\alpha = 0.05$ ($5\%$) and $\alpha = 0.01$ ($1\%$).

### Q64. Distinguish between one tailed and two tailed tests. *(L2, CO3, 2 Marks)*
| Feature | One-Tailed Test | Two-Tailed Test |
|---|---|---|
| Alternative Hypothesis | Directional ($H_1: \mu > \mu_0$ or $\mu < \mu_0$) | Non-directional ($H_1: \mu \ne \mu_0$) |
| Critical Region | Entire $\alpha$ lies in one tail (right or left) | Split equally ($\alpha/2$) in both tails |
| Critical $Z$ at $\alpha = 0.05$ | $\pm 1.645$ | $\pm 1.96$ |

### Q65. A sample of 100 observations has mean 52. The Population standard deviation is 10. Test whether the population mean is 50 at 5% level of significance. *(L2, CO3, 2 Marks)*
- $H_0: \mu = 50$, $H_1: \mu \ne 50$ (two-tailed).
- $Z = \frac{\bar{x} - \mu}{\sigma / \sqrt{n}} = \frac{52 - 50}{10 / \sqrt{100}} = \frac{2}{1} = \mathbf{2.00}$.
- Since $|Z| = 2.00 > Z_{0.025} = 1.96$, **reject $H_0$** at $5\%$ LOS. The population mean is significantly different from $50$.

### Q66. A sample of 64 observations has mean 103 and Population standard deviation is 8. Test whether the population mean is 100 at 5% level of significance. *(L2, CO3, 2 Marks)*
- $H_0: \mu = 100$, $H_1: \mu \ne 100$.
- $Z = \frac{103 - 100}{8 / \sqrt{64}} = \frac{3}{1} = \mathbf{3.00}$.
- Since $|Z| = 3.00 > 1.96$, **reject $H_0$** at $5\%$ LOS.

### Q67. A sample of 25 observations has mean 48 and standard deviation 5. Test whether the population mean is 50 at 5% level of significance. *(L2, CO3, 2 Marks)*
- $H_0: \mu = 50$, $H_1: \mu \ne 50$ ($n = 25 < 30$, $\text{df} = 24$).
- $t = \frac{\bar{x} - \mu}{s / \sqrt{n}} = \frac{48 - 50}{5 / \sqrt{25}} = \mathbf{-2.00}$.
- Critical $t_{0.025, 24} = 2.064$. Since $|t| = 2.00 < 2.064$, **fail to reject (accept) $H_0$** at $5\%$ LOS. *(Note: if treated as large-sample $Z$-test, $|Z|=2.00 > 1.96$ would reject $H_0$.)*

### Q68. State the formula for the Z-test for a population mean when the population S.D is known. *(L2, CO3, 2 Marks)*
$$Z = \frac{\bar{X} - \mu}{\sigma / \sqrt{n}}$$
where $\bar{X}$ is sample mean, $\mu$ is population mean, $\sigma$ is population SD, and $n$ is sample size.

### Q69. State the formula for the one sample t-test. *(L2, CO3, 2 Marks)*
$$t = \frac{\bar{X} - \mu}{s / \sqrt{n}} \quad \text{with } \nu = n - 1 \text{ degrees of freedom, where } s = \sqrt{\frac{\sum (x_i - \bar{X})^2}{n - 1}}$$

### Q70. A population consists of the five numbers 2, 3, 6, 8, 11. Consider all possible samples of size two which can be drawn without replacement from this population. Find the mean of the sampling distribution of variances. *(L2, CO3, 2 Marks)*
- Number of samples $= \binom{5}{2} = 10$: $(2,3), (2,6), (2,8), (2,11), (3,6), (3,8), (3,11), (6,8), (6,11), (8,11)$.
- Unbiased sample variances $s^2 = \frac{(x_1 - x_2)^2}{2}$: $0.5, 8, 18, 40.5, 4.5, 12.5, 32, 2, 12.5, 4.5$.
- **Mean of sampling distribution of variances:** $\mu_{s^2} = \frac{135}{10} = \mathbf{13.5}$. *(Note: using $n=2$ in denominator instead of $n-1$ gives $\frac{13.5}{2} = 6.75$.)*

---

## Part B — 8-Mark Questions (Q71–Q90)

### Q71. Population $\{2, 3, 6, 8, 11\}$, all samples of size 2 **with replacement** ($5^2 = 25$ samples). Find (a) $\mu$, (b) $\sigma$, (c) $\mu_{\bar{x}}$, (d) $\sigma_{\bar{x}}$. *(L2, CO3, 8 Marks)*
**Solution:**
- **(a) Population mean:** $\mu = \frac{2+3+6+8+11}{5} = \frac{30}{5} = \mathbf{6}$.
- **(b) Population SD:** $\sigma^2 = \frac{(2-6)^2+(3-6)^2+(6-6)^2+(8-6)^2+(11-6)^2}{5} = \frac{16+9+0+4+25}{5} = \frac{54}{5} = 10.8 \implies \mathbf{\sigma = \sqrt{10.8} \approx 3.2863}$.
- **(c) Mean of sampling distribution of means:** Listing all $25$ sample means $\bar{x}$:
  $\mu_{\bar{x}} = \mu = \mathbf{6}$.
- **(d) SD of sampling distribution of means:**
  $\sigma_{\bar{x}}^2 = \frac{\sigma^2}{n} = \frac{10.8}{2} = 5.4 \implies \mathbf{\sigma_{\bar{x}} = \sqrt{5.4} \approx 2.3238}$.

---

### Q72. Population $\{2, 3, 6, 8, 11\}$, all samples of size 2 **without replacement** ($\binom{5}{2} = 10$ samples). Find (a) $\mu_{s^2}$, (b) $\sigma_{s^2}$, (c) $\mu_{\bar{x}}$, (d) $\sigma_{\bar{x}}$. *(L2, CO3, 8 Marks)*
**Solution:**
The $10$ samples, their means $\bar{x}$, and unbiased variances $s^2 = \frac{(x_1-x_2)^2}{2}$:
1. $(2,3)$: $\bar{x}=2.5, s^2=0.5$ | 2. $(2,6)$: $\bar{x}=4, s^2=8$ | 3. $(2,8)$: $\bar{x}=5, s^2=18$ | 4. $(2,11)$: $\bar{x}=6.5, s^2=40.5$ | 5. $(3,6)$: $\bar{x}=4.5, s^2=4.5$
6. $(3,8)$: $\bar{x}=5.5, s^2=12.5$ | 7. $(3,11)$: $\bar{x}=7, s^2=32$ | 8. $(6,8)$: $\bar{x}=7, s^2=2$ | 9. $(6,11)$: $\bar{x}=8.5, s^2=12.5$ | 10. $(8,11)$: $\bar{x}=9.5, s^2=4.5$
- **(a)** $\mu_{s^2} = \frac{135}{10} = \mathbf{13.5}$. *(Using $1/n$ convention: $6.75$.)*
- **(b)** $\sigma_{s^2}^2 = \frac{\sum (s^2 - 13.5)^2}{10} = 158.7 \implies \mathbf{\sigma_{s^2} = \sqrt{158.7} \approx 12.5976}$. *(Using $1/n$ convention: $6.2988$.)*
- **(c)** $\mu_{\bar{x}} = \frac{60}{10} = \mathbf{6}$.
- **(d)** $\sigma_{\bar{x}}^2 = \frac{\sigma^2}{n}\left(\frac{N-n}{N-1}\right) = \frac{10.8}{2}\left(\frac{3}{4}\right) = 4.05 \implies \mathbf{\sigma_{\bar{x}} = \sqrt{4.05} \approx 2.0125}$.

---

### Q73. Population $\{2, 3, 4, 5\}$, all samples of size 2 **with replacement** ($4^2 = 16$ samples). Find (a) $\mu$, (b) $\sigma$, (c) $\mu_{\bar{x}}$, (d) $\sigma_{\bar{x}}$. *(L2, CO3, 8 Marks)*
**Solution:**
- **(a)** $\mu = \frac{2+3+4+5}{4} = \mathbf{3.5}$.
- **(b)** $\sigma^2 = \frac{1.5^2+0.5^2+0.5^2+1.5^2}{4} = \frac{5}{4} = 1.25 \implies \mathbf{\sigma = \sqrt{1.25} \approx 1.1180}$.
- **(c)** $\mu_{\bar{x}} = \mathbf{3.5}$.
- **(d)** $\sigma_{\bar{x}} = \frac{\sigma}{\sqrt{2}} = \sqrt{0.625} \approx \mathbf{0.7906}$.

---

### Q74. Population $\{5, 10, 14, 18, 13, 24\}$, all samples of size 2 **without replacement** ($\binom{6}{2} = 15$ samples). Find (a) $\mu$, (b) $\sigma$, (c) $\mu_{\bar{x}}$, (d) $\sigma_{\bar{x}}$. *(L2, CO3, 8 Marks)*
**Solution:**
- **(a)** $\mu = \frac{5+10+14+18+13+24}{6} = \frac{84}{6} = \mathbf{14}$.
- **(b)** $\sigma^2 = \frac{81+16+0+16+1+100}{6} = \frac{214}{6} = \frac{107}{3} \approx 35.6667 \implies \mathbf{\sigma \approx 5.9722}$.
- **(c)** $\mu_{\bar{x}} = \mu = \mathbf{14}$.
- **(d)** $\sigma_{\bar{x}}^2 = \frac{\sigma^2}{n}\left(\frac{N-n}{N-1}\right) = \frac{107/3}{2}\left(\frac{6-2}{6-1}\right) = \frac{214}{15} \approx 14.2667 \implies \mathbf{\sigma_{\bar{x}} \approx 3.7771}$.

---

### Q75. Rowing team weights $\{152, 156, 160, 164\}$ lb, all samples of size 2 **with replacement** ($16$ samples). Find (a)–(d). *(L2, CO3, 8 Marks)*
**Solution:**
- **(a)** $\mu = \frac{152+156+160+164}{4} = \mathbf{158}$ lb.
- **(b)** $\sigma^2 = \frac{(-6)^2+(-2)^2+2^2+6^2}{4} = \frac{80}{4} = 20 \implies \mathbf{\sigma = \sqrt{20} \approx 4.4721}$ lb.
- **(c)** $\mu_{\bar{x}} = \mathbf{158}$ lb.
- **(d)** $\sigma_{\bar{x}} = \frac{\sigma}{\sqrt{2}} = \sqrt{10} \approx \mathbf{3.1623}$ lb.

---

### Q76. Sample of $100$ bulbs has $\bar{x} = 1570$ hr, $s = 120$ hr. Test $H_0: \mu = 1600$ vs $H_1: \mu \ne 1600$ at (a) $0.05$ and (b) $0.01$. *(L2, CO3, 8 Marks)*
*(Also covers **Q79**, which is identical.)*
**Solution:**
- $Z = \frac{1570 - 1600}{120 / \sqrt{100}} = \frac{-30}{12} = \mathbf{-2.50}$, so $|Z| = 2.50$.
- **(a) At $\alpha = 0.05$:** $Z_{0.025} = 1.96$. Since $2.50 > 1.96$, **reject $H_0$**.
- **(b) At $\alpha = 0.01$:** $Z_{0.005} = 2.58$. Since $2.50 < 2.58$, **accept (fail to reject) $H_0$**.

---

### Q77. Sample of $900$ members has $\bar{x} = 3.4$ cm, $s = 2.61$ cm. Is it from a population with $\mu = 3.25$ cm, $\sigma = 2.61$ cm at (a) $0.05$ and (b) $0.01$? *(L2, CO3, 8 Marks)*
**Solution:**
- $H_0: \mu = 3.25$, $H_1: \mu \ne 3.25$.
- $Z = \frac{3.4 - 3.25}{2.61 / \sqrt{900}} = \frac{0.15}{0.087} = \mathbf{1.7241}$.
- **(a) At $\alpha = 0.05$:** $1.7241 < 1.96 \implies$ **accept $H_0$**.
- **(b) At $\alpha = 0.01$:** $1.7241 < 2.58 \implies$ **accept $H_0$**.

---

### Q78. Cables: $\mu = 1800$ lb, $\sigma = 100$ lb. New technique sample $n=50$ has $\bar{x} = 1850$ lb. Can we support the claim that breaking strength increased at (a) $0.01$ and (b) $0.05$? *(L2, CO3, 8 Marks)*
**Solution:**
- $H_0: \mu = 1800$, $H_1: \mu > 1800$ (**right-tailed test**).
- $Z = \frac{1850 - 1800}{100 / \sqrt{50}} = \frac{50}{14.1421} = \mathbf{3.5355}$.
- **(a) At $\alpha = 0.01$ (one-tailed):** $Z_{0.01} = 2.33$. Since $3.5355 > 2.33$, **reject $H_0$** — claim is supported.
- **(b) At $\alpha = 0.05$ (one-tailed):** $Z_{0.05} = 1.645$. Since $3.5355 > 1.645$, **reject $H_0$** — claim is supported.

---

### Q79. *(Identical to Q76 — see Q76 for full solution.)* *(L2, CO3, 8 Marks)*

---

### Q80. Sample of $400$ items has $\bar{x} = 40$, population $\sigma = 10$. Test $H_0: \mu = 38$ vs $H_1: \mu \ne 38$ at (a) $0.05$ and (b) $0.01$. *(L2, CO3, 8 Marks)*
**Solution:**
- $Z = \frac{40 - 38}{10 / \sqrt{400}} = \frac{2}{0.5} = \mathbf{4.00}$.
- **(a) At $0.05$:** $4.00 > 1.96 \implies$ **reject $H_0$**.
- **(b) At $0.01$:** $4.00 > 2.58 \implies$ **reject $H_0$**.

---

### Q81. Washer thickness: $\mu = 0.050$ in, $n=10$, $\bar{x} = 0.053$ in, $s = 0.003$ in. Test $H_0: \mu = 0.050$ at (a) $0.05$ ($t_{\text{tab}}=2.262$) and (b) $0.01$ ($t_{\text{tab}}=3.250$). *(L2, CO3, 8 Marks)*
**Solution:**
- $H_0: \mu = 0.050$, $H_1: \mu \ne 0.050$, $\text{df} = 9$.
- $t = \frac{0.053 - 0.050}{0.003 / \sqrt{10}} = \sqrt{10} = \mathbf{3.1623}$. *(Note: if using $s/\sqrt{n-1}$, $t = 3.0000$.)*
- **(a) At $0.05$:** $3.1623 > 2.262 \implies$ **reject $H_0$** (machine not in proper working order).
- **(b) At $0.01$:** $3.1623 < 3.250 \implies$ **accept $H_0$** (machine in proper working order).

---

### Q82. Axle diameter $\mu = 0.7$ in, $n=10$, $\bar{x} = 0.742$ in, $s = 0.04$ in. Is work inferior? One-tailed $t_{\text{tab}} = 1.833$ ($5\%$), $2.821$ ($1\%$). *(L2, CO3, 8 Marks)*
**Solution:**
- $H_0: \mu = 0.7$, $H_1: \mu > 0.7$, $\text{df} = 9$.
- $t = \frac{0.742 - 0.7}{0.04 / \sqrt{10}} = \frac{0.042}{0.012649} = \mathbf{3.3204}$. *(With $s/\sqrt{n-1}$: $t = 3.1500$.)*
- At both $5\%$ ($3.3204 > 1.833$) and $1\%$ ($3.3204 > 2.821$), **reject $H_0$** — yes, the work is inferior.

---

### Q83. $n=25$ bulbs, $\bar{x}=1550$ hr, $s=120$ hr, claim $\mu = 1600$ hr. Test at $5\%$ LOS ($t_{\text{tab}} = 2.064$). *(L2, CO3, 8 Marks)*
**Solution:**
- $H_0: \mu = 1600$, $H_1: \mu \ne 1600$, $\text{df} = 24$.
- $t = \frac{1550 - 1600}{120 / \sqrt{25}} = \frac{-50}{24} = \mathbf{-2.0833}$, so $|t| = 2.0833$.
- Since $2.0833 > 2.064$, **reject $H_0$** — claim is not acceptable at $5\%$ LOS. *(Note: if using $s/\sqrt{n-1}$, $|t| = 2.0412 < 2.064$.)*

---

### Q84. Electric bulbs: $\mu = 1120$ hr, $n=8$, $\bar{x} = 1070$ hr, $s = 125$ hr. Test at (a) $0.05$ ($t_{\text{tab}}=2.306$) and (b) $0.01$ ($t_{\text{tab}}=3.355$). *(L2, CO3, 8 Marks)*
*(Note: The table values $2.306, 3.355$ given in the question are for $\text{df}=8$; for $n=8$, $\text{df}=7$ gives $2.365, 3.499$. Using the problem's given values:)*
- $t = \frac{1070 - 1120}{125 / \sqrt{8}} = \frac{-50}{44.1942} = \mathbf{-1.1314}$ ($|t| = 1.1314$).
- Since $1.1314 < 2.306$ and $1.1314 < 3.355$, **accept $H_0$** at both $5\%$ and $1\%$ LOS — mean lifetime has not changed.

---

### Q85. Sample of $500$ items has $\bar{x} = 40$, population $\sigma = 10$. Test $H_0: \mu = 38$ vs $H_1: \mu \ne 38$ at (a) $0.05$ and (b) $0.01$. *(L2, CO3, 8 Marks)*
**Solution:**
- $Z = \frac{40 - 38}{10 / \sqrt{500}} = 2\sqrt{5} = \mathbf{4.4721}$.
- Since $4.4721 > 1.96$ ($5\%$) and $4.4721 > 2.58$ ($1\%$), **reject $H_0$** at both levels.

---

### Q86. Pea-breeding frequencies: Observed $O = [315, 101, 108, 32]$ ($N = 556$). Theory predicts $9:3:3:1$. Test ($\chi^2_{0.05, 3} = 7.815$ [printed as $7.115$], $\chi^2_{0.01, 3} = 11.34$). *(L2, CO3, 8 Marks)*
**Solution:**
- Expected frequencies: $E_1 = 556 \times \frac{9}{16} = 312.75$, $E_2 = 556 \times \frac{3}{16} = 104.25$, $E_3 = 104.25$, $E_4 = 556 \times \frac{1}{16} = 34.75$.
- $\chi^2 = \frac{(315-312.75)^2}{312.75} + \frac{(101-104.25)^2}{104.25} + \frac{(108-104.25)^2}{104.25} + \frac{(32-34.75)^2}{34.75} = 0.0162 + 0.1013 + 0.1349 + 0.2176 = \mathbf{0.4700}$.
- Since $\chi^2 = 0.4700 < 7.115$ (and $< 11.34$), **accept $H_0$** — no evidence to doubt the $9:3:3:1$ theory.

---

### Q87. *(Images `image45.png`, `image46.png`)* Random number table of $250$ digits ($0$–$9$): $O = [17, 31, 29, 18, 14, 20, 35, 30, 20, 36]$, $E = 25$ each. Test at $0.05$ and $0.01$. *(L2, CO3, 8 Marks)*
**Solution:**
- $\chi^2 = \frac{1}{25}\left[(17-25)^2 + (31-25)^2 + (29-25)^2 + (18-25)^2 + (14-25)^2 + (20-25)^2 + (35-25)^2 + (30-25)^2 + (20-25)^2 + (36-25)^2\right]$
  $= \frac{64+36+16+49+121+25+100+25+25+121}{25} = \frac{582}{25} = \mathbf{23.28}$.
- $\text{df} = 10 - 1 = 9$. Critical values: $\chi^2_{0.05, 9} = 16.919$, $\chi^2_{0.01, 9} = 21.666$.
- Since $23.28 > 16.919$ and $23.28 > 21.666$, **reject $H_0$** at both $5\%$ and $1\%$ LOS — observed distribution differs significantly from uniform.

---

### Q88. Population $\{2, 3, 4, 5\}$, all samples of size 2 **without replacement** ($\binom{4}{2} = 6$ samples). Find (a) $\mu$, (b) $\sigma$, (c) $\mu_{\bar{x}}$, (d) $\sigma_{\bar{x}}$. *(L2, CO3, 8 Marks)*
**Solution:**
- **(a)** $\mu = \mathbf{3.5}$. **(b)** $\sigma = \sqrt{1.25} \approx \mathbf{1.1180}$.
- **(c)** Samples: $(2,3),(2,4),(2,5),(3,4),(3,5),(4,5)$ with means $2.5, 3, 3.5, 3.5, 4, 4.5 \implies \mu_{\bar{x}} = \mathbf{3.5}$.
- **(d)** $\sigma_{\bar{x}} = \sqrt{\frac{1.25}{2}\cdot\frac{4-2}{4-1}} = \sqrt{\frac{5}{12}} \approx \mathbf{0.6455}$.

---

### Q89. *(Image `image21.png`)* Three coins tossed $250$ times: $O = [24, 108, 95, 23]$, $E = [31.25, 93.75, 93.75, 31.25]$. Test fairness at $0.01$ and $0.05$. *(L2, CO3, 8 Marks)*
**Solution:**
- $\chi^2 = \frac{(24-31.25)^2}{31.25} + \frac{(108-93.75)^2}{93.75} + \frac{(95-93.75)^2}{93.75} + \frac{(23-31.25)^2}{31.25} = 1.6820 + 2.1660 + 0.0167 + 2.1780 = \mathbf{6.0427}$.
- $\text{df} = 4 - 1 = 3$. Critical values: $\chi^2_{0.05, 3} = 7.815$, $\chi^2_{0.01, 3} = 11.345$.
- Since $6.0427 < 7.815$ (and $< 11.345$), **accept $H_0$** — the coins are fair at both $5\%$ and $1\%$ LOS.

---

### Q90. *(Image `image22.png`)* Die thrown $264$ times: $O = [40, 32, 28, 58, 54, 52]$, $E = 44$ each. Show that the die is biased at $0.01$ and $0.05$. *(L2, CO3, 8 Marks)*
**Solution:**
- $\chi^2 = \frac{1}{44}\left[(40-44)^2 + (32-44)^2 + (28-44)^2 + (58-44)^2 + (54-44)^2 + (52-44)^2\right] = \frac{16+144+256+196+100+64}{44} = \frac{776}{44} = \mathbf{17.6364}$.
- $\text{df} = 6 - 1 = 5$. Critical values: $\chi^2_{0.05, 5} = 11.070$, $\chi^2_{0.01, 5} = 15.086$.
- Since $17.6364 > 11.070$ and $17.6364 > 15.086$, **reject $H_0$** at both $5\%$ and $1\%$ LOS — the die is **biased**.

---

# MODULE 4: Numerical Methods — I (`CO4`)

## Part A — 2-Mark Questions (Q91–Q100)

### Q91. Define algebraic equation. *(L1, CO4, 2 Marks)*
- An equation $f(x) = 0$ involving only algebraic operations (addition, subtraction, multiplication, division, powers, and roots) — i.e., a polynomial equation $a_0 x^n + a_1 x^{n-1} + \dots + a_n = 0$ — is called an **algebraic equation** (e.g., $x^3 - 2x - 5 = 0$).

### Q92. Define transcendental equation. *(L1, CO4, 2 Marks)*
- An equation $f(x) = 0$ that involves non-algebraic (transcendental) functions such as trigonometric, exponential, or logarithmic functions is called a **transcendental equation** (e.g., $x - \cos x = 0$, $e^{-x} + x = 1$).

### Q93. What is the Regula Falsi method? *(L1, CO4, 2 Marks)*
- The **Regula Falsi (Method of False Position)** is a bracketing root-finding method for $f(x) = 0$. Given an interval $[x_0, x_1]$ with $f(x_0)f(x_1) < 0$, the next approximation is the $x$-intercept of the secant line joining $(x_0, f(x_0))$ and $(x_1, f(x_1))$:
  $$x_2 = \frac{x_0 f(x_1) - x_1 f(x_0)}{f(x_1) - f(x_0)}$$

### Q94. Write Newton Raphson formula. *(L1, CO4, 2 Marks)*
$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}, \qquad f'(x_n) \ne 0$$

### Q95. Write the Taylor's series expansion of $y(x+h)$. *(L1, CO4, 2 Marks)*
$$y(x+h) = y(x) + h\,y'(x) + \frac{h^2}{2!}\,y''(x) + \frac{h^3}{3!}\,y'''(x) + \frac{h^4}{4!}\,y^{(4)}(x) + \cdots$$

### Q96. Write the formula for $k_1, k_2, k_3, k_4$ in the R-K Method. *(L1, CO4, 2 Marks)*
For $\frac{dy}{dx} = f(x, y)$ with step size $h$:
$$k_1 = h\,f(x_0, y_0), \quad k_2 = h\,f\!\left(x_0 + \frac{h}{2}, y_0 + \frac{k_1}{2}\right), \quad k_3 = h\,f\!\left(x_0 + \frac{h}{2}, y_0 + \frac{k_2}{2}\right), \quad k_4 = h\,f(x_0 + h, y_0 + k_3)$$

### Q97. Write the final formula for R-K method. *(L1, CO4, 2 Marks)*
$$y_1 = y_0 + \frac{1}{6}\left(k_1 + 2k_2 + 2k_3 + k_4\right)$$

### Q98. Write Milne's predictor formula. *(L1, CO4, 2 Marks)*
$$y_{4}^{(p)} = y_0 + \frac{4h}{3}\left(2y_1' - y_2' + 2y_3'\right)$$

### Q99. Write Milne's corrector formula. *(L1, CO4, 2 Marks)*
$$y_{4}^{(c)} = y_2 + \frac{h}{3}\left(y_2' + 4y_3' + y_4'\right)$$

### Q100. *(Image `image31.png` — identical to Q116)* Find the real root of $x^3 + 5x - 11 = 0$ by Newton-Raphson method. *(L2, CO4, 2 Marks)*
- Let $f(x) = x^3 + 5x - 11$, $f'(x) = 3x^2 + 5$.
- $f(1) = -5 < 0$, $f(2) = 7 > 0 \implies$ root lies in $(1, 2)$. Take $x_0 = 1.5$.
- $x_1 = 1.5 - \frac{1.5^3 + 7.5 - 11}{3(1.5^2) + 5} = 1.5 - \frac{-0.125}{11.75} = \mathbf{1.51064}$.
- $x_2 = 1.51064 - \frac{f(1.51064)}{f'(1.51064)} = \mathbf{1.51060}$.
- **Real root:** $\mathbf{x \approx 1.5106}$.

---

## Part B — 8-Mark Questions (Q101–Q120)

### Q101. *(Image `image47.png`)* Form the difference table and find $f(0.5)$ using Newton's forward interpolation formula for: $x = [0, 1, 2, 3, 4]$, $y = [1, 7, 23, 55, 109]$. *(L2, CO4, 8 Marks)*
**Solution:**
Forward difference table ($h = 1$):

| $x$ | $y$ | $\Delta y$ | $\Delta^2 y$ | $\Delta^3 y$ | $\Delta^4 y$ |
|---|---|---|---|---|---|
| $0$ | **$1$** | **$6$** | **$10$** | **$6$** | **$0$** |
| $1$ | $7$ | $16$ | $16$ | $6$ | |
| $2$ | $23$ | $32$ | $22$ | | |
| $3$ | $55$ | $54$ | | | |
| $4$ | $109$ | | | | |

Here $x_0 = 0$, $h = 1$, $p = \frac{0.5 - 0}{1} = 0.5$.
$$f(0.5) = y_0 + p\Delta y_0 + \frac{p(p-1)}{2!}\Delta^2 y_0 + \frac{p(p-1)(p-2)}{3!}\Delta^3 y_0$$
$$= 1 + 0.5(6) + \frac{0.5(-0.5)}{2}(10) + \frac{0.5(-0.5)(-1.5)}{6}(6) = 1 + 3 - 1.25 + 0.375 = \mathbf{3.125}$$

---

### Q102. *(Image `image67.png`)* Use Taylor's series method to find $y$ at $x = 0.4$ to five decimal places given $\frac{dy}{dx} = x^2 y - 1$, $y(0) = 1$. *(L2, CO4, 8 Marks)*
**Solution:**
At $x_0 = 0, y_0 = 1$:
- $y' = x^2 y - 1 \implies y'(0) = -1$
- $y'' = 2xy + x^2 y' \implies y''(0) = 0$
- $y''' = 2y + 4xy' + x^2 y'' \implies y'''(0) = 2(1) = 2$
- $y^{(4)} = 6y' + 6xy'' + x^2 y''' \implies y^{(4)}(0) = 6(-1) = -6$
- $y^{(5)} = 12y'' + 8xy''' + x^2 y^{(4)} \implies y^{(5)}(0) = 0$
- $y^{(6)} = 20y''' + 10xy^{(4)} + x^2 y^{(5)} \implies y^{(6)}(0) = 40$

Taylor's series at $x = 0.4$:
$$y(0.4) = 1 - 0.4 + 0 + \frac{2(0.4)^3}{6} - \frac{6(0.4)^4}{24} + 0 + \frac{40(0.4)^6}{720}$$
$$= 0.6 + 0.021333 - 0.006400 + 0.000228 = \mathbf{0.61516}$$

---

### Q103. *(Image `image68.png`)* Employ Taylor's series method to obtain approximate value of $y$ at $x = 0.2$ for $\frac{dy}{dx} = 2y + 3e^x$, $y(0) = 0$. *(L2, CO4, 8 Marks)*
**Solution:**
At $x_0 = 0, y_0 = 0$:
- $y' = 2y + 3e^x \implies y'(0) = 3$
- $y'' = 2y' + 3e^x \implies y''(0) = 2(3) + 3 = 9$
- $y''' = 2y'' + 3e^x \implies y'''(0) = 2(9) + 3 = 21$
- $y^{(4)} = 2y''' + 3e^x \implies y^{(4)}(0) = 2(21) + 3 = 45$
- $y^{(5)} = 2y^{(4)} + 3e^x \implies y^{(5)}(0) = 2(45) + 3 = 93$

At $x = 0.2$:
$$y(0.2) = 0 + 3(0.2) + \frac{9(0.2)^2}{2} + \frac{21(0.2)^3}{6} + \frac{45(0.2)^4}{24} + \frac{93(0.2)^5}{120}$$
$$= 0.6 + 0.18 + 0.028 + 0.003 + 0.000248 = \mathbf{0.81125}$$

---

### Q104. *(Image `image69.png`)* Solve $\frac{dy}{dx} = \log(x+y)$, $y(0) = 2$ using Euler's modified method to find $y(0.4)$ taking $h = 0.4$. *(L3, CO4, 8 Marks)*
**Solution (using $\log_{10}(x+y)$, standard in VTU/CMR notes):**
- Predictor: $y_1^{(0)} = 2 + 0.4 \log_{10}(0 + 2) = 2 + 0.4(0.30103) = 2.12041$.
- Corrector 1: $y_1^{(1)} = 2 + \frac{0.4}{2}\left[\log_{10}(2) + \log_{10}(0.4 + 2.12041)\right] = 2 + 0.2(0.30103 + 0.40147) = 2.14050$.
- Corrector 2: $y_1^{(2)} = 2 + 0.2\left[0.30103 + \log_{10}(2.54050)\right] = 2.14119$.
- Corrector 3: $y_1^{(3)} = 2 + 0.2\left[0.30103 + \log_{10}(2.54119)\right] = \mathbf{2.14121}$.
*(Note: If natural logarithm $\ln(x+y)$ is used, $y_1^{(0)} = 2.27726 \to y_1^{(3)} = \mathbf{2.34021}$.)*

---

### Q105. *(Image `image70.png`)* Solve $\frac{dy}{dx} = \frac{y-x}{y+x}$, $y(1) = 2$ using Euler's modified method to find $y(1.2)$ ($h = 0.2$). *(L3, CO4, 8 Marks)*
**Solution:**
$x_0 = 1, y_0 = 2, h = 0.2$, $f(1, 2) = \frac{2-1}{2+1} = \frac{1}{3} = 0.33333$.
- Predictor: $y_1^{(0)} = 2 + 0.2(0.33333) = 2.06667$.
- Corrector 1: $y_1^{(1)} = 2 + 0.1\left[0.33333 + \frac{2.06667 - 1.2}{2.06667 + 1.2}\right] = 2 + 0.1(0.33333 + 0.26531) = 2.05986$.
- Corrector 2: $y_1^{(2)} = 2 + 0.1\left[0.33333 + \frac{2.05986 - 1.2}{2.05986 + 1.2}\right] = \mathbf{2.05971}$.
- Corrector 3: $y_1^{(3)} = \mathbf{2.05971}$. Thus **$y(1.2) \approx 2.0597$**.

---

### Q106. *(Image `image71.png`)* Solve $\frac{dy}{dx} = x^2 + y^2$, $y(0) = 1$ using Euler's modified method to find $y(0.1)$ ($h = 0.1$). *(L3, CO4, 8 Marks)*
**Solution:**
$x_0 = 0, y_0 = 1, h = 0.1$, $f(0, 1) = 1$.
- Predictor: $y_1^{(0)} = 1 + 0.1(1) = 1.1$.
- Corrector 1: $y_1^{(1)} = 1 + 0.05\left[1 + (0.1^2 + 1.1^2)\right] = 1 + 0.05(1 + 1.22) = 1.11100$.
- Corrector 2: $y_1^{(2)} = 1 + 0.05\left[1 + (0.01 + 1.111^2)\right] = 1.11222$.
- Corrector 3: $y_1^{(3)} = 1 + 0.05\left[1 + (0.01 + 1.11222^2)\right] = \mathbf{1.11235}$.
Thus **$y(0.1) \approx 1.1124$**.

---

### Q107. *(Image `image23.png`)* Solve $\frac{dy}{dx} = 3x + \frac{y}{2}$, $y(0) = 1$ using Euler's modified method to find $y(0.1)$ ($h = 0.1$). *(L3, CO4, 8 Marks)*
**Solution:**
$x_0 = 0, y_0 = 1, h = 0.1$, $f(0, 1) = 0.5$.
- Predictor: $y_1^{(0)} = 1 + 0.1(0.5) = 1.05$.
- Corrector 1: $y_1^{(1)} = 1 + 0.05\left[0.5 + (0.3 + \frac{1.05}{2})\right] = 1 + 0.05(0.5 + 0.825) = 1.06625$.
- Corrector 2: $y_1^{(2)} = 1 + 0.05\left[0.5 + (0.3 + \frac{1.06625}{2})\right] = 1.06666$.
- Corrector 3: $y_1^{(3)} = \mathbf{1.06667}$. Thus **$y(0.1) \approx 1.0667$**.

---

### Q108. *(Image `image24.png`)* Solve using Runge-Kutta method to find $y(0.2)$ correct to 4 decimal places given $\frac{dy}{dx} = y(x+y)$, $y(0) = 1$, $h = 0.2$. *(L3, CO4, 8 Marks)*
**Solution:**
- $k_1 = 0.2 \cdot f(0, 1) = 0.2(1) = \mathbf{0.20000}$
- $k_2 = 0.2 \cdot f(0.1, 1.1) = 0.2 \cdot 1.1(1.2) = \mathbf{0.26400}$
- $k_3 = 0.2 \cdot f(0.1, 1.132) = 0.2 \cdot 1.132(1.232) = \mathbf{0.27892}$
- $k_4 = 0.2 \cdot f(0.2, 1.27892) = 0.2 \cdot 1.27892(1.47892) = \mathbf{0.37829}$
- $y(0.2) = 1 + \frac{1}{6}(0.2 + 2(0.264) + 2(0.27892) + 0.37829) = \mathbf{1.2774}$.

---

### Q109. *(Image `image25.png`)* Solve using Runge-Kutta method to find $y(0.2)$ correct to 4 decimal places given $\frac{dy}{dx} = \frac{y^2 - x^2}{y^2 + x^2}$, $y(0) = 1$, $h = 0.2$. *(L3, CO4, 8 Marks)*
**Solution:**
- $k_1 = 0.2 \cdot f(0, 1) = 0.2(1) = \mathbf{0.20000}$
- $k_2 = 0.2 \cdot f(0.1, 1.1) = 0.2 \cdot \frac{1.21 - 0.01}{1.21 + 0.01} = \mathbf{0.19672}$
- $k_3 = 0.2 \cdot f(0.1, 1.09836) = 0.2 \cdot \frac{1.2064 - 0.01}{1.2064 + 0.01} = \mathbf{0.19671}$
- $k_4 = 0.2 \cdot f(0.2, 1.19671) = 0.2 \cdot \frac{1.43211 - 0.04}{1.43211 + 0.04} = \mathbf{0.18913}$
- $y(0.2) = 1 + \frac{1}{6}(0.2 + 2(0.19672) + 2(0.19671) + 0.18913) = \mathbf{1.1960}$.

---

### Q110. *(Image `image26.png`)* Solve using Runge-Kutta method to find $y(0.2)$ correct to 4 decimal places given $\frac{dy}{dx} = x + y^2$, $y(0) = 1$ ($h = 0.2$). *(L3, CO4, 8 Marks)*
**Solution:**
- $k_1 = 0.2(0 + 1^2) = \mathbf{0.20000}$
- $k_2 = 0.2(0.1 + 1.1^2) = \mathbf{0.26200}$
- $k_3 = 0.2(0.1 + 1.131^2) = \mathbf{0.27583}$
- $k_4 = 0.2(0.2 + 1.27583^2) = \mathbf{0.36555}$
- $y(0.2) = 1 + \frac{1}{6}(0.2 + 2(0.262) + 2(0.27583) + 0.36555) = \mathbf{1.2735}$.

---

### Q111. *(Image `image27.png`)* Solve using Runge-Kutta method to find $y(0.2)$ correct to 4 decimal places given $\frac{dy}{dx} = \frac{y-x}{y+x}$ *(printed as $v+x$)*, $y(0) = 1$, $h = 0.2$. *(L3, CO4, 8 Marks)*
**Solution:**
- $k_1 = 0.2 \cdot \frac{1-0}{1+0} = \mathbf{0.20000}$
- $k_2 = 0.2 \cdot \frac{1.1 - 0.1}{1.1 + 0.1} = \mathbf{0.16667}$
- $k_3 = 0.2 \cdot \frac{1.08333 - 0.1}{1.08333 + 0.1} = \mathbf{0.16620}$
- $k_4 = 0.2 \cdot \frac{1.16620 - 0.2}{1.16620 + 0.2} = \mathbf{0.14144}$
- $y(0.2) = 1 + \frac{1}{6}(0.2 + 2(0.16667) + 2(0.16620) + 0.14144) = \mathbf{1.1679}$.

---

### Q112. *(Image `image37.png`)* Apply Milne's method to find $y(0.8)$ given $y' = x - y^2$, $y(0)=0$, $y(0.2)=0.02$, $y(0.4)=0.0795$, $y(0.6)=0.1762$. *(L3, CO4, 8 Marks)*
**Solution ($h = 0.2$):**
- $y_0' = 0$, $y_1' = 0.2 - 0.02^2 = 0.19960$, $y_2' = 0.4 - 0.0795^2 = 0.39368$, $y_3' = 0.6 - 0.1762^2 = 0.56895$.
- **Predictor:** $y_4^{(p)} = 0 + \frac{4(0.2)}{3}(2(0.19960) - 0.39368 + 2(0.56895)) = \mathbf{0.30491}$.
- $y_4' = 0.8 - (0.30491)^2 = 0.70703$.
- **Corrector:** $y_4^{(c)} = 0.0795 + \frac{0.2}{3}(0.39368 + 4(0.56895) + 0.70703) = \mathbf{0.30460}$ (refined: $\mathbf{0.30461}$).

---

### Q113. *(Image `image28.png`)* Solve using Milne's method for $\frac{dy}{dx} = xy + y^2$, find $y(0.4)$ given $y(0)=1$, $y(0.1)=1.1169$, $y(0.2)=1.2773$, $y(0.3)=1.504$. *(L2, CO4, 8 Marks)*
**Solution ($h = 0.1$):**
- $y_0' = 1$, $y_1' = 1.35916$, $y_2' = 1.88696$, $y_3' = 2.71322$.
- **Predictor:** $y_4^{(p)} = 1 + \frac{0.4}{3}(2(1.35916) - 1.88696 + 2(2.71322)) = \mathbf{1.83437}$.
- $y_4' = 0.4(1.83437) + 1.83437^2 = 4.09867$.
- **Corrector 1:** $y_4^{(c1)} = 1.2773 + \frac{0.1}{3}(1.88696 + 4(2.71322) + 4.09867) = \mathbf{1.83858}$.
- **Corrector 2:** Using $y_4' = 0.4(1.83858)+1.83858^2 = 4.11581 \implies y_4^{(c2)} = \mathbf{1.83915}$.

---

### Q114. *(Image `image29.png`)* Solve by Milne's method to find $y(0.4)$ given $\frac{dy}{dx} = x^2 + y^2$, $y(0)=1$, $y(0.1)=1.1113$, $y(0.2)=1.2507$, $y(0.3)=1.426$. *(L2, CO4, 8 Marks)*
**Solution ($h = 0.1$):**
- $y_0' = 1$, $y_1' = 1.24499$, $y_2' = 1.60425$, $y_3' = 2.12348$.
- **Predictor:** $y_4^{(p)} = 1 + \frac{0.4}{3}(2(1.24499) - 1.60425 + 2(2.12348)) = \mathbf{1.68436}$.
- $y_4' = 0.16 + 1.68436^2 = 2.99706$.
- **Corrector 1:** $y_4^{(c1)} = 1.2507 + \frac{0.1}{3}(1.60425 + 4(2.12348) + 2.99706) = \mathbf{1.68721}$.
- **Corrector 2:** $y_4^{(c2)} = \mathbf{1.68753}$.

---

### Q115. *(Image `image30.png`)* Find the real root of $x^3 - 2x - 5 = 0$ by Newton-Raphson method. *(L2, CO4, 8 Marks)*
**Solution:**
$f(x) = x^3 - 2x - 5$, $f'(x) = 3x^2 - 2$. Since $f(2) = -1 < 0$ and $f(3) = 16 > 0$, take $x_0 = 2$.
- $x_1 = 2 - \frac{-1}{10} = \mathbf{2.1}$
- $x_2 = 2.1 - \frac{2.1^3 - 4.2 - 5}{3(2.1^2) - 2} = 2.1 - \frac{0.061}{11.23} = \mathbf{2.09457}$
- $x_3 = 2.09457 - \frac{0.00018}{11.1617} = \mathbf{2.09455}$
**Real root:** $\mathbf{x \approx 2.09455}$.

---

### Q116. *(Image `image31.png` — identical to Q100)* Find the real root of $x^3 + 5x - 11 = 0$ by Newton-Raphson method. *(L2, CO4, 8 Marks)*
*(See **Q100** for complete solution: $x_0 = 1.5 \to x_1 = 1.51064 \to x_2 = \mathbf{1.51060}$.)*

---

### Q117. *(Image `image32.png`)* Find the real root of $x^3 - 2x - 5 = 0$ by Regula Falsi method. *(L2, CO4, 8 Marks)*
**Solution:**
$f(2) = -1 < 0$, $f(3) = 16 > 0 \implies$ root in $(2, 3)$.
1. $x_2 = \frac{2(16) - 3(-1)}{16 - (-1)} = \frac{35}{17} = \mathbf{2.05882}$, $f(2.05882) = -0.39080 < 0 \implies$ root in $(2.05882, 3)$.
2. $x_3 = \mathbf{2.08126}$, $f(x_3) = -0.14720 < 0$.
3. $x_4 = \mathbf{2.08964}$, $f(x_4) = -0.05468 < 0$.
4. $x_5 = \mathbf{2.09274}$, $f(x_5) = -0.02020 < 0$.
5. $x_6 = \mathbf{2.09388}$, $f(x_6) = -0.00745 < 0$.
6. $x_7 = \mathbf{2.09431}$ (converges to $\mathbf{2.09455}$).

---

### Q118. *(Image `image33.png`)* Find the real root of $x^3 - 4x - 9 = 0$ by Regula Falsi method. *(L2, CO4, 8 Marks)*
**Solution:**
$f(2) = -9 < 0$, $f(3) = 6 > 0 \implies$ root in $(2, 3)$.
1. $x_2 = \frac{2(6) - 3(-9)}{6 - (-9)} = \frac{39}{15} = \mathbf{2.60000}$, $f(2.6) = -1.82400 < 0 \implies$ root in $(2.6, 3)$.
2. $x_3 = \mathbf{2.69325}$, $f(x_3) = -0.23723 < 0$.
3. $x_4 = \mathbf{2.70492}$, $f(x_4) = -0.02891 < 0$.
4. $x_5 = \mathbf{2.70633}$, $f(x_5) = -0.00350 < 0$.
5. $x_6 = \mathbf{2.70650}$, $f(x_6) = -0.00042 < 0$.
6. $x_7 = \mathbf{2.70653}$. **Real root:** $\mathbf{x \approx 2.7065}$.

---

### Q119. *(Image `image49.png`)* Use Runge-Kutta method to find $y$ at $x = 0.4$ to five places of decimal given $\frac{dy}{dx} = x^2 y + 1$, $y(0) = 0$. *(L2, CO4, 8 Marks)*
**Solution (using $h = 0.2$ in two steps):**
- **Step 1 ($x_0 = 0 \to 0.2$):** $k_1 = 0.2$, $k_2 = 0.20020$, $k_3 = 0.20020$, $k_4 = 0.20160 \implies y(0.2) = \mathbf{0.20040}$.
- **Step 2 ($x_1 = 0.2 \to 0.4$):** $k_1 = 0.20160$, $k_2 = 0.20542$, $k_3 = 0.20546$, $k_4 = 0.21299 \implies y(0.4) = \mathbf{0.40646}$.
*(Single step $h = 0.4$ gives $y(0.4) = 0.40644$.)*

---

### Q120. *(Image `image34.png`)* Solve using Runge-Kutta method $\frac{dy}{dx} = 3x + \frac{y}{2}$, $y(0) = 1$ and find $y$ at $x = 0.1$ ($h = 0.1$). *(L2, CO4, 8 Marks)*
**Solution:**
- $k_1 = 0.1(0 + 0.5) = \mathbf{0.05000}$
- $k_2 = 0.1(0.15 + 0.5125) = \mathbf{0.06625}$
- $k_3 = 0.1(0.15 + 0.51656) = \mathbf{0.06666}$
- $k_4 = 0.1(0.3 + 0.53333) = \mathbf{0.08333}$
- $y(0.1) = 1 + \frac{1}{6}(0.05 + 2(0.06625) + 2(0.06666) + 0.08333) = \mathbf{1.06652}$.

---

# MODULE 5: Numerical Methods — II (Partial Differential Equations) (`CO5`)

## Part A — 2-Mark Questions (Q121–Q130)

### Q121. *(Image `image51.png`)* Classify the partial differential equation $2\frac{\partial^2 u}{\partial x^2} + 4\frac{\partial^2 u}{\partial x \partial y} + 3\frac{\partial^2 u}{\partial y^2} = 2$. *(L2, CO5, 2 Marks)*
- Comparing with $A u_{xx} + B u_{xy} + C u_{yy} + \dots = G$: $A = 2$, $B = 4$, $C = 3$.
- Discriminant: $\Delta = B^2 - 4AC = 4^2 - 4(2)(3) = 16 - 24 = -8 < 0$.
- Since $B^2 - 4AC < 0$, the PDE is **Elliptic**.

### Q122. *(Image `image52.png`)* Classify the PDE $4u_{xx} + 4u_{xy} + u_{yy} + 2u_x - 4y = 0$. *(L2, CO5, 2 Marks)*
- $A = 4$, $B = 4$, $C = 1$.
- $\Delta = B^2 - 4AC = 4^2 - 4(4)(1) = 16 - 16 = 0$.
- Since $B^2 - 4AC = 0$, the PDE is **Parabolic**.

### Q123. *(Image `image53.png` — identical to Q124)* Classify the PDE $(x+1)u_{xx} - 2(x+2)u_{xy} + (3+x)u_{yy} = 0$. *(L2, CO5, 2 Marks)*
- $A = x + 1$, $B = -2(x + 2)$, $C = x + 3$.
- $\Delta = B^2 - 4AC = 4(x+2)^2 - 4(x+1)(x+3) = 4(x^2+4x+4 - x^2-4x-3) = \mathbf{4 > 0}$ for all $x$.
- Since $B^2 - 4AC > 0$, the PDE is **Hyperbolic** everywhere.

### Q124. *(Image `image53.png` — identical to Q123)* Classify $(x+1)u_{xx} - 2(x+2)u_{xy} + (3+x)u_{yy} = 0$. *(L2, CO5, 2 Marks)*
- **Hyperbolic** everywhere ($\Delta = 4 > 0$; see Q123).

### Q125. *(Image `image72.png`)* Find the value at interior point $u_1$ given $u_{\text{left}} = 10$, $u_{\text{right}} = 20$, $u_{\text{top}} = 30$, $u_{\text{bottom}} = 40$. *(L1, CO5, 2 Marks)*
- By the Standard Five-Point Formula:
  $$u_1 = \frac{u_{\text{left}} + u_{\text{right}} + u_{\text{top}} + u_{\text{bottom}}}{4} = \frac{10 + 20 + 30 + 40}{4} = \frac{100}{4} = \mathbf{25}$$

### Q126. How are second order linear partial differential equations classified based on the discriminant? *(L1, CO5, 2 Marks)*
For $A u_{xx} + B u_{xy} + C u_{yy} + D u_x + E u_y + F u = G$, using $\Delta = B^2 - 4AC$:
- $\Delta < 0 \implies$ **Elliptic** (e.g., Laplace's equation)
- $\Delta = 0 \implies$ **Parabolic** (e.g., 1D Heat equation)
- $\Delta > 0 \implies$ **Hyperbolic** (e.g., 1D Wave equation)

### Q127. Write the standard five point formula used to solve Laplace's equation numerically. *(L1, CO5, 2 Marks)*
$$u_{i,j} = \frac{1}{4}\left(u_{i-1,j} + u_{i+1,j} + u_{i,j-1} + u_{i,j+1}\right)$$

### Q128. *(Image `image73.png` — same PDE as Q121/Q146)* Classify $2\frac{\partial^2 u}{\partial x^2} + 4\frac{\partial^2 u}{\partial x \partial y} + 3\frac{\partial^2 u}{\partial y^2} = 0$. *(L2, CO5, 2 Marks)*
- $A=2, B=4, C=3 \implies \Delta = 16 - 24 = -8 < 0 \implies$ **Elliptic**.

### Q129. State the Bender Schmidt formula for solving the 1D heat equation. *(L1, CO5, 2 Marks)*
For $u_t = c^2 u_{xx}$, choosing step sizes $h = \Delta x$ and $k = \Delta t$ such that $\lambda = \frac{c^2 k}{h^2} = \frac{1}{2}$ (i.e., $k = \frac{h^2}{2c^2}$):
$$u_{i, j+1} = \frac{1}{2}\left(u_{i-1, j} + u_{i+1, j}\right)$$

### Q130. What is the Crank Nicolson formula for 1D Heat equation? *(L1, CO5, 2 Marks)*
- General form ($\lambda = \frac{c^2 k}{h^2}$):
  $$-\lambda u_{i-1, j+1} + 2(1+\lambda)u_{i, j+1} - \lambda u_{i+1, j+1} = \lambda u_{i-1, j} + 2(1-\lambda)u_{i, j} + \lambda u_{i+1, j}$$
- Simplified form ($\lambda = 1$, i.e., $k = \frac{h^2}{c^2}$):
  $$u_{i, j+1} = \frac{1}{4}\left(u_{i-1, j+1} + u_{i+1, j+1} + u_{i-1, j} + u_{i+1, j}\right)$$

---

## Part B — 8-Mark Questions (Q131–Q150)

### Q131. *(Image `image54.png`)* Solve Laplace's equation $u_{xx} + u_{yy} = 0$ for the $3 \times 3$ interior mesh ($u_1..u_9$) with boundary values: Top $[11.1, 17, 19.7]$, Bottom $[8.7, 12.1, 12.8]$, Left $[0, 0, 0]$, Right $[21.9, 21, 17]$. *(L3, CO5, 8 Marks)*
**Solution:**
Applying the Standard Five-Point Formula $u_{i,j} = \frac{1}{4}(u_{\text{up}}+u_{\text{down}}+u_{\text{left}}+u_{\text{right}})$ to the 9 interior nodes gives the linear system $A\mathbf{u} = \mathbf{b}$:
- $4u_1 - u_2 - u_4 = 11.1$
- $4u_2 - u_1 - u_3 - u_5 = 17$
- $4u_3 - u_2 - u_6 = 19.7 + 21.9 = 41.6$
- $4u_4 - u_1 - u_5 - u_7 = 0$
- $4u_5 - u_2 - u_4 - u_6 - u_8 = 0$
- $4u_6 - u_3 - u_5 - u_9 = 21$
- $4u_7 - u_4 - u_8 = 8.7$
- $4u_8 - u_5 - u_7 - u_9 = 12.1$
- $4u_9 - u_6 - u_8 = 12.8 + 17 = 29.8$

Solving via Liebmann's iteration (converged values):
- $u_1 = \mathbf{7.847}$, $u_2 = \mathbf{13.676}$, $u_3 = \mathbf{17.894}$
- $u_4 = \mathbf{6.613}$, $u_5 = \mathbf{11.962}$, $u_6 = \mathbf{16.299}$
- $u_7 = \mathbf{6.644}$, $u_8 = \mathbf{11.262}$, $u_9 = \mathbf{14.340}$

---

### Q132. *(Image `image62.png`)* Solve Laplace's equation $u_{xx} + u_{yy} = 0$ for the $3 \times 3$ interior mesh with boundary values: Top $[10, 15, 16]$, Bottom $[7.2, 10, 11.7]$, Left $[0, 0, 0]$, Right $[21.9, 21, 15]$. *(L3, CO5, 8 Marks)*
**Solution:**
Setting up the 9 five-point equations and iterating by Liebmann's method:
- $u_1 = \mathbf{7.062}$, $u_2 = \mathbf{12.327}$, $u_3 = \mathbf{16.383}$
- $u_4 = \mathbf{5.920}$, $u_5 = \mathbf{10.862}$, $u_6 = \mathbf{15.305}$
- $u_7 = \mathbf{5.754}$, $u_8 = \mathbf{9.898}$, $u_9 = \mathbf{12.976}$

---

### Q133. *(Image `image63.png`)* Solve Laplace's equation $u_{xx} + u_{yy} = 0$ for the $2 \times 2$ interior mesh ($u_1, u_2; u_3, u_4$) with boundary values: Top $[100, 100]$, Bottom $[0, 0]$, Left $[20, 30]$, Right $[0, 0]$. *(L3, CO5, 8 Marks)*
**Solution:**
Five-point equations:
1. $4u_1 = 100 + 20 + u_2 + u_3 \implies 4u_1 - u_2 - u_3 = 120$
2. $4u_2 = 100 + 0 + u_1 + u_4 \implies -u_1 + 4u_2 - u_4 = 100$
3. $4u_3 = 30 + 0 + u_1 + u_4 \implies -u_1 + 4u_3 - u_4 = 30$
4. $4u_4 = 0 + 0 + u_2 + u_3 \implies -u_2 - u_3 + 4u_4 = 0$

Adding (2) and (3): $4(u_2+u_3) - 2(u_1+u_4) = 130$; from (1)+(4): $4(u_1+u_4) - 2(u_2+u_3) = 120$.
Solving exactly:
- $u_1 = \frac{550}{12} = \mathbf{45.833}$
- $u_2 = \frac{485}{12} = \mathbf{40.417}$
- $u_3 = \frac{275}{12} = \mathbf{22.917}$
- $u_4 = \frac{190}{12} = \mathbf{15.833}$

---

### Q134. *(Image `image61.png`)* Solve $\nabla^2 u = 0$ in $0 \le x \le 4, 0 \le y \le 4$ ($h = 1$) with $u(0,y)=0$, $u(4,y)=12+y$, $u(x,0)=3x$, $u(x,4)=x^2$. Compute up to the 2nd Liebmann iteration (to 2 decimal places). *(L3, CO5, 8 Marks)*
**Solution:**
Boundary grid values ($h = 1$):
- Top ($y=4$, $x=1,2,3$): $1, 4, 9$
- Bottom ($y=0$, $x=1,2,3$): $3, 6, 9$
- Left ($x=0$, $y=3,2,1$): $0, 0, 0$
- Right ($x=4$, $y=3,2,1$): $15, 14, 13$

Using Liebmann's Gauss-Seidel iteration ($u^{(k+1)}$ uses latest available neighbors, starting from $u^{(0)}=0$):
- **Iteration 1:**
  $u_1=0.25, u_2=1.06, u_3=6.27, u_4=0.06, u_5=0.28, u_6=5.14, u_7=0.77, u_8=1.76, u_9=7.22$
- **Iteration 2:**
  $u_1 = \mathbf{0.53}$, $u_2 = \mathbf{2.77}$, $u_3 = \mathbf{7.98}$
  $u_4 = \mathbf{0.40}$, $u_5 = \mathbf{2.52}$, $u_6 = \mathbf{7.93}$
  $u_7 = \mathbf{1.29}$, $u_8 = \mathbf{4.26}$, $u_9 = \mathbf{8.55}$
*(Exact steady-state solution: $[2.37, 5.59, 9.87;\; 2.88, 6.13, 9.88;\; 3.01, 6.16, 9.51]$.)*

---

### Q135. *(Image `image60.png` — identical to Q148)* Solve $\nabla^2 u = 0$ in $0 \le x \le 4, 0 \le y \le 4$ ($h = 1$) with $u(0,y)=0$, $u(4,y)=10+y$, $u(x,0)=3x^2$, $u(x,4)=x^3$. Compute up to the 2nd Liebmann iteration. *(L3, CO5, 8 Marks)*
**Solution:**
Boundary grid values ($h = 1$):
- Top ($y=4$, $x=1,2,3$): $1, 8, 27$
- Bottom ($y=0$, $x=1,2,3$): $3, 12, 27$
- Left ($x=0$, $y=3,2,1$): $0, 0, 0$
- Right ($x=4$, $y=3,2,1$): $13, 12, 11$

Starting from $u^{(0)}=0$:
- **Iteration 1:** $[0.25, 2.06, 10.52;\; 0.06, 0.53, 5.76;\; 0.77, 3.32, 11.77]$
- **Iteration 2:**
  $u_1 = \mathbf{0.78}$, $u_2 = \mathbf{4.96}$, $u_3 = \mathbf{12.68}$
  $u_4 = \mathbf{0.52}$, $u_5 = \mathbf{3.64}$, $u_6 = \mathbf{10.02}$
  $u_7 = \mathbf{1.71}$, $u_8 = \mathbf{7.28}$, $u_9 = \mathbf{13.83}$
*(Exact steady-state solution: $[3.58, 9.05, 15.51;\; 4.27, 9.13, 12.98;\; 4.37, 10.20, 15.30]$.)*

---

### Q136. *(Image `image55.png`)* Solve $\frac{\partial^2 u}{\partial x^2} - \frac{\partial u}{\partial t} = 0$ by Bender-Schmidt method subject to $u(0,t)=u(1,t)=0$, $u(x,0)=\sin\pi x$, $0 \le x \le 1$. *(L3, CO5, 8 Marks)*
**Solution (taking $h = 0.2$, $c^2 = 1 \implies k = \frac{h^2}{2} = 0.02$):**
Formula: $u_{i, j+1} = \frac{1}{2}(u_{i-1, j} + u_{i+1, j})$.

| $t \backslash x$ | $0.0$ | $0.2$ | $0.4$ | $0.6$ | $0.8$ | $1.0$ |
|---|---|---|---|---|---|---|
| $0.00$ | $0$ | $0.5878$ | $0.9511$ | $0.9511$ | $0.5878$ | $0$ |
| $0.02$ | $0$ | $0.4755$ | $0.7694$ | $0.7694$ | $0.4755$ | $0$ |
| $0.04$ | $0$ | $0.3847$ | $0.6225$ | $0.6225$ | $0.3847$ | $0$ |
| $0.06$ | $0$ | $0.3112$ | $0.5036$ | $0.5036$ | $0.3112$ | $0$ |
| $0.08$ | $0$ | $0.2518$ | $0.4074$ | $0.4074$ | $0.2518$ | $0$ |

---

### Q137. *(Image `image76.png` — identical to Q147)* Solve $\frac{\partial^2 u}{\partial x^2} - \frac{\partial u}{\partial t} = 0$ subject to $u(0,t)=u(5,t)=0$, $u(x,0)=x^2(25-x^2)$ taking $h = 1$ up to $3$ seconds using Bender-Schmidt method. *(L3, CO5, 8 Marks)*
**Solution:**
Here $c^2 = 1$, $h = 1 \implies k = \frac{h^2}{2c^2} = 0.5$ s (so $3$ seconds $= 6$ time steps).

| $t \backslash x$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|
| $0.0$ | $0$ | $24$ | $84$ | $144$ | $144$ | $0$ |
| $0.5$ | $0$ | $42$ | $84$ | $114$ | $72$ | $0$ |
| $1.0$ | $0$ | $42$ | $78$ | $78$ | $57$ | $0$ |
| $1.5$ | $0$ | $39$ | $60$ | $67.5$ | $39$ | $0$ |
| $2.0$ | $0$ | $30$ | $53.25$ | $49.5$ | $33.75$ | $0$ |
| $2.5$ | $0$ | $26.625$ | $39.75$ | $43.5$ | $24.75$ | $0$ |
| $3.0$ | $0$ | **$19.875$** | **$35.0625$** | **$32.25$** | **$21.75$** | $0$ |

---

### Q138. *(Image `image56.png` — identical to Q150)* Solve $\frac{\partial^2 u}{\partial x^2} - 32\frac{\partial u}{\partial t} = 0$ by Bender-Schmidt method with $u(0,t)=0$, $u(x,0)=0$, $u(1,t)=t$, $0 < x < 1$, $h = 0.25$. *(L3, CO5, 8 Marks)*
**Solution:**
Here $c^2 = \frac{1}{32}$, $h = 0.25 \implies k = \frac{h^2}{2c^2} = \frac{0.0625}{2(1/32)} = \mathbf{1}$ second.

| $t \backslash x$ | $0$ | $0.25$ | $0.50$ | $0.75$ | $1.00$ |
|---|---|---|---|---|---|
| $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $0$ | $0$ | $0$ | $0$ | $1$ |
| $2$ | $0$ | $0$ | $0$ | $0.5$ | $2$ |
| $3$ | $0$ | $0$ | $0.25$ | $1.0$ | $3$ |
| $4$ | $0$ | $0.125$ | $0.50$ | $1.625$ | $4$ |

---

### Q139. *(Image `image57.png`)* Using Crank-Nicolson simplified formula solve $\frac{\partial^2 u}{\partial x^2} - \frac{\partial u}{\partial t} = 0$, $0 < x < 1$, $u(0,t)=0$, $u(1,t)=0$, $u(x,0)=100x(1-x)$, taking $h = 0.25$ for one time step. *(L3, CO5, 8 Marks)*
**Solution:**
With $\lambda = 1$, $k = h^2 = 0.0625$. At $t = 0$: $u_{0,0}=0$, $u_{1,0}=18.75$, $u_{2,0}=25$, $u_{3,0}=18.75$, $u_{4,0}=0$.
Simplified CN equations ($4u_{i,1} = u_{i-1,1} + u_{i+1,1} + u_{i-1,0} + u_{i+1,0}$):
- $4u_{1,1} - u_{2,1} = 0 + 25 = 25$
- $-u_{1,1} + 4u_{2,1} - u_{3,1} = 18.75 + 18.75 = 37.5$
- $-u_{2,1} + 4u_{3,1} = 25 + 0 = 25$
By symmetry ($u_{1,1} = u_{3,1}$): $14 u_{1,1} = 137.5 \implies \mathbf{u_{1,1} = u_{3,1} = 9.8214}$, $\mathbf{u_{2,1} = 14.2857}$.

---

### Q140. *(Image `image58.png`)* Using Crank-Nicolson simplified formula solve $\frac{\partial^2 u}{\partial x^2} - 16\frac{\partial u}{\partial t} = 0$, $0 < x < 1$, $u(0,t)=0$, $u(1,t)=100t$, $u(x,0)=0$ for one step in $t$ taking $h = 0.25$. *(L3, CO5, 8 Marks)*
**Solution:**
Here $c^2 = \frac{1}{16}$, $\lambda = 1 \implies k = \frac{h^2}{c^2} = 16(0.25)^2 = 1$.
At $t=0$: $u_{i,0} = 0$ for all $i$. At $t=1$: $u_{0,1}=0$, $u_{4,1}=100$.
Equations:
- $4u_{1,1} - u_{2,1} = 0$
- $-u_{1,1} + 4u_{2,1} - u_{3,1} = 0$
- $-u_{2,1} + 4u_{3,1} = 100$
Solving: $u_{1,1} = \mathbf{1.7857}$, $u_{2,1} = \mathbf{7.1429}$, $u_{3,1} = \mathbf{26.7857}$.

---

### Q141. *(Image `image59.png`)* Using Crank-Nicolson simplified formula solve $\frac{\partial^2 u}{\partial x^2} - \frac{\partial u}{\partial t} = 0$, $u(0,t)=0$, $u(4,t)=0$, $u(x,0) = \frac{x}{3}(16-x^2)$, find $U_{ij}$ for $i=0,1,2,3,4$ and $j=0,1,2$. *(L3, CO5, 8 Marks)*
**Solution ($h = 1, k = 1$):**
- **$j = 0$:** $[0,\ 5,\ 8,\ 7,\ 0]$
- **$j = 1$:** $4u_{1,1}-u_{2,1}=8$, $-u_{1,1}+4u_{2,1}-u_{3,1}=12$, $-u_{2,1}+4u_{3,1}=8 \implies$
  $U_{i,1} = [0,\ \mathbf{3.1429},\ \mathbf{4.5714},\ \mathbf{3.1429},\ 0]$
- **$j = 2$:** $4u_{1,2}-u_{2,2}=4.5714$, $-u_{1,2}+4u_{2,2}-u_{3,2}=6.2857$, $-u_{2,2}+4u_{3,2}=4.5714 \implies$
  $U_{i,2} = [0,\ \mathbf{1.7551},\ \mathbf{2.4490},\ \mathbf{1.7551},\ 0]$

---

### Q142. *(Image `image64.png`)* Solve the elliptic equation $u_{xx} + u_{yy} = 0$ for the $3 \times 3$ interior mesh with Top/Bottom $[500, 1000, 500]$ and Left/Right $[1000, 2000, 1000]$. Use Liebmann's method for 2nd and 3rd iteration. *(L3, CO5, 8 Marks)*
**Solution (starting from $u^{(0)}=0$, Gauss-Seidel order $u_1 \dots u_9$):**
- **Iteration 1:** $[375.00,\ 343.75,\ 460.94;\; 593.75,\ 234.38,\ 673.83;\; 523.44,\ 439.45,\ 653.32]$
- **Iteration 2:**
  $u_1=\mathbf{609.38}, u_2=\mathbf{576.17}, u_3=\mathbf{687.50}, u_4=\mathbf{841.80}, u_5=\mathbf{632.81}, u_6=\mathbf{993.41}, u_7=\mathbf{695.31}, u_8=\mathbf{745.36}, u_9=\mathbf{809.69}$
- **Iteration 3:**
  $u_1=\mathbf{729.49}, u_2=\mathbf{762.45}, u_3=\mathbf{813.96}, u_4=\mathbf{1014.40}, u_5=\mathbf{878.91}, u_6=\mathbf{1125.64}, u_7=\mathbf{814.94}, u_8=\mathbf{875.89}, u_9=\mathbf{875.38}$
*(Exact steady-state values: $u_1=u_3=u_7=u_9=937.5$, $u_2=u_8=1000$, $u_4=u_6=1250$, $u_5=1125$.)*

---

### Q143. *(Image `image65.png`)* Classify the following second order PDEs as elliptic, parabolic, or hyperbolic: *(L2, CO5, 8 Marks)*
1. $u_{xx} + u_{yy} = 0$: $A=1, B=0, C=1 \implies \Delta = 0 - 4(1)(1) = -4 < 0 \implies$ **Elliptic**.
2. $u_{xx} - u_{yy} = 0$: $A=1, B=0, C=-1 \implies \Delta = 0 - 4(1)(-1) = 4 > 0 \implies$ **Hyperbolic**.
3. $u_{xx} + 2u_{xy} + u_{yy} = 0$: $A=1, B=2, C=1 \implies \Delta = 4 - 4(1)(1) = 0 \implies$ **Parabolic**.

---

### Q144. *(Image `image66.png`)* Classify the following second order PDEs as elliptic, parabolic, or hyperbolic: *(L2, CO5, 8 Marks)*
1. $4u_{xx} + 4u_{xy} + u_{yy} = 0$: $A=4, B=4, C=1 \implies \Delta = 16 - 16 = 0 \implies$ **Parabolic**.
2. $u_{xx} + 3u_{xy} + 2u_{yy} = 0$: $A=1, B=3, C=2 \implies \Delta = 9 - 8 = 1 > 0 \implies$ **Hyperbolic**.
3. $9u_{xx} - 6u_{xy} + u_{yy} = 0$: $A=9, B=-6, C=1 \implies \Delta = 36 - 36 = 0 \implies$ **Parabolic**.

---

### Q145. *(Image `image74.png`)* Classify the following second order PDEs as elliptic, parabolic, or hyperbolic: *(L2, CO5, 8 Marks)*
1. $4u_{xx} + 4u_{xy} + 5u_{yy} = 0$: $A=4, B=4, C=5 \implies \Delta = 16 - 80 = -64 < 0 \implies$ **Elliptic**.
2. $u_{xx} - 4u_{xy} + 3u_{yy} = 0$: $A=1, B=-4, C=3 \implies \Delta = 16 - 12 = 4 > 0 \implies$ **Hyperbolic**.
3. $2u_{xx} + u_{xy} + 2u_{yy} = 0$: $A=2, B=1, C=2 \implies \Delta = 1 - 16 = -15 < 0 \implies$ **Elliptic**.

---

### Q146. *(Image `image75.png` — same as Q128)* Classify $2\frac{\partial^2 u}{\partial x^2} + 4\frac{\partial^2 u}{\partial x \partial y} + 3\frac{\partial^2 u}{\partial y^2} = 0$. *(L2, CO5, 8 Marks)*
- $A=2, B=4, C=3 \implies \Delta = 16 - 24 = -8 < 0 \implies$ **Elliptic**.

---

### Q147. *(Image `image76.png` — identical to Q137)* Solve $\frac{\partial^2 u}{\partial x^2} - \frac{\partial u}{\partial t} = 0$ with $u(0,t)=u(5,t)=0$, $u(x,0)=x^2(25-x^2)$, $h=1$ up to $3$ s by Bender-Schmidt. *(L2, CO5, 8 Marks)*
*(See **Q137** for full step-by-step table: at $t = 3$ s, $u = [0,\ 19.875,\ 35.0625,\ 32.25,\ 21.75,\ 0]$.)*

---

### Q148. *(Image `image60.png` — identical to Q135)* Solve $\nabla^2 u = 0$ on $0 \le x \le 4, 0 \le y \le 4$ with $u(0,y)=0$, $u(4,y)=10+y$, $u(x,0)=3x^2$, $u(x,4)=x^3$. *(L2, CO5, 8 Marks)*
*(See **Q135** for complete boundary grid and Liebmann 2nd-iteration values.)*

---

### Q149. *(Image `image77.png`)* Solve Laplace's equation over the $3 \times 3$ interior mesh ($u_1..u_9$) with Top $= [100, 100, 100]$, Left $= [100, 100, 100]$, Right $= [0, 0, 0]$, Bottom $= [0, 0, 0]$ using the Standard Five-Point Formula. *(L2, CO5, 8 Marks)*
**Solution:**
By symmetry across the main diagonal ($u_2 = u_4$, $u_3 = u_7$, $u_6 = u_8$) and anti-symmetry ($u_5 = \frac{100+0}{2} = 50$, $u_1 + u_9 = 100$, $u_2 + u_8 = 100$, $u_3 = u_7 = 50$):
- $u_1 = \mathbf{85.714}$, $u_2 = \mathbf{71.429}$, $u_3 = \mathbf{50.000}$
- $u_4 = \mathbf{71.429}$, $u_5 = \mathbf{50.000}$, $u_6 = \mathbf{28.571}$
- $u_7 = \mathbf{50.000}$, $u_8 = \mathbf{28.571}$, $u_9 = \mathbf{14.286}$

---

### Q150. *(Image `image56.png` — identical to Q138)* Solve $\frac{\partial^2 u}{\partial x^2} - 32\frac{\partial u}{\partial t} = 0$ by Bender-Schmidt method with $u(0,t)=0$, $u(x,0)=0$, $u(1,t)=t$, $h=0.25$. *(L2, CO5, 8 Marks)*
*(See **Q138** for full step-by-step table up to $t = 4$ s.)*
