# Statistics

How uncertain a numeric quantity is, stated as data: a probability distribution by its family's own parameters, an interval with the probability it holds and what kind of interval it is, or a statistic such as a mean or a quantile at a stated level. A package declares a property whose range is Uncertainty, or one of its subclasses, and each value says what is known of the quantity in one of these forms.

Every form here is an [Uncertainty](statistics.~Uncertainty), so one property can hold whichever form its author has, and several of them where several are known:

- A [Distribution](statistics.~Distribution) states the whole of it, as one family with that family's own parameters: [Normal Distribution](statistics.~NormalDistribution), [Log-Normal Distribution](statistics.~LogNormalDistribution), [Beta Distribution](statistics.~BetaDistribution), [Triangular Distribution](statistics.~TriangularDistribution), [PERT Distribution](statistics.~PertDistribution), [Uniform Distribution](statistics.~UniformDistribution), and [Bernoulli Distribution](statistics.~BernoulliDistribution) for the probability that an event occurs.
- An [Interval](statistics.~Interval) states two bounds and the probability its kind gives them: a [Credible Interval](statistics.~CredibleInterval), a [Confidence Interval](statistics.~ConfidenceInterval), a [Prediction Interval](statistics.~PredictionInterval) or a [Coverage Interval](statistics.~CoverageInterval).
- A [Statistic](statistics.~Statistic) states one number: a [Mean](statistics.~Mean), a [Mode](statistics.~Mode), a [Standard Deviation](statistics.~StandardDeviation), or a [Quantile](statistics.~Quantile) at a stated level. Several quantiles of one quantity, as forecasts are exchanged and scored, are several values of the property that holds them.

**Each family is stated by its own parameters only.** A Beta distribution is its [Alpha](statistics.alpha) and [Beta](statistics.beta), and its mean and spread follow from them, so they are never stated beside them, where the two could disagree. An author who thinks of a value as "about 0.8, give or take" states that as an interval or as quantiles, which is what was actually judged.

**An interval states its level and its kind,** since a 90% credible interval and a 95% confidence interval are different claims about the same two numbers. A one-sided bound is a [Quantile](statistics.~Quantile): "at least 5, with 95% probability" is the quantile at 0.05.

**A statistic computed from a sample states the sample's [Sample Size](statistics.sampleSize);** one without it describes a distribution, such as a model's or a belief's.

The concepts are adopted, not invented. UncertML separates distributions, statistics and samples, and states an interval's level. ProbOnto names each parameterization of a family apart, since the same two numbers mean different distributions under different ones. The VIM and the GUM define a coverage interval and its probability, and keep it apart from a confidence interval. STATO and FHIR keep a distribution's statistic apart from a sample's. The forecast hubs exchange quantiles at stated levels, which the quantile and interval scores read.

- [Alpha](statistics.alpha) — The Beta distribution's first shape parameter. Always above zero.
- [Bernoulli Distribution](statistics.~BernoulliDistribution) — The probability that an event occurs: the quantity is 1 if it does, with the stated probability, and 0 if it doesn't. A forecast of an event in this form is…
- [Bernoulli Distribution Shape](statistics.~BernoulliDistributionShape) — A Bernoulli distribution states one probability, from 0 to 1.
- [Beta](statistics.beta) — The Beta distribution's second shape parameter. Always above zero.
- [Beta Distribution](statistics.~BetaDistribution) — A distribution over 0 to 1, given by its two shape parameters, such as a proportion or a rate. Its mean is alpha / (alpha + beta). With alpha and beta read as…
- [Beta Distribution Shape](statistics.~BetaDistributionShape) — A Beta distribution states one alpha and one beta, each above zero.
- [Confidence Interval](statistics.~ConfidenceInterval) — An interval made by a procedure that, over repeated samples, would contain the quantity's true value in the stated proportion of them. The level is a property…
- [Coverage Interval](statistics.~CoverageInterval) — An interval containing the true values of a measured quantity with the stated probability, given the information available, as the VIM defines it (2.36): the…
- [Credible Interval](statistics.~CredibleInterval) — An interval the quantity lies in with the stated probability, given what is known: a degree of belief about this quantity, as a Bayesian posterior or a…
- [Distribution](statistics.~Distribution) — Abstract base for a probability distribution of the quantity, stated as one family by that family's own parameters. What follows from them, such as a Beta…
- [Distribution Family Shape](statistics.~DistributionFamilyShape) — A distribution states its family, never Distribution itself.
- [Interval](statistics.~Interval) — Abstract base for two bounds and the probability its kind gives them. The kind is what the probability is a probability of, so a value always states one: a…
- [Interval Kind Shape](statistics.~IntervalKindShape) — An interval states its kind, never Interval itself.
- [Interval Shape](statistics.~IntervalShape) — An interval states one lower and one upper bound, the lower at most the upper, and one probability level between 0 and 1.
- [Log-Normal Distribution](statistics.~LogNormalDistribution) — The distribution of a positive quantity whose logarithm is normally distributed, given by the quantity's own mean and standard deviation, in the quantity's…
- [Log-Normal Distribution Shape](statistics.~LogNormalDistributionShape) — A log-normal distribution states one mean and one standard deviation, each above zero.
- [Lower Bound](statistics.lowerBound) — The interval's lower end. At most its upper bound.
- [Maximum](statistics.maximum) — The greatest value the distribution allows, the upper end of its support.
- [Mean](statistics.mean) — The distribution's mean, its expected value.
- [Mean](statistics.~Mean) — The arithmetic mean: a distribution's expected value, or the average of a sample's observations.
- [Minimum](statistics.minimum) — The least value the distribution allows, the lower end of its support.
- [Mode](statistics.mode) — The distribution's most likely value, where its density peaks. From its minimum to its maximum.
- [Mode](statistics.~Mode) — The most likely value: where a distribution's density peaks, or the value a sample holds most often.
- [Normal Distribution](statistics.~NormalDistribution) — The Gaussian distribution over the real numbers, given by its mean and standard deviation.
- [Normal Distribution Shape](statistics.~NormalDistributionShape) — A normal distribution states one mean and one standard deviation above zero.
- [PERT Distribution](statistics.~PertDistribution) — The Beta-PERT distribution: a Beta distribution stretched over its minimum to its maximum, peaking at its mode, with shape parameters 1 + 4 (mode − minimum) /…
- [Prediction Interval](statistics.~PredictionInterval) — An interval a future observation falls in with the stated probability, rather than a parameter or a true value: where next month's figure will land, not where…
- [Probability](statistics.probability) — The probability that the event occurs, from 0 to 1.
- [Probability Level](statistics.probabilityLevel) — A probability between 0 and 1, both excluded. For an interval, the probability its kind gives it, 0.9 for a 90% interval. For a quantile, the probability that…
- [Quantile](statistics.~Quantile) — The value the quantity is at most with the probability its level states: the median is the quantile at 0.5, and a 90% interval with equal tails is the…
- [Quantile Shape](statistics.~QuantileShape) — A quantile states one probability level between 0 and 1.
- [Sample Size](statistics.sampleSize) — The number of observations a statistic or an interval was computed from. Absent where it describes a distribution, such as a model's or a belief's, rather than…
- [Standard Deviation](statistics.standardDeviation) — The distribution's standard deviation, the square root of its variance. Always above zero.
- [Standard Deviation](statistics.~StandardDeviation) — The square root of the variance: a distribution's, or a sample's computed with n − 1 in its denominator. Never negative.
- [Standard Deviation Shape](statistics.~StandardDeviationShape) — A standard deviation is never negative.
- [Statistic](statistics.~Statistic) — Abstract base for one number that summarizes the quantity: of a distribution where it states no sample size, or computed from a sample where it does.
- [Statistic Kind Shape](statistics.~StatisticKindShape) — A statistic states which it is, never Statistic itself.
- [Statistic Shape](statistics.~StatisticShape) — A statistic states one value, and at most one sample size of at least 1.
- [Three-Point Distribution](statistics.~ThreePointDistribution) — Abstract base for a distribution given by a minimum, a mode and a maximum, as a three-point estimate states it. The minimum and maximum are its support, the…
- [Three-Point Distribution Family Shape](statistics.~ThreePointDistributionFamilyShape) — A three-point distribution states its family, never ThreePointDistribution itself.
- [Three-Point Distribution Shape](statistics.~ThreePointDistributionShape) — A three-point distribution states one minimum, mode and maximum, its minimum below its maximum and its mode between them.
- [Triangular Distribution](statistics.~TriangularDistribution) — A distribution whose density rises in a straight line from its minimum to its mode and falls in a straight line to its maximum. Its mean is (minimum + mode +…
- [Uncertainty](statistics.~Uncertainty) — Abstract base for what is known of an uncertain numeric quantity: a distribution, an interval or a statistic. A value always states one of its subclasses.…
- [Uncertainty Form Shape](statistics.~UncertaintyFormShape) — A value states its form, never Uncertainty itself.
- [Uniform Distribution](statistics.~UniformDistribution) — The distribution with the same density everywhere from its minimum to its maximum, and none outside them: every value between them is as likely as any other.
- [Uniform Distribution Shape](statistics.~UniformDistributionShape) — A uniform distribution states one minimum and one maximum, its minimum below its maximum.
- [Upper Bound](statistics.upperBound) — The interval's upper end. At least its lower bound.
- [Value](statistics.value) — The statistic's value, in the quantity's units.

---

*Generated from kanonak.org/statistics@1.0.0. Edit the package, not this page.*
