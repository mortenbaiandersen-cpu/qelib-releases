# Changelog

Each qeLib release, newest first. While the major version is 0, a minor
release may change interfaces; a patch release only fixes.

## 0.5.3 - 2026-12-09

The Windows wheel now includes the Excel add-in, `qeLib.xlam` and each
service's `.xll`, in the package folder, where they use the wheel's own
libraries. `qeLib.log_tools()` reports that folder as `addins`, so a
pip-installed qeLib can open a logged workbook in Excel with qeLib loaded,
as a build tree could. The wheel is about 1.4 MB larger. The Linux and
macOS wheels are unchanged, and the Excel zip is still published as before.
Nothing else changed: the functions, their results and the User Guide are as
in 0.5.2.

## 0.5.2 - 2026-12-08

The Windows wheel now works on a PC without the Microsoft Visual C++
Redistributable. qeLib's libraries need Microsoft's C++ runtime library,
`msvcp140.dll`. Windows doesn't include it and Python doesn't install it, so
on a PC without the Redistributable `import qeLib` failed with "DLL load
failed". The wheel now includes its own copy of `msvcp140.dll`, and qeLib
loads that copy rather than one in Windows' system folder. The wheel's
licenses (`qeLib/licenses/NOTICES.txt`) list it.

The Linux and macOS wheels are unchanged: they need only libraries their
systems always have. Nothing else changed: the functions, their results,
the Excel add-in and the User Guide are as in 0.5.1.

## 0.5.1 - 2026-12-08

The 0.5.0 library in new Python wheels. Each wheel now works with Python
3.13 and every later version. In 0.5.0, the Windows wheel worked only with
Python 3.13, and the Linux and macOS wheels only with Python 3.14.

There is one wheel for each platform: 64-bit Windows, x86-64 Linux, and
macOS 11 and later on Apple Silicon and Intel. Each wheel is built against
Python's stable ABI, so its tag is `cp312-abi3` rather than one Python
version. A new version of Python therefore needs no new qeLib release.
`pip install qelib` picks the right wheel as before. Each wheel was tested
with Python 3.13 and 3.14.

Nothing else changed: the functions, their results, the Excel add-in and the
User Guide are as in 0.5.0.

## 0.5.0 - 2026-12-07

### Summary

- **Breaking changes.** `Data.InterestRateLegsInstrument` takes its legs
  first, then `creditAccrual` and `holidays`. Results are made only by the
  functions that return them, and calibrated models only by their
  calibrations. `Bonds.governmentBondYield` and `governmentBondCleanPrice`
  are now `governmentBondPrice2Yield` and `governmentBondYield2Price`.
  Government bond and bill z-spreads are compounded at the coupon
  frequency, and the bills' take a market. `CreditCorrelation.indexCdoHedges`
  takes quoted notionals. Interface changes, below, says what to change.
- **Corporate bonds.** Fourteen bond types, one for each kind of coupon,
  each with a callable twin: their schedules, trades, yields, spreads,
  make-whole prices, discount margins and z-spreads, priced on curves, and
  the callable and puttable ones on rates and credit.
- **Rates.** The Cheyette model, and the LGM and Cheyette models
  calibrated to caps. CMS in the LGM model. Overnight compounded and
  overnight averaging legs in interest rate legs, callable or not. A swap
  rate's distribution and an index rate's fan chart. Monotone convex
  discount curves.
- **Credit.** A Gaussian model of an issuer's hazard rate, from index
  option prices. Clean par spreads and risky annuities, tranche and
  nth-to-default breakevens, and bespoke tranches leg by leg. The accrual
  rebate at a credit event, and a backstop that moves with the event.
- **Speed.** The Cheyette model's pricing and calibration three to ten
  times faster.

### Interface changes

These may need changes to workbooks and scripts written for 0.4.0.

- **`Data.InterestRateLegsInstrument` takes its legs first, then
  `creditAccrual` and `holidays` last.** Its arguments are now `currency`,
  `fixedCouponLegs`, `termRateLegs`, `notionalPaymentLegs`, `cmsLegs`,
  `rangeAccrualLegs`, `overnightCompoundedLegs`, `overnightAveragingLegs`,
  `creditAccrual` and `holidays`. Before, `creditAccrual` and `holidays`
  came after `cmsLegs`, ahead of `rangeAccrualLegs`. Calls naming their
  arguments, as Python's usually do, are unchanged; an Excel call, or one
  passing `rangeAccrualLegs`, `creditAccrual` or `holidays` by position,
  must move them. Instruments saved as text are read by name and are
  unaffected.

- **Results can no longer be made directly; only the functions that
  return them make them.** This applies to the PV, analytics, strip, fit,
  expiry, credit event and risk results, the SRT results, the premium
  conversions and rate distributions. Examples are
  `RatesOption.SwaptionPvResult`, `Curves.OisStripResult`,
  `Bonds.GovernmentBondYieldRisk`, `Data.CdsCreditEventResult` and
  `SRT.PoolSelection`. Calling such a type's constructor, in Python or as an
  Excel function, now fails with "Cannot construct class of type". Results
  saved as text or pickled still read back unchanged. Types that callers
  legitimately assemble themselves stay constructible: `Data.Greeks`,
  `Data.Jacobian`, `Data.CashflowListReported`,
  `Data.GovernmentBondTradeResult`, `Data.GovernmentBillTradeResult` and
  `Curves.IndexCdsStripResult`.

- **`Bonds.governmentBondYield` is now `Bonds.governmentBondPrice2Yield`,
  and `Bonds.governmentBondCleanPrice` is now
  `Bonds.governmentBondYield2Price`.** The arguments and results are
  unchanged; only the names are new, to match the corporate bonds'
  quoters. Workbooks and scripts calling the old names must be changed.

- **Government bond and bill z-spreads are compounded at the coupon
  frequency, as corporate bonds' are.** Before, a z-spread was
  continuously compounded on Act/365 from the curve's base date. Now it is
  added to the curve's zero rate to each cashflow, compounded at the bond's
  coupon frequency over the coupon periods from the curve's base date, on
  the bond's day count: a cashflow is discounted by
  (D^(-1/n) + z/f)^(-n). `Bonds.pvGovernmentBondZSpread`,
  `greeksGovernmentBondsZSpread`, `governmentBondZSpreadPrice` and
  `governmentBondZSpread` keep their arguments, but give other numbers at
  a z-spread other than zero; with none, nothing changes, so the curve fits
  are unaffected. A bill's z-spread is compounded as often as its market's
  bonds pay coupons, so `Bonds.pvGovernmentBillZSpread`,
  `greeksGovernmentBillsZSpread`, `governmentBillZSpreadPrice` and
  `governmentBillZSpread` take a `market`, a `Data.GovernmentBondMarket`,
  right after the discount curve. Calls passing later arguments by
  position must move them.

### Added

- **Corporate bonds, described by their data.** There are fourteen bond
  types, one for each kind of coupon: `Data.CorporateBondFixed`, `...Zero`,
  `...FloatingOvernight`, `...FloatingTermRate`, `...FloatingSwapRate`,
  `...FloatingGovernmentYield`, `...FixedToFloatingOvernight`,
  `...FixedToFloatingTermRate`, `...FixedToFloatingSwapRate`,
  `...FixedToFloatingGovernmentYield`, `...FixedResetGovernment`,
  `...FixedResetSwap`, `...RangeAccrual` and `...FixedToRangeAccrual`. Each
  has a callable twin, such as
  `Data.CorporateBondFixedCallable`, which adds the calls and puts. The
  types are put together from parts they share. `Data.CorporateBondTerms`
  holds the FIGI, the currency, the dates, the settlement and ex-coupon
  days, the record dates, the credit (issuer, seniority, guarantees and
  bail-in), a make-whole call, amortisation, deferral of interest, coupon
  steps on ratings, calls on events, a change-of-control put, redemptions
  on events, and the price the bond is redeemed at, 100 unless it is
  redeemed at a premium. The coupon parts hold the fixed rates and their
  steps, or the index, spread, floors and caps of an overnight, term rate,
  swap rate, government bond yield or reset coupon. The floating coupons
  have a gearing, the multiple of the index rate they pay, so a leveraged
  or inverse floater, such as 1.5 x (7.5% - SOFR), is a floating bond with
  a gearing of -1.5. A range accrual coupon pays a rate for the share of
  days a government bond yield, such as the 10-year constant maturity
  Treasury yield, is within barriers, with steps in the rate and the
  barriers and a rate for the days out of range.
- **Corporate bond coupon schedules.** `Data.corporateBondFixedSchedule`
  and the thirteen others give a bond's coupon periods as a
  `Data.CorporateBondSchedule`. Each period has its kind of coupon, its
  accrual, coupon and payment dates, its year fraction, its fixed rate or
  spread, its fixing date and the face outstanding over it. The schedule
  covers long and short first coupons, a short last coupon, step-ups, the
  switch from fixed to floating or to range accrual, resets and
  amortisation. A range accrual period's fixing date is its interest
  determination date. A callable bond
  uses the schedule of the bond it holds.
- **Corporate bond trades.** `Data.makeCorporateBondFixedTrade` and the
  twenty-seven others make a trade at a clean price, such as a
  `Data.CorporateBondFixedTrade`. The trade settles the bond's settlement
  days after the trade date, unless a settlement date is given. It holds
  the accrued interest per 100 of face, which is negative if the trade
  settles inside an ex-coupon period. It also holds the coupon periods
  the trade receives, and `couponClaimed`, which is true if the trade
  settles after the first coupon's record date, so the buyer claims that
  coupon from the seller. A floating rate bond takes its accrued interest
  from the past fixings of its index. A term rate, swap rate or government
  bond yield is the fixing on the fixing date. A range accrual counts the
  days in range observed so far. A reset rate is the average of the
  fixings over the averaging days. An overnight rate compounds or averages each day's
  fixing, with the lookback, observation shift and lockout picking the
  rates as they do for `Data.OvernightCompoundedLeg`. Daily, index and
  coupon floors and caps apply.
- **Corporate bond yields, and quoters for speed.** In the Bonds service,
  `Bonds.corporateBondFixedYieldAnalytics` gives a fixed-rate trade's
  yield to maturity at its clean price, in the bond's yield convention,
  with the prices, durations, convexity, DV01 and average life that go
  with it, a `Data.CorporateBondYield`; `Bonds.corporateBondFixedPriceAnalytics`
  gives the same at a yield. Zero-coupon bonds have their twins, and
  callable bonds the yield to worst, the yields to maturity, to each call
  and to each put, and the price to worst. A bond is redeemed at maturity
  at the price its terms give, such as 113.05 for a zero issued at 100. To quote a bond again and again,
  such as a market maker's prices through the day, a quoter such as
  `Bonds.CorporateBondFixedYieldQuoter` is made once from the trade. Its
  `price2Yield` and `yield2Price` give the yield or the clean price alone,
  as plain numbers, from cashflows worked out when it was made.
- **Corporate bond spreads and make-whole prices.**
  `Bonds.corporateBondGSpread` and `Bonds.corporateBondISpread` take a
  bond's yield, a `Data.CorporateBondYield`, and subtract the government
  yield or the swap rate at its workout date, interpolated linearly; with a
  single government yield, the benchmark's, the G-spread is the spread to
  the benchmark. In the Bonds service, `Bonds.corporateBondFixedZSpread`
  gives the z-spread over a discount curve, added to its zero rates
  compounded at the coupon frequency as Bloomberg's YAS quotes it, and
  `Bonds.corporateBondFixedAssetSwapSpread` the par-par asset swap spread,
  its floating leg a term rate leg on the index's projection curve or an
  overnight compounded leg on its overnight projection curve, projected as
  the swap pricers project them, and discounted on a discount curve. Each
  has a price function, its inverse, and a callable version, whose spread
  is to worst; the z-spread has zero-coupon versions too.
  `Bonds.corporateBondFixedMakeWholePrice` and its callable twin give the
  price a make-whole call redeems a bond at, from the H.15 constant
  maturity Treasury yields as US prospectuses define it, the payments
  running to the par call date.
- **Corporate bonds priced on curves.** In the Bonds service,
  `Bonds.pvCorporateBondFixed` and its twins, one for each of the fourteen
  bond types without calls or puts, value a trade on a discount curve, the
  issuer's survival curve and a recovery rate, as a derivative is valued.
  Each payment is discounted and weighted by the issuer's survival to it.
  On a default the holder recovers the recovery rate times the bond's
  claim: the face outstanding, accreted from the issue price for a bond
  issued below par or a zero. Floating coupons are projected on the index's
  projection curve. Swap rate coupons are convexity adjusted by the index's
  CMS model. Government bond yield coupons, such as the 10-year CMT, are
  the par yield on a government curve, adjusted by a CMS model. Range
  accruals count each day's chance of being in range. Floors and caps are
  priced on a caplet or CMS model. A daily floor on an overnight rate
  floors each day's rate before it is compounded: fixed days at their
  fixings floored, days to come with a floorlet on each day's rate. The
  result, a
  `Bonds.CorporateBondPvResult`, shows each payment's rate, discount
  factor, survival and value, and the recovery's value.
  `Bonds.greeksCorporateBondsFixed` and its twins give a book's greeks to
  the curves and models.
- **Callable and puttable corporate bonds priced on rates and credit.** In
  the Bonds service, `Bonds.pvCorporateBondFixedCallableEuropean` and
  `Bonds.pvCorporateBondFixedCallableBermudan`, and their twins for each of
  the fourteen callable types, value a trade on the same curves and a
  `Bonds.CorporateBondCallableModel`. The model holds an LGM model of
  rates, a Gaussian model of the issuer's hazard rate, the correlation
  between the two, and how rationally the issuer calls: a hurdle in price
  points that calling must gain, and a width that spreads the decision
  around it, for an issuer whose call is a funding decision. The holder
  always puts rationally. The
  value is the bond's were it never called or put, plus what the calls and
  puts add. The European functions take the most expensive European of
  each side, a yield to worst in the model. The Bermudan functions roll
  every date back, to compare with. The bond may be redeemed on the
  workout dates the yield calculator takes. Each side decides on its
  notice date, on the states of rates and of the hazard rate, and where
  both decide on one date the call prevails. A redemption pays its price
  and the accrued interest, and stops the payments and the recovery after
  it. Each payment is weighted by the issuer's survival in the model's
  states. What a redemption stops is valued in the model's states,
  floating, swap rate, government yield and range accrual coupons
  included. The result, a `Bonds.CorporateBondCallablePvResult`, gives the
  value without the calls and puts, what they add, and each redemption
  date with its notice date, price, side and chance of being used.
  `Bonds.greeksCorporateBondsFixedCallableEuropean` and its twins give a
  book's greeks, each trade on its own model, the model's a row for each
  trade: the rate model's parameters, the hazard model's and the
  correlation.
- **Corporate bond z-spreads over their models.** Every corporate bond
  pricer and its greeks, with calls and puts or without, take a `zSpread`:
  added to the discount curve's zero rates, continuously compounded, it
  discounts the bond's own payments and its recovery, while the coupons
  are still projected on the curves as given. `Bonds.zSpreadCorporateBondFixed`
  and its 41 twins, one for each pricer, find the spread at which the
  trade's value today is the value today of its settlement amount: the
  clean price plus the accrued interest, paid on the settlement date and
  discounted on an optional settlement curve such as OIS, or else on the
  discount curve. A trade settling ex-coupon leaves out the coupon the
  seller keeps. For a callable or puttable bond, the spread is the
  option-adjusted spread of the model.
- **A floater's stub at an initial rate.** `Data.CorporateBondTermRateCoupons`
  takes an optional `initialRate`: the coupon rate of the first period as
  the terms state it, for a stub shorter or longer than the index tenor
  whose rate was set at issue in place of the index's own fixing. The
  period pays that rate whole, with no gearing, spread, floor or cap, and
  needs no fixing, in the trade's accrued interest and in the pricers on
  curves and on rates and credit.
- **Floaters' discount margins.** `Bonds.corporateBondFloatingOvernightDiscountMargin`
  and its seven twins, for floaters and fixed-to-floating bonds on an
  overnight or a term index, with calls or without, give the margin over
  the index's projection curve at which the trade's coupons, discounted
  period by period at each period's index rate plus the margin, are worth
  its clean price and accrued interest. Each period's index rate is a
  fixing or projected on the curve; a fixed period of a fixed-to-floating
  bond has one too. A callable bond's margin is the lowest to maturity and
  to its calls' workout dates. `Bonds.corporateBondFloatingOvernightPriceAtDiscountMargin`
  and its twins give the clean price at a margin. The result is a
  `Data.CorporateBondCurveSpread`, as for the z-spread over a curve.
- **A Gaussian model of an issuer's hazard rate, from index option
  volatilities.** In the CreditOption service,
  `CreditOption.GaussianHazardModel` is the LGM model's form on a survival
  curve: it fits today's survival curve whatever its parameters.
  `CreditOption.gaussianHazardModelFromSpreadVolatilities` makes one whose
  forward CDS spreads have the lognormal volatilities given.
  `CreditOption.gaussianHazardModelFromIndexVolatilities` makes one from a
  CDS index's option volatilities, taken to the issuer by
  `CreditOption.singleNameSpreadVolatility`: a name moves more than an
  index of correlated names, and its volatility in basis points goes as
  its spread to the power of an elasticity.
- **Overnight compounded legs in interest rate legs, callable or not.**
  `Data.InterestRateLegsInstrument` holds `Data.OvernightCompoundedLeg`s,
  as `overnightCompoundedLegs`, each coupon the overnight rate compounded
  over its period plus the spread, as an OIS's floating leg pays it.
  `RatesOption.pvInterestRateLegsInstrument` and
  `greeksInterestRateLegsInstruments` price them on `overnightProjection`,
  with their index's past fixings among `termFixings`, and
  `interestRateLegsInstrumentCashflows` reports them; with `creditAccrual`
  the final coupon accrues one day more at its compounded rate. A
  `Data.CallableInterestRateLegs` may hold them, so a callable or
  cancellable OIS, or a note funded at SOFR, can be priced:
  `pvCallableInterestRateLegsFiniteDifference` and `...Quadrature` roll a
  compounded coupon back in the call's model as a term rate coupon, moving
  with the discount curve from its start to its payment and keeping
  today's basis to the projection curve - exact for a plain leg paid at
  its periods' ends on a single curve, where a call stopping it matches
  one paying the notional back to 1e-9. `makeOnCouponDates` calls on its
  coupons' starts, and `applyCallableInterestRateLegsCall` keeps its
  coupons started before the call.
- **Overnight averaging legs.** `Data.OvernightAveragingLeg` pays the
  arithmetic average of an overnight rate over each period, each day's
  rate weighted by its days, sum(r_i d_i) / sum(d_i), plus a spread,
  times the period's year fraction, as the Fed Funds legs of basis swaps
  do. Its lookback, observation shift and lockout pick the rates and
  weights as `Data.OvernightCompoundedLeg`'s do. It is held by
  `Data.InterestRateLegsInstrument`, whose new argument
  `overnightAveragingLegs` lists them, and is priced by
  `RatesOption.pvInterestRateLegsInstrument` and
  `greeksInterestRateLegsInstruments` on `overnightProjection`, with its
  index's past fixings among `termFixings`; its cashflows are reported by
  `interestRateLegsInstrumentCashflows`. Each day's rate still to be fixed
  is the projection curve's simple forward. Given a one-factor Markov
  model, `rangeAccrualModel`, the pricer adds each coupon's convexity in
  it: a day's rate is paid after its day, which lowers its mean by about
  half the volatility squared times the coupon's start times its length,
  0.1bp for a quarterly coupon a year out at 1% normal volatility but
  1.3bp ten years out. The model gives a one-day rate's convexity on 3
  days of each coupon, interpolated between them, with the coupon's days,
  weekends and lookback counted exactly. That agrees with LGM's closed form summed over every
  day to 1.3e-4 of the convexity (see the manual's appendix of
  deviations).
  `Data.CallableInterestRateLegs` refuses legs with an averaging leg, which
  the call's model does not roll back.
- **The swap rate's distribution in the LGM and Cheyette models.**
  `RatesOption.swaptionRateDistributionLgmTermRate`,
  `swaptionRateDistributionLgmOis`,
  `swaptionRateDistributionCheyetteTermRate` and
  `swaptionRateDistributionCheyetteOis` give the distribution of a
  swaption's swap rate at its expiry, in the swap's annuity measure, as a
  `RatesOption.RateDistributionGrid`: the model's counterpart of
  `swaptionRateDistribution`, the market's, so that a model calibrated at
  the money can be set beside the market's smile and density. They take
  the swaption, the curves and the model as the model's swaption pricers
  do, then the strikes and the step, and for Cheyette the grid's sizes.
  The swaption's type and strike do not matter. LGM's is in closed form,
  by Jamshidian's decomposition at the state where the rate is the
  strike: a payer's PV is its annuity times the call value at its strike.
  Cheyette's is the discrete distribution of the points of the finite
  difference grid to the expiry, each with its state's mass times its
  annuity: its call values are exact for it, the masses scaled to add up
  to 1, and its density and cumulative probability spread each point
  over a normal kernel as wide as the larger of the step and the points'
  spacing in the rate. The kernel keeps the mean and adds its width
  squared to the variance. Its call values meet
  `pvSwaptionCheyetteTermRate`'s as the grids are refined; on the
  default grids, a 1 year expiry's wings differ by up to a basis point
  of normal volatility, this grid being the finer one there.
- **A fan chart of an index's rate in the LGM and Cheyette models.**
  `RatesOption.rateQuantilesLgmTermRate`, `rateQuantilesLgmOis`,
  `rateQuantilesCheyetteTermRate` and `rateQuantilesCheyetteOis` give
  the quantiles of an index's rate on each of some dates, at the
  probabilities given, as a new `RatesOption.RateQuantiles`: the dates,
  the probabilities, each date's forward, and the quantiles by date and
  probability. The rate is the one the index fixes on the date: a term
  index's over the period its conventions give the fixing, an overnight
  index's to the next business day. Each date's rate is in its own
  forward measure, to the end of its period, where its mean is its
  forward on the curves and its median near it. The rate moves with the
  discount curve, its basis to it held, as a floating coupon's does in
  the models' swaption pricing. LGM's quantiles are in closed form, and
  carry on after the model's last date; Cheyette's are from the masses
  of its finite difference grid's points carried through the dates, and
  stop at the model's last date, as its pricers do.
- **`RatesOption.RateDistributionGrid` has the smile.** Two new fields:
  `expiryTime`, the years over which the rate's variance accrues, and
  `normalVolatilities`, the normal volatility that the option out of the
  money implies at each strike, over those years: the put below the
  forward, the call at and above it, NaN where there is none. For
  `swaptionRateDistribution` the years run to the expiry, and for
  `capletRateDistribution` they are the cap and floor pricer's coupon
  variance time, so the volatilities are those the pricers report.
  `RateDistributionGrid`'s constructor takes them after `forward` and
  `step`, as `FxOption.FxRateDistributionGrid` has its time and
  volatilities: a grid saved before reads back no more.
- **A CMS model's mean reversion and replication limit have
  sensitivities.** Two parameters more, `meanReversion` and
  `replicationLimit`, after the swaption model's, in every greeks result
  taking a `RatesOption.CmsModel`: in the `model` input of
  `RatesOption.greeksCmsSwaps` and `greeksCmsCapFloors`, and in each
  index's row of the `cmsModels` input of
  `RatesOption.greeksInterestRateLegsInstruments` (CMS legs and range
  accrual legs on a swap rate), `greeksCallableInterestRateLegsQuadrature`
  and `greeksCallableInterestRateLegsFiniteDifference`, and
  `CreditCorrelation.greeksBespokeCdos` and `greeksBespokeCdss`. They
  are the price's derivatives with respect to the two numbers the
  CmsModel was made with, one of each per CmsModel: the annuity mapping's
  slope moves with the mean reversion, at 0 too, and the replication's
  ends move with the limit. `replicationLimit` is 0
  wherever the replication stops before the limit - under a lognormal or
  a normal smile, and for a range accrual leg, which does not replicate.
  A projection with the swaption calibration's Jacobian leaves the two
  where they are, in the model's input. Prices are unchanged.
- **Monotone convex discount curves.** `Curves.DiscountCurveInterpolation`
  has two new values, `MonotoneConvex` and `MonotoneConvexAmeliorated`:
  Hagan and West's forward rate, continuous, keeping each segment's
  average forward rate, and monotone and convex where those averages are.
  The plain one is local: a pillar moves the forward rate only on the
  segments next to it and the next ones out. The ameliorated one is
  smoother, with the paper's lambda of 0.2, and reaches one segment
  further. The forward rate is not floored at zero. Every function that
  takes an interpolation takes them, the OIS, term rate and cross
  currency strips among them. The manual's appendix says where they
  differ from the paper.
- **`CreditOption.greeksIndexCdsOptions` has the ISDA curve's
  sensitivities.** A new input, `conversionCurve`, between
  `discountCurve` and `volatilities`, given by default as the others
  are - so the greeks have one input more than they had: the price's derivative with respect to each log discount
  factor of the ISDA curve the strikes are converted on. An index
  option's price moves with that curve as much as with the valuation
  curve, and for a payer the other way, so where the two move together
  the sensitivity to rates is both. It covers the exercise price, the
  strike the surface is read at, and under LognormalSpread the upfronts
  the payoff is taken on. A lone option under LognormalSpread takes
  about three quarters longer with it; the options of a book with the
  same index and expiry share the work, and inputs without
  `conversionCurve` costs what it did.
- **`IsdaCds.isdaCdsDiscountCurveJacobian`.** How the ISDA curve's log
  discount factors move with the deposit and swap rates it is
  bootstrapped from, by bootstrapping again from each rate moved. With
  `Data.Greeks.project` it takes the `conversionCurve` sensitivities on
  to those rates, as the input `isdaQuotes`: the ISDA curve is a
  conversion curve with quotes of its own, apart from the quotes the
  valuation's curves are built from.
- **The Jacobians of what is converted on the ISDA curve have its
  sensitivities.** Five Jacobians have a new input, `conversionCurve`,
  always there and after their others - so each has one input more than
  it had: one row, `conversionCurve`, with the ISDA curve's log discount
  factors as `greeksIndexCdsOptions` names them, so that greeks
  projected through them add up to one input, which
  `isdaCdsDiscountCurveJacobian` takes on to the ISDA curve's rates.
  Before, risk taken back to quotes through them held the ISDA curve,
  and disagreed with bumping its rates.
  `IsdaCds.cdsCurveFromSpreadsJacobian`,
  `IsdaCds.indexCdsQuotesFromSpreadsJacobian` and
  `IsdaCds.indexCdoQuotesFromReferenceSpreadsJacobian`: the upfronts
  move with the curve at the spreads held, so names, indices and tranche
  references quoted in spreads now have risk to the ISDA rates.
  `CreditOption.impliedIndexCdsVolatilitiesJacobian`: a volatility
  implied from a quote sheet moves with the curve by minus its option's
  own sensitivity over its vega, so an option quoted on the sheet is
  left with no risk to the ISDA curve, as it is worth its quote.
  `CreditOption.calibrateIndexCdsSabr`'s `curveJacobian`, and so the
  calibration's `jacobian()`: the forwards, and the spreads of strikes
  quoted in price, are the conversion's, and alpha, rho and nu move with
  both. For a curve quoted in spreads the ISDA curve's part costs about
  what the spreads' part does.
- **`Data.FxForward.applyDelivery`.** What a physically settled FX
  forward becomes on its delivery date: its two amounts, a
  `CashflowList` in each currency, base first. A cash-settled forward
  (an NDF) exchanges no currencies, so it throws: `applyFixing` gives
  the net amount it pays.
- **The Cheyette model.** `RatesOption.CheyetteModel` is one-factor
  Hull-White with a volatility that moves with a swap rate, the
  quasi-Gaussian model with the skew of Andreasen's "Turbo charging the
  Cheyette model": between two exercise dates the volatility is the
  period's volatility times 1 + skew (S - S0), S the rate of the swap
  entered at the period's end. A skew of 0 is the Hull-White model, as
  `RatesOption.LgmModel` is.
  `RatesOption.calibrateCheyetteTermRate` and `calibrateCheyetteOis` fit
  it to swaptions' PVs on any swaption model, a Bermudan's coterminals
  for instance, with the mean reversion given: the volatilities to
  swaptions, and each period's skew to skewSwaptions, the same swaptions
  at another strike, or every period at a skew given. The result has the
  errors and a Jacobian to the swaption model, the curves and the mean
  reversion, as `LgmCalibration` has.
  `pvSwaptionCheyetteTermRate`, `pvSwaptionCheyetteOis`,
  `pvBermudanSwaptionTermRateCheyette` and `pvBermudanSwaptionOisCheyette`
  price on a finite difference grid in the model's two states, with the
  fully implicit scheme of Andreasen and Huge's "Finite difference based
  calibration and simulation", and `greeksSwaptionsCheyetteTermRate`,
  `greeksSwaptionsCheyetteOis`, `greeksBermudanSwaptionsTermRateCheyette`
  and `greeksBermudanSwaptionsOisCheyette` give the greeks from that
  scheme's own adjoint. The calibration runs the scheme forwards, so the
  calibrated model prices its swaptions back to rounding on any grid.
  With no skew a Bermudan's value is that of the LGM model calibrated to
  the same swaptions, to 0.1%. The model has a skew and no curvature of
  the smile, one factor, and no stochastic volatility.
  `pvCapFloorCheyetteTermRate` prices a cap or floor on a term rate in
  the model, each caplet an option on the two bonds of its period, and
  `pvCmsSwapCheyette` and `pvCmsCapFloorCheyette` CMS coupons, caps and
  floors: on a fixing date the model's states give the swap rate and the
  bond to the payment date, so the convexity adjustment is the model's
  own, with no annuity mapping. `greeksCapFloorsCheyetteTermRate`,
  `greeksCmsSwapsCheyette` and `greeksCmsCapFloorsCheyette` give their
  greeks. Each fixing date has a grid as wide as the states can be by
  then, so that a coupon fixing soon is not on a few points of a grid
  for the model's last date.
  `CheyetteModel`, `CheyetteSwapRate` and `CheyetteCalibration` have no
  constructors: a calibration makes them, and they are saved and read
  back as they are.
- **CMS in the LGM model.** `RatesOption.pvCmsSwapLgm` and
  `pvCmsCapFloorLgm` price a CMS swap, cap or floor in an `LgmModel`,
  and `greeksCmsSwapsLgm` and `greeksCmsCapFloorsLgm` give their greeks.
  On a fixing date the model's state is normal and the swap rate and the
  bond to the payment date are known in it, so a coupon is an integral
  over the state, by Gauss-Legendre quadrature in pieces that end at a
  floor's and a cap's strikes: the convexity adjustment is the model's
  own, with no annuity mapping and no swaption model. It is what
  `pvCmsSwapCheyette` gives on a model with no skew, without the grid. A
  coupon may fix after the model's last date.
- **The Cheyette model calibrated to caps.**
  `RatesOption.calibrateCheyetteMeanReversionTermRate` calibrates to
  swaptions as `calibrateCheyetteTermRate` does and fits the mean
  reversion to caps and floors: the one at which they are together
  worth, in the model calibrated to the swaptions, what they are on a
  caplet model. The swaptions set how much each swap rate moves, and the
  mean reversion how much of that is the short end's. Its result, a
  `CheyetteMeanReversionCalibration`, has each cap's error, and a
  Jacobian with the caplet model among its inputs where the mean
  reversion was.
  `RatesOption.calibrateCheyetteCapFloorTermRate` calibrates to the
  caplets of a cap or floor in place of swaptions, a period for each
  coupon on the coupon's own rate, with each skew from a second cap at
  other strikes or given. Each caplet is fitted on the grid that
  `pvCapFloorCheyetteTermRate` prices it on, so the calibrated model
  prices its caplets back. With `atTheMoney` each
  caplet is struck at its coupon's forward, whatever strike it has, a
  skew's as far from it as it was given, and the Jacobian has those
  strikes moving with the curves, as the swaptions' calibrations do.
- **An appendix on where the implementations differ from their references.**
  The manual's appendix A lists, by method, where an implementation
  departs from the article it cites or adds a component of its own, with
  the formulas and the reason: Hagan's and Antonov's SABR, the SABR
  fits, caplets on compounded overnight rates, the LGM, Cheyette and
  Markov-functional models, CMS replication, implied volatility, index CDS
  options and FX smiles. The descriptions of the functions and types concerned
  refer to its sections, and its last section lists the choices whose
  reasons the source does not record.
- **Caps on compounded overnight rates in the Cheyette model.**
  `RatesOption.pvCapFloorCheyetteOis` prices a cap or floor on a
  compounded overnight rate, and `greeksCapFloorsCheyetteOis` gives its
  greeks. A coupon's rate is not known until its window ends, and is not
  a function of the model's two states by then, so a caplet is valued on
  the grid where its window starts, with the window in closed form: the
  volatility through the window as it is at each point of the grid,
  which is Black's formula on a bond, and a term for how the volatility
  moves with the state through the window, to first order. With no skew
  it is Hull-White's price. With a skew, against a simulation of the
  model, a caplet on three months is within about 0.01 of a basis point
  of rate at a volatility of 100 basis points and within 0.06 at 150,
  and one on a year's compounding within 0.05 to 0.2, and 0.4 at a
  volatility of 150 basis points with a lognormal skew.
  `RatesOption.calibrateCheyetteCapFloorOis` calibrates to such a cap's
  caplets, with the model's dates in the middles of the coupons'
  windows and the periods fitted together, as the LGM model's are, and
  `calibrateCheyetteMeanReversionOis` fits the mean reversion to such
  caps on top of swaptions on overnight-indexed swaps. A window that
  runs past the model's last date has the last period carried on to its
  end.
- **The LGM model calibrated to caps.**
  `RatesOption.calibrateLgmCapFloorTermRate` and
  `calibrateLgmCapFloorOis` calibrate to the caplets of a cap or floor
  in place of swaptions, a variance for each coupon, and the calibrated
  model prices the caplets back as a `CapletModelLgm`. For a term rate
  the model's dates are the fixing dates. For a compounded overnight
  rate they are the middles of the windows that the rates are observed
  over, with the last one's end, and the variances are found together:
  on the windows' ends each variance found would carry twice the last
  one's error. `RatesOption.calibrateLgmMeanReversionTermRate` and
  `calibrateLgmMeanReversionOis` calibrate to swaptions and fit the mean
  reversion to caps and floors on top, as
  `calibrateCheyetteMeanReversionTermRate` does: the one at which the
  caps together are worth what they are on a caplet model. The result,
  an `LgmMeanReversionCalibration`, has each cap's error, and a Jacobian
  with the caplet model among its inputs where the mean reversion was.
  All four take `atTheMoney`.
- **`atTheMoney` on the LGM and Cheyette calibrations.**
  `RatesOption.calibrateLgmTermRate`, `calibrateLgmOis`,
  `calibrateCheyetteTermRate` and `calibrateCheyetteOis` strike each
  swaption at its swap's forward rate on the curves with it, whatever
  strike the swaption has, and the Cheyette ones each skew's swaption as
  far from that forward as it was given from the volatility's. It is what
  a trade with no strike of its own is calibrated to, a CMS swap or a
  range accrual. The strikes move with the curves, and the Jacobian has
  them moving: greeks projected through it are what bumping a curve and
  calibrating again at the money gives. With swaptions struck at the
  money by hand, the Jacobian holds their strikes, and a CMS swap's curve
  risk was 0.3% off a bump that struck them again.
- **`RatesOption.LgmModel.makeZeroVariance`** and
  **`RatesOption.CheyetteModel.makeZeroVariance`** make the model with no
  variance as of a valuation date, the Cheyette one up to a last date:
  the curve moves along today's forwards and nothing is random, so an
  option in it is worth what its best exercise gives on today's curves,
  its intrinsic value, or nothing. They are the one way to make a model
  without calibrating it.
- **`RatesOption.CapletModelLgm`** is the LGM model as a caplet model, so
  `pvCapFloorTermRate` and `pvCapFloorOis` price a cap or floor in the
  one-factor Hull-White model: Black's formula on the rate shifted by one
  over the year fraction, with the variance from the model's zeta and
  mean reversion, and for a compounded overnight rate the variance that
  it still gathers within its period.
- **`Data.IndexCdoSpreadReferenceQuotes.trancheFactors`**, as
  `Data.IndexCdoQuotes` has: each row's outstanding notional per unit of
  quoted notional, its width times the index factor over its quoted width.
- **`CreditOption.indexCdsVolatilityHedges`** gives the hedge trades of an
  index option volatility surface: an option of one type, payer by
  default, at each quote's expiry and strike, of notional 1 unless
  notionals are given, on the index as it stands. On an interpolated
  surface their greeks go to `Curves.hedgeNotionals` as they are; on a
  SABR calibration, projected through its Jacobian to volatilityQuotes,
  three hedges a date are used.
- **Clean par spreads and risky annuities of a CDS or index CDS trade.**
  `Curves.cdsAnalytics` and `Curves.indexCdsAnalytics` give a
  `Curves.CreditAnalyticsResult`, priced as `pvCds` and `pvIndexCds` price it.
  It holds the legs' values, the dirty and the clean risky annuity (RPV01),
  the clean par spread, and the clean upfront at the trade's own coupon. Clean
  means as the market quotes them: the coupon accrued to the valuation date
  is paid back on the cash settlement date, three business days on, as the
  CDS strips take quotes. So the par spread and upfront are the ones
  `impliedCdsCurve` and `impliedIndexCdsQuotes` imply.
- **Tranche breakevens.** `CreditCorrelation.indexCdoAnalytics` gives an index
  tranche's legs, clean RPV01, breakeven running spread and breakeven clean
  upfront, priced as `pvIndexCdo` prices it. It also gives the expected loss
  and recovery to maturity and, on base correlations, the base correlations
  at the attachment and the detachment.
- **Nth-to-default breakevens.** `CreditCorrelation.nthToDefaultAnalytics`
  gives an nth-to-default's legs, clean RPV01, breakeven running spread and
  breakeven clean upfront, priced as `pvNthToDefault` prices it. It also gives
  the probability of the rank-th default by maturity and that default's
  expected loss.
- **Bespoke tranches and CDSs leg by leg.** `CreditCorrelation.bespokeCdoAnalytics`
  and `CreditCorrelation.bespokeCdsAnalytics` price a bespoke tranche or CDS as
  `pvBespokeCdo` and `pvBespokeCds` do. Their `legs`, a `BespokeLegsResult`,
  give a row per leg: its kind (`Data.BespokeLegType`), its value and, for a
  coupon leg, its risky annuity. They also give the clean RPV01, the clean value
  and the breakeven spread change, the spread which, added to every coupon of
  every coupon leg, leaves no clean value. The tranche's result adds its
  expected loss and recovery to its end date and its base correlations; the
  CDS's adds its name's default probability.
- **A range accrual leg coupon by coupon.** `RatesOption.pvRangeAccrualLeg`
  prices a range accrual leg on its own, as `pvInterestRateLegsInstrument`
  prices it, to the same PV. Its `RangeAccrualLegPvResult` gives, for each
  coupon still to be paid, the rate paid on the days in range, the mean share
  of days in range, and the Markov term a floating coupon not yet fixed adds,
  E[(R + s) share] - (F + s) E[share]. It also gives the coupon rate (their
  sum), the discount factor and the value.
- **The volatility a swaption's or cap's price implies.**
  `RatesOption.SwaptionPvResult.normalVolatility` and
  `RatesOption.CapFloorPvResult.normalVolatilities` hold the normal
  (Bachelier) volatility that each option's price implies at its strike,
  over the variance time the models take. It is the model's volatility at the
  strike, whatever the model, and NaN where none is left: on the expiry date,
  or for a fixed caplet.
- **`RatesOption.CmsModel.replicationLimit`.** How far either side of the
  swap rate's forward the replication's integrals reach at most, which
  was 100% of rate, hard-wired, and is that by default. Under a lognormal
  or a normal smile it changes nothing. Under a SABR smile by Hagan's
  expansion the wing's options are not negligible at the limit, and on
  long coupons the limit sets the convexity adjustment: with a volatility
  of volatility of 0.3, moving it to 50% or to 200% changes a ten-year
  coupon's adjustment by -1.3% and +0.4%, and a twenty-year one's by -17%
  and +14%. It is part of the model, to be chosen or calibrated as the
  mean reversion is. The manual's appendix has the numbers.
- **A Cheyette skew that is given is an input of the calibration's
  Jacobian.** With no skew swaptions or caps, `calibrateCheyetteTermRate`,
  `calibrateCheyetteOis`, `calibrateCheyetteCapFloorTermRate`,
  `calibrateCheyetteCapFloorOis`, `calibrateCheyetteMeanReversionTermRate`
  and `calibrateCheyetteMeanReversionOis` take one skew for every period.
  The Jacobian now has the input `skew` for it, one number as
  `meanReversion` is: each period's skew moves with it one for one, and
  the volatilities to keep the target PVs met, so a book's risk to the
  model's skews and volatilities projects to it. A fitted skew is no
  input, as before.

### Changed

- **An index CDS option at a strike the exchange model does not reach is
  priced, as Martin has it.** In `LognormalExchange`, a strike spread so
  low that the strike leg has no value (below about 2.5 basis points on
  an index with a coupon of 100, a price far above par) was an error. The
  payer is then exercised whatever happens: it is worth the forward, and
  the receiver nothing, at any volatility, which is where the model's own
  values go as the strike comes down.

- **`atTheMoney` strikes the caps too in the mean reversion's
  calibrations.** `calibrateLgmMeanReversionTermRate`,
  `calibrateLgmMeanReversionOis`, `calibrateCheyetteMeanReversionTermRate`
  and `calibrateCheyetteMeanReversionOis` struck the swaptions at their
  forwards with it and left the caps and floors at the strikes they were
  given. Each coupon of the caps and floors is now struck at its rate's
  forward as well, and the Jacobian has those strikes moving with the
  curves, as it has the swaptions'. A cap given a strike of 0 with
  `atTheMoney` was fitted as it was given, nearly all intrinsic value,
  and gave a mean reversion several times too high.
- **The Cheyette calibrations to caplets are about three times faster.**
  39 caplets with their skews, on 301 by 21 points and 400 steps, take
  4.5 seconds where they took 14. The values are the same.
- **The error for a date after a Cheyette model's last date says what to
  do.** It names the date and the model's last date, says that the model
  is not extrapolated, and to calibrate it to dates that reach the
  trade's last exercise or fixing.
- **The LGM model's zeta carries on after its last date.** `LgmModel`
  had zeta stay at its last value after its last date: no volatility
  from there on. It now carries on at the rate it rose over the last
  interval, the model's volatility there kept. Whatever looks past the
  last date is worth what that gives: the last coupon of an overnight cap
  on a model calibrated to swaptions, which ends about where that
  coupon's window starts, has its window's variance, some 7% more value
  at the money for a year's compounding starting in two years; and a
  callable leg's or a range accrual's coupons that fix after the last
  call date, and a CMS coupon that fixes after the last date, have the
  variance of the time since. A swaption or a Bermudan priced on the
  model it was calibrated for is as it was: none of its dates is after
  the last. A model with no variance has none after its last date. It
  is not a setting: the manual's section on a model's last date, in
  appendix A, says what each model is taken to be after it and why. The
  Cheyette model is not extrapolated, but for a compounded overnight
  caplet's window.

- **The Cheyette model is three to ten times faster**, with the same
  values to rounding: a skewed Bermudan in 32 ms where it took 89, a 3
  year cap in 11 ms where it took 143, a CMS swap's greeks in 51 ms
  where they took 593, and a skew calibration in 0.4 s where it took
  4.2. A calibration to 20 expiries with skews, at the money, takes
  0.6 s where it took 3.1, and one with a skew given 0.26 s where it
  took 0.97. Caps, CMS legs, `greeksSwaptionsCheyetteTermRate`,
  `greeksSwaptionsCheyetteOis` and the calibrations use several
  threads, as the credit correlation pricers do; the QELIB_THREADS
  environment variable sets how many.
- **Calibrated models have no constructors.** `RatesOption.LgmModel`,
  `LgmCalibration`, `SwaptionSabrCalibration`, `CapletSabrCalibration`,
  `CreditOption.IndexCdsSabrCalibration` and
  `FxOption.FxVolatilityCalibration` are made by their
  calibration functions alone, as `CheyetteModel` and
  `CheyetteCalibration` are. Each is still saved and read back as it is
  (to_string and from_string, or a file), with nothing calibrated again.
  A call of `RatesOption.LgmModel(...)` with dates and zetas no longer
  works: calibrate one, or read one that was saved.
- **`CreditCorrelation.indexCdoHedges` takes quoted notionals**, as
  `Data.IndexCdo.makeStandard` does, so tranche hedges are on the same
  basis as `Curves.indexCdsHedges`, whose notionals are the index's
  original notional. It took current notionals, the quoted notional times
  the row's tranche factor. Nothing changes at version 1, where the tranche
  factor is 1. After a credit event, `Curves.hedgeNotionals` on its trades
  now gives quoted notionals: divide an old current notional by the
  tranche factor.

- **Accrual rebate at a credit event.** When a coupon date falls between
  the event determination date and the auction settlement date, the
  `applyCreditEvent` functions of `Data.Cds`, `Data.IndexCds`,
  `Data.IndexCdo`, `Data.BespokeCdo`, `Data.BespokeCds` and
  `Data.NthToDefault` now pay the full coupon on the notional taken out on
  that coupon date, and return the excess over the accrued coupon at the
  auction settlement, as cleared trades settle. They settled the accrued
  coupon at the auction settlement, and the coupon date paid nothing on
  that notional. The totals are unchanged; the full coupons are new
  cashflows after the others. Without such a coupon date nothing changes.
  The rebate goes to the position the event settles: a trade made after
  that coupon date, first accruing from it, gets the rebate too, though it
  did not pay the coupon - its fixed coupon from the day after the event
  determination date to the coupon date. So a version's quotes observed
  then convert as the market's identity has it: the old upfront is the
  new one, plus the defaulted names' claim and their accrual rebate (and
  their accrued since the coupon, which the old version's trade receives).
- **A credit event's backstop moves with the event.** A standard contract
  - `Data.Cds`, `Data.NthToDefault`, `Data.IndexCds`, `Data.IndexCdo`, and
  through its index `Data.IndexCdsOption` and
  `CreditOption.applyCreditEventToIndexCdsOptionQuotes` - now takes an
  event whose credit event date is on or after the earlier of its
  protection start and ISDA's backstop, 60 days before the event
  determination date. It took only events from its protection start, 60
  days before its trade date, so an option on the version traded more than
  60 days after the event, which still delivers the defaulted name's
  settlement, got no loss. A CDS or nth-to-default must also have been
  traded on or before the auction date - read from its protection start,
  which the generators set 60 days before the trade date, so its
  protection must start at least 60 days before the auction date - so a trade on a name trading again after its auction
  under the same four key starts afresh. Bespoke tranches and CDSs keep
  their own protection periods.
  `Curves.applyCreditEventToIndexCdsQuotes` and
  `Curves.applyCreditEventToIndexCdoQuotes` discount the cash on its new
  dates.

### Fixed

- **A Cheyette model with no skew has sensitivities to its skews.** With
  every skew exactly 0 the grid has one point in the skew's state, and
  the greeks to the model had 0 for each skew, where a skew of 0.000001
  gave the right numbers. The greeks now have each skew's sensitivity
  at no skew too, also for a period with no skew among others that have
  one. Prices are unchanged. The calibrations'
  Jacobians at a skew given as 0 were built on those greeks.
- **CMS descriptions said the annuity mapping's slope is held in the
  sensitivities.** It has moved with the discount curve since 0.1.0. The
  descriptions of `RatesOption.CmsModel`,
  `greeksInterestRateLegsInstruments`, `greeksBespokeCdos` and
  `greeksBespokeCdss` now say so. The `LognormalExchange` description
  also had the strike that the model does not reach as a very low price
  strike: it is a very low spread strike, a price far above par.
- **A loss reaching a tranche's detachment exactly wipes it out.**
  `Data.IndexCdo.applyCreditEvent` and `Data.BespokeCdo.applyCreditEvent`
  left a floating-point leftover of a tranche whose loss reached its
  detachment exactly - a 10% name at 30% recovery against a 3-7% tranche
  left 0-1.4e-17 - which the pricers then refused. Less than 1e-12 of the
  pool left now counts as nothing: the tranche ends, its protection pays
  its whole notional and the coupon settles on all of it.

## 0.4.0 - 2026-11-26

### Summary

- **Breaking changes.** A credit index's version after a credit event is
  now described on its own outstanding notional, as the market quotes it.
  Index and tranche objects saved by 0.3.0 after version 1 no longer load.
  `Data.FxRate` takes the date it is observed on. Government z-spreads take
  an optional settlement curve. The flat-spread conversions,
  `Data.BespokeCds`, `Curves.termRateHedges` and index option quote sheets
  change their inputs. Interface changes, below, says what to change.
- **Implied quotes.** CDS and index CDS quotes, swaption, cap, FX and
  index CDS option volatilities, and base correlations, each implied by
  the curves, model or surface that prices them.
- **Credit.** Robust CDS strips correct the quotes they cannot match. New
  quote types hold CDS and index quotes in flat spreads. Index CDS options
  can now use the SABR model. The index and tranche greeks give each
  name's jump to default. Credit events can settle as of the end of the
  valuation date.
- **FX.** FX options are valued at a time of day, to their expiry cut. A
  spot rate can be moved to another date, as a theta needs.
- **Rates.** A rates model's density can be shocked. The SABR calibrations
  and the caplet strip have a Jacobian to the curves.
- **Numerics.** Black and Bachelier implied volatilities and the normal
  distribution use Jäckel's methods.
- **Tools.** The SPI log tools ship with qeLib. Each reported cashflow has
  a type.

### Interface changes

These may need changes to workbooks and scripts written for 0.3.0.

- **A government z-spread is matched by the value today, the settlement
  amount on its own curve.** `Bonds.governmentBondZSpreadPrice` and
  `governmentBondZSpread`, and the bills' `governmentBillZSpreadPrice` and
  `governmentBillZSpread`, take an optional `settlementDiscountCurve`,
  typically OIS, as the government curve fits do. The price at a z-spread
  is now the one at which a trade is worth nothing today: its cashflows
  valued as `pvGovernmentBondZSpread` (`pvGovernmentBillZSpread`) values
  them - on the curve shifted by the spread from its base date, the
  valuation date - equal to its settlement amount discounted on the
  settlement curve, or on the curve itself if that is omitted. Before, the
  cashflows were taken to the settlement date on the curve alone and
  shifted from there, so a holding valued at its z-spread was not worth its
  price, and a security a fit with an OIS settlement curve reprices had a
  small z-spread over it. Now it has none. The spread shifts from the
  valuation date, not settlement, so z-spreads differ slightly even with no
  settlement curve.

- **The flat-spread conversions take and give the spread quote types.**
  `IsdaCds.cdsCurveFromSpreads` and `cdsCurveFromSpreadsJacobian` take a
  `Data.CdsSpreadCurve`, `indexCdsQuotesFromSpreads` and its Jacobian a
  `Data.IndexCdsSpreadQuotes`, and `indexCdoQuotesFromReferenceSpreads`
  and its Jacobian a `Data.IndexCdoSpreadReferenceQuotes`, each with the
  recovery rate, the ISDA discount curve and the holiday calendars, in
  place of the type's fields as arguments. The quotes must be observed on
  the discount curve's base date, the trade date, which the conversions
  used to set. `IsdaCds.cdsCurveToSpreads` gives a `Data.CdsSpreadCurve`,
  not an array, and refuses a curve whose quotes have different coupons
  or that has no quotes. What they give is unchanged.

- **An index version after a credit event is in the market's convention.**
  A version is now described on its own outstanding notional, as the index
  administrator publishes it. What describes a version carries its index
  factor, `indexFactor` (1 by default, and at version 1): `Data.IndexCds`,
  `Data.IndexCdo`, `Data.IndexCdsQuotes`, `Data.IndexCdoQuotes`,
  `Data.IndexCdsSpreadQuotes` and `Data.IndexCdoSpreadReferenceQuotes`,
  and `IndexCds.makeStandard` and `IndexCdo.makeStandard` take it.
  `Data.IndexCdsKey` only identifies the version. The constituents' weights of an
  `IndexCds` or `IndexCdo` add up to 1: each name is 1/124, not 0.008,
  once 1 of 125 has defaulted. Tranche points and `Data.BaseCorrelation`
  detachments are fractions of the version's outstanding notional:
  (X - L) / (1 - w) for a point X of the previous version, w the
  defaulted weight and L its loss, the senior tranche detaching at 100%.
  At 30% recovery on 1 of 125 names, 0-3% becomes 0-2.4597% and 3-7%
  becomes 2.4597-6.4919%. `IndexCds.applyCreditEvent`,
  `IndexCdo.applyCreditEvent`, `BaseCorrelation.applyCreditEvent` and the
  three `applyCreditEventTo...Quotes` functions give the next version in
  these units, and everything that takes a version reads them: the index
  strip, the index and tranche pricers, base correlation calibration and
  mapping, `impliedBaseCorrelation` and the option pricers.
  `indexFactor()` on an index or tranche is now its `indexFactor`
  attribute, and `outstandingFactor()` the factor times the weights' sum
  (which differs for a part of a version-1 index). The market still names
  a tranche by its points at version 1, its quoted points:
  `Data.IndexCdo` carries `quotedAttachment` and `quotedDetachment`, and
  `Data.IndexCdoQuotes` (and the spread reference quotes)
  `quotedAttachments` and `quotedDetachments`, required arguments right
  after the points (and after them in `IndexCdo.makeStandard`), the
  points themselves while the index factor is 1. `makeV1` on each of the
  three makes one on version 1 with the quoted points and factor filled
  in. The tranche factor, `trancheFactor()` (`trancheFactors()` on
  the quotes), is the outstanding notional per unit of quoted notional:
  the width times the index factor over the quoted width - in Markit's
  CDX.NA.HY 33 example, 0.9395 for the 0-15% equity and 0.99858 for the
  35-100% super senior. The credit events keep the quoted points and set
  the factor. A trade's notional is its current notional, which its legs
  are on: `IndexCds.makeStandard` is given the original notional and
  applies the index factor, and `IndexCdo.makeStandard` (and
  `generateIndexCdo`) the quoted notional and applies the tranche factor -
  10m quoted at a tranche factor of 0.8133 is a trade of 8.133m. Before,
  `IndexCdo.makeStandard` took the current notional; calls after version
  1 must give the quoted one. Upfronts and deltas stay
  per unit of each tranche's and index's own outstanding notional, and an
  index option's `settledLoss`, prices and exercise price stay per unit of
  original notional. Values and risks are unchanged: tests price each
  next version both ways, in the market's convention and in the original
  notional's units, and get the same value. Bespoke tranches keep their
  pool's original notional.

  This breaks objects made after version 1 in the previous convention. An
  `IndexCds` or `IndexCdo` after version 1 whose weights do not add up to
  1 is refused, so one saved by 0.3.0 fails to load rather than pricing
  wrongly. Make it again with its index factor, its weights over the
  factor, its points over the factor and its quoted points. Code making a
  tranche or tranche quotes passes the quoted points after the points, or
  uses `makeV1` at version 1. The notes on the
  quote conversions now say when the next version trades: once the
  Determinations Committee has announced the event, around its event
  determination date, for the events covered (not restructuring).
- **An index option quote sheet keeps the version its options were traded
  on.** Options keep referencing their version for their whole life, and
  dealers keep quoting them on it after a name defaults.
  `CreditOption.applyCreditEventToIndexCdsOptionQuotes` now takes only the
  sheet, the index as its options stand and the event. It keeps the
  sheet's key, strikes, prices, forward and reference as quoted, adds the
  names' loss to its `settledLoss` as for a traded option, and gives the
  index's next version. It no longer converts the reference, and accepts
  a sheet observed on any date. `settledLoss` is now the loss since the
  key's version. `impliedIndexCdsVolatilities` and the functions that
  take a sheet accept an index of the sheet's version or a later one: the
  current version, as the same events leave it, on the names left's
  curves. `impliedIndexCdsOptionQuotes` takes `quotesKey`, the version the
  options were traded on, after `settledLoss`. A sheet saved after an
  event on the next version's key no longer fits its options: apply the
  events to the sheet as quoted. Values are unchanged.
- **`Data.BespokeCds` takes a fixed recovery for each contingent leg.**
  `fixedRecovery` is empty, or has one recovery for each contingent leg, in
  the order of `contingentLegs`. Each leg pays one minus its own recovery,
  in `CreditCorrelation.pvBespokeCds`, its greeks and
  `Data.BespokeCds.applyCreditEvent`. Before, `fixedRecovery` had at most
  one entry, which applied to every leg. A swap with one contingent leg is
  unchanged. A swap saved by 0.3.0 with one fixed recovery and several
  contingent legs no longer loads: give the recovery once for each leg.
- **`Curves.termRateHedges` takes the overnight index.** `overnightIndex`,
  the third input, is the currency's overnight index, the one the OIS strip
  given to `Curves.termRateStrip` was built on. The overnight leg of each
  basis swap hedge names it, so a book that holds the hedges knows which
  index's curve and fixings that leg takes. Before, the leg named no index.
  Calls must add it after `index`.
- **`Data.FxRate` has an observation date.** `observationDate`, its first
  input, is the date the rate is observed on, and its spot date is
  `spotDays` business days after it. Before, the spot date was taken from
  the discount curves' base date. Each FX pricer, strip, hedge and
  cashflow function now refuses a rate observed on another date than its
  curves' or quotes' base date. A fixing applied to a trade must be
  observed on the trade's fixing date: `Data.FxForward.applyFixing`,
  `Data.FxVanillaOption.applyExpiry` and `Data.CrossCurrencySwap.applyFxReset`
  (on `resetDate`). `Data.CrossCurrencySwap.makeStandard` and
  `Curves.fxSpotHedge` take a rate observed on their trade date. Calls
  must add the date before `baseCurrency`.

### Added

- **Quote types in flat spreads.** `Data.CdsSpreadCurve` is a name's CDS
  curve quoted in spreads: the fields of `Data.CdsCurve`, with one running
  coupon and a flat spread per quote in place of each quote's coupon and
  upfront. `Data.IndexCdsSpreadQuotes` is `Data.IndexCdsQuotes` with
  spreads in place of upfronts, and `Data.IndexCdoSpreadReferenceQuotes`
  is `Data.IndexCdoQuotes` with `referenceIndexSpreads` in place of
  `referenceIndexUpfronts`, under the same rules. None carries a recovery
  rate: the conversions are given the one the spreads are quoted with, so
  it is recorded once with the rest of the market data.
- **`IsdaCds.indexCdsQuotesToSpreads` gives a CDS index's quotes as an
  `IndexCdsSpreadQuotes`.** It is the inverse of
  `IsdaCds.indexCdsQuotesFromSpreads`, with the same recovery rate and
  discount curve: each upfront converted with the index's coupon on the
  series' maturity, the index priced as a single CDS, as CDSW quotes
  iTraxx and CDX. The key's index factor does not enter, since a version's
  upfronts are per unit of its own outstanding notional, after a credit
  event as before: a version kept in spreads converts to upfronts, takes a
  credit event with `Curves.applyCreditEventToIndexCdsQuotes`, and
  converts back. On the quotes `Curves.impliedIndexCdsQuotes` gives on the
  names' own curves, it gives the index's intrinsic spreads, and the index
  basis in spread.
- **The SPI log tools ship with qeLib.** `qeLib.log_tools()` says where
  they are for the running Python: `spi_log_to_python.py`, which turns an
  SPI function log into a Python script replaying every call
  (`--with-checks`: each result against the logged one, OK/DIFF/ERROR),
  `spi_log_to_excel.py`, which turns it into an Excel workbook, and
  `spi_log_to_excel_launcher.py`, which opens that in Excel with the
  add-ins (`--addins DIR`), in front of the window that asked for it, as
  `spi_log_to_excel.exe` does too - with `spi_replay`, which they read logs with,
  and the services' `.svo` files. The wheel carries them as
  `qeLib/log_tools`; the Excel zip's `spi_log_to_excel.exe` is as it was.
  The Python script needs nothing more; the workbook needs `openpyxl`, and
  opening Excel `pywin32`.

- **Credit event settlements as of the end of the valuation date.**
  `Data.ValuationContext` has a fourth flag, `eodCreditSettlements`, true by
  default. It says whether a credit event whose auction settlement date is
  the valuation date has already settled. If it is false, the event is
  still to settle, and quotes observed on that date are still the previous
  version's. `Curves.applyCreditEventToIndexCdsQuotes`,
  `Curves.applyCreditEventToIndexCdoQuotes` and
  `CreditOption.applyCreditEventToIndexCdsOptionQuotes` take an optional
  `valuationContext` and then convert quotes observed on the settlement
  date. The slice the event settles that day is paid in full. Quotes
  observed after the settlement date are still refused. With no context
  given, or the flag true, the results are unchanged. A trade's settlement
  cashflows on the valuation date follow `eodPayments`, as before.
- **A SABR smile per expiry for index CDS options.**
  `CreditOption.calibrateIndexCdsSabr` fits alpha, rho and nu to each
  expiry's quoted volatilities (`Data.IndexCdsVolatilities`), with beta
  given (1 by default, the lognormal spread). It gives an
  `IndexCdsSabrCalibration`: the smiles, the strikes as spreads, the fit's
  errors, and the Jacobian of the parameters to the quoted volatilities.
  The smiles, a `CreditOption.IndexCdsVolatilityCalculatorSabr`, are a
  volatility calculator for `pvIndexCdsOption`, `greeksIndexCdsOptions`
  and `indexCdsOptionDensity`, an alternative to
  `IndexCdsVolatilityCalculatorInterpolated`.
  - SABR is on the default-adjusted forward spread with the front-end
    protection, the forward the pricer prices at, held at the
    calibration's: the smile is sticky strike. Price strikes are converted
    to spreads as the pricer settles them. The volatilities are Hagan's
    lognormal expansion's.
  - Between expiries, the total implied variance is linear in time at a
    fixed moneyness; before the first and after the last, each one's smile
    applies.
  - The smile is smooth in the strike, so its density has no spike or step
    at a quote, and no wing to extrapolate. On quotes a little off a smooth
    smile, where linear or monotone cubic interpolation gives a negative
    density (a butterfly arbitrage), the SABR fit's is positive.
  - In the LognormalExchange convention the smile is a parametrisation of
    that convention's volatilities in the strike over the forward spread.
  - The smiles' parameters are alpha, rho, nu and the forward, for each
    expiry. The greeks to them project back with `Data.Greeks.project` and
    the calibration's `jacobian()`: to the quoted volatilities, and through
    the forwards to the survival, recovery and discount curves
    (`curveJacobian`). The curve greeks are then those of revaluing on a
    smile recalibrated to the same quotes. Without the projection, holding
    the smile, they differ by 0.2% to 0.8% of the curve delta near the money
    and 6% in the wing in the tests.

- **CDS and index CDS quotes implied by the curves.** The inverses of the
  credit strips, as `Curves.impliedInterestRateSwapCurve` is the OIS
  strip's.
  - `Curves.impliedCdsCurve` gives a `Data.CdsCurve` with each quote's
    upfront set to the one a survival curve implies. At that upfront, the
    quote's standard CDS, as the strips make it, reprices on the survival,
    recovery and discount curves. The curve given is a template: its
    maturities, coupons and conventions are kept, and its upfronts are not
    used.
  - With `par`, `Curves.impliedCdsCurve` sets each coupon to its par spread
    instead, with no upfront. The par spread is exact, since the upfront is
    linear in the coupon. A quote whose upfront does not fall with its
    coupon has no par spread, and the function says which quote it is.
  - `Curves.impliedIndexCdsQuotes` gives a `Data.IndexCdsQuotes` with each
    upfront set to the one the constituents' curves imply, for the index
    CDS that `Curves.indexCdsStrip` makes.
  - Stripping quotes and then implying them on the strip's curves gives
    them back, to the strip's tolerance. On the names' own, unadjusted
    curves, the index's implied upfronts are its intrinsic upfronts.
  - Other curves imply the quotes they stand for: for example slid,
    forward or bumped curves, or a credit event scenario's curves.

- **Swaption and cap volatility quotes implied by a model.**
  `RatesOption.impliedSwaptionVolatilitiesTermRate` and
  `impliedSwaptionVolatilitiesOis` take a `Data.SwaptionVolatilityQuotes`
  as a template, with any `SwaptionModel`, e.g. a SABR calibration's
  `model()`. They return the quotes with each volatility set to the one at
  which the quote's swaption has its premium in the model.
  `impliedCapVolatilitiesTermRate` and `impliedCapVolatilitiesOis` do the
  same for a `Data.CapVolatilityQuotes`, with any `CapletModel`: stripped
  caplet volatilities or SABR.
  - The volatilities are quoted as the template is, normal or lognormal at
    its shift, whatever the model's own quoting. The template's
    volatilities are not used.
  - Each quote's option is the one that the premium conversions and the
    calibrations take. The premium is a straddle's, so the volatility is
    the same whichever way the forward is off the strike.
  - The round trip holds. The caplet volatilities stripped from cap quotes
    imply them back, and a cube's own Black-Scholes model implies the cube.
    A SABR calibration implies its `modelVolatilities`, the quotes to
    within its fit. Calibrated again to what it implies, it implies the
    same.

- **FX volatility quotes implied by a surface.**
  `FxOption.impliedFxVolatilityQuotes` is the inverse of
  `calibrateFxVolatility`. It takes a `Data.FxVolatilityQuotes` as a
  template, with any `FxVolatilityCalculator`. At each expiry it returns
  the at-the-money volatility, the 25 delta risk reversal and butterfly
  and, if the template has them, the 10 delta ones of the surface's smile.
  - They are in the template's conventions: its delta types, at-the-money
    conventions and butterfly type. The template's values are not used.
  - The at-the-money volatility is the one at which the at-the-money
    strike, by its convention, has the smile's volatility. A broker
    butterfly is the volatility at which the strangle, struck at that
    volatility's own delta strikes, has the smile's price, less the
    at-the-money volatility. A smile butterfly's wings are found the same
    way, each at its own delta strike.
  - With `quoteTime`, the surface must be as of that time. The quotes are
    then given on whole days, as the market quotes them and as the
    calibration takes them.
  - The round trip holds. A calibration to 25 delta quotes meets them, and
    its surface implies them back: for SABR, Vanna-Volga and SVI, broker
    and smile butterflies, and spot and premium-adjusted deltas. With 10
    delta quotes the fit misses them; the quotes its surface implies, fitted
    again, are met and implied again.

- **Index CDS option volatilities implied by a surface.**
  `CreditOption.impliedIndexCdsVolatilitiesFromSurface` is the inverse of
  `calibrateIndexCdsSabr` and of `IndexCdsVolatilityCalculatorInterpolated`.
  It takes a `Data.IndexCdsVolatilities` as a template, with any
  `IndexCdsVolatilityCalculator`. Each quote is set to the volatility at
  which its option has the price it has on the surface.
  - The price is the out-of-the-money option's, the payer at strikes at or
    beyond the expiry's forward, as `impliedIndexCdsVolatilities` takes it.
  - The surface's convention and the result's are given separately, so
    the function also converts between LognormalSpread and
    LognormalExchange through prices. The template's strike quoting is
    kept, whatever the surface's.
  - The round trip holds. An interpolated surface implies its quotes back,
    in either convention and strike quoting. A SABR calibration implies its
    `modelVolatilities`; calibrated again to those, it meets them and
    implies them again.

- **Base correlations implied by a loss distribution.**
  `CreditCorrelation.impliedBaseCorrelation` takes a `Data.BaseCorrelation`
  as a template, with any `LossDistribution` of the pool. It returns each
  entry's base correlation: the one at which the Gaussian copula's base
  correlation distribution gives the equity tranche to the entry's
  detachment the expected loss the distribution gives it by its date.
  - It is `calibrateBaseCorrelationToExpectedLosses` on the distribution's
    expected losses. So each entry depends on its own date and detachment
    alone, whatever interpolation the result is priced with.
  - For a copula, e.g. NIG or RFL, the result is its base correlation
    skew. A Gaussian copula's is flat at its correlation. For base
    correlations interpolated or mapped from another pool, it is their
    values at the template's points.
  - The template's correlations are not used. An entry detaching at the
    pool's notional takes the base correlation of the highest detachment
    below it at its date, as `calibrateBaseCorrelation` has it.
  - The round trip holds. A base correlation distribution implies its own
    base correlations back, at its points and between them. The skew a
    NIG copula implies gives back the copula's expected losses.

- **FX options are valued at a time of day.** `FxOption.pvFxVanillaOption`
  and `FxOption.greeksFxVanillaOptions` take an optional `valuationTime`, a
  `Data.TimeOfDay`, applied on the curves' base date in its own time zone.
  - `Data.FxVanillaOption` has an optional `expiryCut`, a `Data.TimeOfDay`:
    the time of day at which it expires and, if cash-settled, at which its
    fixing is taken. `makePhysical` and `makeCash` take it last. An option
    without a cut expires at the New York cut, 10:00 America/New_York.
  - `Data.TimeOfDay` is a time of day local to a time zone, on no
    particular date: `hour`, `minute` and `timeZone`, an IANA name, UTC if
    omitted. The date it applies on is the context's: a pricer's valuation
    date, an option's expiry date. Its zones keep their current daylight
    saving rules for every year, so 10:00 New York is 15:00 UTC in winter
    and 14:00 UTC in summer. It is not FX-specific. `FxOption.fxCut` gives the
    market's standard cuts, named by the enum `FxOption.FxCut`: NewYork,
    10:00 New York; Tokyo, 15:00 Tokyo; and ECB, 14:15 Frankfurt. Any
    other cut, e.g. a local fixing's at 13:00 America/Sao_Paulo, is a
    `Data.TimeOfDay` of its own. Asia/Seoul, Asia/Taipei, Asia/Manila and
    Asia/Jakarta are among its zones, for the KRW, TWD, PHP and IDR NDO
    fixings.
  - The forward and the discounting stay on the dates. The variance runs
    from the valuation time to the cut: the surface's variance in
    proportion to the volatility time left, after Jäckel's time-weighted
    volatility. A weekend or a holiday takes little of it if the surface's
    days weigh so (`Data.FxVolatilityTimeWeights`), an event day more, and
    within a day it runs evenly.
  - On the expiry date the option keeps the variance left until the cut,
    and is worth its intrinsic value from the cut on. Before, it was worth
    its intrinsic value all day. `expiryTime` and `volatility` in
    `FxOption.FxVanillaOptionPvResult` are now exact to the second.
  - `FxOption.calibrateFxVolatility` takes an optional `quoteTime`, the
    `Data.TimeOfDay` the quotes were taken at on the valuation date, and
    `quotesCut`, a
    `Data.TimeOfDay` (the New York cut if omitted). The market quotes on whole days at any time of
    day, so each smile is fitted at the exact time from `quoteTime` to its
    cut, to quotes scaled to keep each option's variance. The model values
    and the Jacobian stay in the quotes' own terms. The surface is as of
    `quoteTime`: `FxOption.FxVolatilityCalculatorInterpolated` has it as
    `quoteTime`, and is otherwise as of the New York cut on its valuation
    date.
  - `Data.FxVolatilityTimeWeights` takes optional `intradayWeights`, 24
    weights for the hours of the UTC day (more in the London and New York
    sessions, say). They are scaled to average 1, so each day keeps its
    weight and only how it runs through the day changes. It also takes
    `timedEventDates`, `timedEventTimes`, each a `Data.TimeOfDay`, and
    `timedEventWeights`: an
    event at a time, such as the payrolls at 08:30 New York, adds its
    weight less its day's usual weight at that instant, and that variance
    is gone once it has happened. The events in `eventDates` have no time,
    and their weight is spread over their day. Whole days weigh as
    before.
  - `FxOption.FxVolatilityCalibration` keeps the `quotesCut` it was given,
    None for the New York cut, and `FxOption.fxVanillaOptionHedges` gives
    each hedge that cut. Before, the hedges always expired at the New York
    cut, so at a valuation time the hedges of quotes on another cut were
    not the quoted options. Take the hedges' greeks at the book's
    `valuationTime`.
  - `FxOption.fxRateDistribution` takes an optional `valuationTime` and
    `expiryCut`, each a `Data.TimeOfDay`: the rate's distribution as seen
    from a time of day, its variance to the cut as the pricer has it, so
    its call values are the pricer's PVs at that time. Without a valuation
    time it is on dates, as before.
  - Without a valuation time every result is unchanged, with or without a
    cut on the option. So is a calibration without a quote time. So is
    every result without timed events or hours' weights.
- **Each reported cashflow has a type.** `Data.CashflowListReported` has
  `types`, a `Data.CashflowType` for each cashflow, which says what the
  cashflow pays:
  - `Coupon`: fixed, floating, CMS and range accrual coupons, CDS and
    tranche premium coupons, and bond coupons.
  - `Notional`: cross currency swap notional exchanges, the payments of a
    notional payment leg, and the cash lent at a repo's start.
  - `Redemption`: a bond's principal, a bill's face amount, and a repo's
    repayment.
  - `Settlement`: a bond's or bill's settlement amount, and a cash-settled
    FX forward's net amount.
  - `Exchange`: the currencies a physically settled FX forward or FX
    option delivers.
  - `Exercise`: a cash-settled option's payoff, from a caplet or floorlet,
    a CMS cap or floor, a cash-settled swaption or FX option, or an index
    CDS option.
  - `Other`: the cashflows of a `Data.CashflowList`, which carry no type.

  A physically settled swaption or Bermudan exercised reports the swap's
  cashflows with their own types. In Python `types` is a list of strings,
  like `statuses`, and in Excel it is
  `qeLib.Data.CashflowListReported.types`. The dates, values and statuses
  reported are unchanged. `types` is optional when a list is made
  directly: omitted, each cashflow is `Other`, so a list saved by 0.3.0
  still loads.
- **`Curves.fxRateForward`, `Curves.fxRateSlide` and
  `Curves.fxRateAnchorBack` move a spot rate to another date.**
  `fxRateForward` gives the forward for a later date's spot date, observed
  on that date. `fxRateSlide` keeps the rate and moves its observation
  date. `fxRateAnchorBack` takes a rate observed on a later date back to
  the curves' base date: the rate whose forward for the later spot date is
  the rate given. They are a theta's moves of the spot rate, as
  `Curves.DiscountCurveForward`, `Curves.DiscountCurveSlide` and
  `Curves.DiscountCurveAnchorBack` are of a curve.
- **`Curves.cdsStripFlatHazardMakeRobust` strips CDS quotes that
  `Curves.cdsStripFlatHazard` fails on.** It keeps every segment's hazard
  rate between `limitMargin` and 10 less `limitMargin`, so that the
  resulting quotes can be bumped in a risk report and stripped again.
  Where no hazard rate in that range reprices a quote, it puts the
  segment's hazard rate at the end of the range the quote is beyond, and
  corrects the quote's upfront to the one that hazard rate gives. A quote
  that strips, but to a hazard rate less than `limitMargin` from 0 or 10,
  is corrected as well. It ends the curve at the first pillar
  where the survival probability is `minSurvival` or less, and leaves the
  later quotes out. It returns a `Curves.CdsStripFlatHazardRobustResult`:
  the survival curve, the resulting upfronts, each quote's status
  (`Matched`, `Lower`, `Upper` or `CutOff`), and the corrected CDS curve,
  which `Curves.cdsStripFlatHazard` strips to the same survival curve.
  With nothing corrected or left out, the survival curve is exactly
  `Curves.cdsStripFlatHazard`'s.
- **`Curves.cdsStripInterpolatedCumulativeHazardMakeRobust` does the same
  for `Curves.cdsStripInterpolatedCumulativeHazard`.** It starts from the
  curve of `Curves.cdsStripFlatHazardMakeRobust`, but decides for itself
  which quotes to correct and where the curve ends, since a flat hazard
  rate may not reach quotes the interpolation does. Should that start
  leave quotes corrected, it also solves from every segment at
  `limitMargin`, and keeps the result that corrects fewer. It solves the
  pillars together.
  A pillar is pinned `limitMargin` inside its limit, and its quote
  corrected, where repricing the quote would need a hazard rate over its
  segment below `limitMargin` or above 10 less `limitMargin`. A pinned
  pillar is freed again if its quote
  turns out to be within reach. If the solver stalls, the quote with the
  largest error is given up, with the status `Unmatched`, so the function
  always returns a curve. A pinned quote the curve still reprices is
  `Matched`. It returns a
  `Curves.CdsStripInterpolatedCumulativeHazardRobustResult`, with the same
  fields as the flat hazard one. It is idempotent: given its corrected CDS
  curve, it matches every quote. `LinearAverageHazard` can still give a
  negative hazard rate between pillars.
- **`IsdaCds.cdsStripRobustSpreadReport` reports a robust CDS strip in
  flat spreads.** For a curve quoted in spreads and converted by
  `IsdaCds.cdsCurveFromSpreads`, it takes the CDS curve and the `upfronts`
  and `status` of the robust strip's result, and returns an
  `IsdaCds.CdsStripSpreadReport`: each quote's quoted spread, the spread
  the stripped curve gives, its status, and a message for each quote that
  was not stripped as quoted, e.g. `5Y: the quoted 300.00bp is below what
  the other quotes allow. 557.14bp was used.` `summary()` gives the
  messages, one per line.
- **`IsdaCds.cdsCurveToSpreads` gives a CDS curve's quotes as flat
  spreads.** It is the inverse of `IsdaCds.cdsCurveFromSpreads`, with the
  same recovery rate and discount curve.
- **The tranche greeks give each name's jump to default.**
  `CreditCorrelation.greeksIndexCdos` and `CreditCorrelation.greeksBespokeCdos`
  give `jumpToDefault` when `inputs` names it: each trade's value with a
  name of the pool defaulted now, less its value, with a row for each name.
  The name is certain to have defaulted by every loss date, at its fixed
  recovery or its recovery curve's at the base date. The other names, the
  curves and the base correlations at today's points are held. The
  expected losses with each name defaulted come from the sweep that gives
  the loss distribution's sensitivities: each name is removed from the
  conditional distributions and added back with certain default. Each trade
  is then priced on them once per name. The result is the same as
  repricing with the name's survival curve defaulted at the valuation date.
  A credit event applied to the trade differs, because it settles the loss
  on its own date and moves the points the base correlations are read at.
  `jumpToDefault` is not a derivative, so it is left out when `inputs` is
  omitted, and `Data.Greeks.project` leaves it as it is. A distribution
  that can't default its names, such as a
  `CreditCorrelation.LossDistributionExpectedLosses`, fails.
- **`Curves.pvIndexCdsSubstitutions` and
  `CreditOption.pvIndexCdsOptionSubstitutions` price one name's curves
  substituted at a time.** Each takes the names' positions and a
  substitute survival curve for each, and optionally a substitute recovery
  curve. It gives the change in price from each substitution, with the
  other names held. The index CDS is a sum over its names, so only the
  substituted names' CDSs are priced. The option depends on the names only
  through its default-adjusted forward, so the forward, the strike
  conversion and its table of upfronts are built once. Each substitution
  then replaces its name's part of the forward and prices the option again
  on the same conversion. Both agree with repricing with the curves
  replaced, to rounding. A name's survival curve defaulted now,
  `Curves.SurvivalCurveFutureDefault` at its base date, gives its jump to
  default.
- **`RatesOption.SwaptionModelShocked` and `RatesOption.CapletModelShocked`
  shock a rates model's density.** A `RatesOption.RateDensityShock` is a sum
  of bumps. Each adds its amount, times a cubic B-spline in the strike, to
  every distribution's undiscounted call and put values. Its centre is an
  offset from each rate's forward, or a strike if absolute, and it reaches
  its width either side. The density changes by the bump's curvature: a
  positive amount moves probability out from the centre to either side.
  The probability and the forward are unchanged, so put-call parity holds.
  Every pricer on the shocked model sees the shocked density: swaptions,
  caps, floors, range accruals, CMS coupons through their replication, and
  the Markov functional model built on it. The amounts are the model's
  last parameters, "density shock 1" and so on, so a book's greeks to the
  model include each bump.
  With `units` set to `StandardDeviations`, the centres and widths are
  multiples of each distribution's at-the-money standard deviation, the
  square root of 2 pi times its at-the-money call value. That is a normal
  rate's standard deviation exactly. So one shock lands at the same
  moneyness at every expiry and tenor. With `amountType` set to
  `NormalVolatility`, an amount is a change of normal volatility at the
  bump's centre. The bump then adds Bachelier's vega there times the
  amount, the vega taken over the option's variance time, so the greeks
  to the amounts are vegas. The shock does not keep the density positive by
  itself: `RatesOption.swaptionRateDistribution` and
  `RatesOption.capletRateDistribution` show the shocked density.
- **`RatesOption.RateDensityShock.makeProfile` and `makeSmile` give a shock
  as the change it makes to the smile.** `makeProfile(points, volChanges)`
  changes the normal volatility by `volChanges[i]` at `points[i]`, in
  at-the-money standard deviations from the forward, at every expiry and
  tenor, to first order. It centres one bump on each point, as wide as the
  distance between its neighbours, and solves for the amounts. The change
  is smooth between the points and fades to nothing two spacings beyond the
  outer ones. `makeSmile(level, skew, curvature, points?)` is the profile of
  level + skew x + curvature x^2, at -2, -1, 0, 1, 2 unless given. Both
  return an ordinary shock, so its parameters are the bumps' amounts.
- **`RatesOption.RateDensityShock.profileJacobian` and `smileJacobian` take
  a shocked model's greeks to the profile or the smile.** They give how
  the bumps' amounts move with the volChanges, or with the level, skew and
  curvature: a fixed matrix, the amounts being linear in them. Its input
  is named as the greeks name the model, `model` unless given, with the
  parameters "vol change at x SD", or "level", "skew" and "curvature".
  `Data.Greeks.project` with it gives a book's vegas to each point, or its
  level, skew and curvature vegas, beside the model's other parameters.
- **`Curves.greeksIndexCdss` and `CreditOption.greeksIndexCdsOptions` give
  each name's jump to default** when `inputs` names `jumpToDefault`, as the
  tranche greeks do: the value with the name's survival curve defaulted
  now, less the value, with a row for each name. They come from the
  substitution functions above. A payer option gains on any name's
  default, since the loss goes into the front-end protection.

### Changed

- **Black and Bachelier implied volatilities by Jäckel's methods.** They
  were implied by Brent's method on the price. Now lognormal ones use
  "Let's be rational" (2016, after "By implication", 2006) and normal ones
  his analytic formula ("Implied normal volatility", 2017). The swaption
  SABR calibrations use them: for their quote conversions, and for
  Antonov's values.
  - The numerics are Jäckel's reference implementations, vendored in the
    Math library with his notice (`licenses/NOTICES.txt`). qeLib takes
    ln(F / K) by log1p near the money: the reference's log(F / K) loses
    up to half the digits of a small implied deviation there.
  - Each volatility is as accurate as the price's digits allow. Against
    prices to 60 digits, over 4,100 use-case and stress points, 99% are
    within 2 units in the last place of that limit, and all but six
    within 5. Brent's method stopped at 1e-12 in the standard deviation
    and was 10 to 90 units off at the median.
  - It took any price within 1e-14 of the intrinsic value to have no
    volatility, out of the money too. So small premiums of deep
    out-of-the-money, short-dated or low-volatility options implied 0.
    Now only an in-the-money price within the forward's and the strike's
    rounding of the intrinsic value does. That is about ten times less,
    and it is why six points, with a time value of a few units in the last
    place, still imply 0.
  - They are faster: about 350 to 400 ns for a Black volatility against
    1,100 to 1,400 ns, and 70 to 100 ns for a normal one against 600 to
    750 ns.
  - `Math::LetsBeRational` also gives the normalised Black function. It is
    accurate where the plain formula loses digits: near the money at small
    standard deviations, and far from it.

- **`Math::NormalDistribution`'s cdf and inverse cdf are Jäckel's too.**
  The cdf is Cody's rational erfc, from the same vendored code, with an
  asymptotic series below -38.5. The inverse is Jäckel's "PJ-2024"
  rational approximations, which need no iteration, in place of Acklam's
  approximation refined by two Halley steps. Against 60-digit references:
  - The inverse is within 3 units in the last place everywhere, from
    p = 1e-300 to 1 - 1e-15. The old one lost up to five million units near
    p = 1/2, where its refinement against the cdf cancels. It takes 7 ns
    against 55 ns.
  - The cdf is as accurate as before where the copulas use it, x in
    [-8, 8]. There the rounding of exp(-x^2 / 2) that x's own rounding
    brings is the limit for both. Below -37 the old one underflowed into
    subnormal numbers and lost all its digits. It takes 9 ns against 10 ns.
  - The tranche, nth-to-default, bespoke and pool analytics tests take the
    same time as before, within 1%. The copulas cache each name's
    threshold, and building the loss distributions is most of the time.
  - The derivatives the AAD overloads record are unchanged: the density
    for the cdf, and its reciprocal for the inverse.

- **`Curves.cdsStripInterpolatedCumulativeHazard` and
  `Curves.cdsStripInterpolatedCumulativeHazardMakeRobust` share one
  solver.** The plain strip had its own Newton solve from
  `Curves.cdsStripFlatHazard`'s curve, and threw where that strip failed.
  It is now the robust strip's solver, with every segment's hazard rate
  kept within 0 and 10 and the curve never ended, and throws, naming the
  quote, where the robust strip would correct one. So the two agree: where
  the plain curve keeps the robust strip's margins, the robust strip
  returns it bit for bit, and the plain strip strips the robust strip's
  corrected CDS curve. A monotone cubic may reprice a short quote above
  what a flat hazard rate of 10 gives, by putting more of a segment's
  hazard early, so the plain strip now strips some quotes it threw on.
  Its curves may differ slightly from before, as the solve takes other
  steps to the same quotes.
- **A tranche certain to be wiped out is priced as wiped out under base
  correlations too.** The tranche pricers take a tranche's surviving
  notional as 0 from 1e-12 down, where before it was from 1e-15. Under base
  correlations a tranche's expected loss is a difference of two equity
  tranches over its width, and rounds to several times 1e-15. So a tranche
  certain to be wiped out could come to just above 1e-15 and be priced as
  decaying over its first loss period, rather than as wiped out at the
  valuation date. That moved a tranche's value by as much as 2bp of its
  notional, depending on rounding.

- **The SABR calibrations and the caplet strip have a Jacobian to the
  curves.** `RatesOption.SwaptionSabrCalibration`,
  `RatesOption.CapletSabrCalibration` and
  `RatesOption.CapletVolatilityStripping` have a `curveJacobian`: how the
  calibrated parameters move with the curves they were calibrated on, with
  the volatility quotes held. Its inputs are `discountCurve`, and
  `projections` or `projectionCurve`, named as the greeks functions name
  them. It comes from the implicit function theorem on the same fits as
  `quoteJacobian`. For the swaption cube, it goes through each node's
  forward, which moves the strikes with it. For the caps, it goes through
  their prices in the model, their target prices and their vegas, so
  through the forwards and the discount factors alike. Their `jacobian()`
  now has these inputs as well as `volatilityQuotes`. So
  `Data.Greeks.project` adds the risk that comes through the parameters
  to the greeks to the curves, which then hold the volatility quotes and
  not the parameters. Before, the risk to the curves held the parameters.
  A parameter that a fit leaves at a bound, such as nu at 0 or rho at
  ±0.999, is held in both Jacobians. A calibration saved before has no
  `curveJacobian`, and its `jacobian()` is to the quotes alone.

- **`Data.OvernightCompoundedLeg` takes an observation shift with no
  lookback.** Before, `observationShift` without `lookbackDays` was refused.
  A shift of no days moves nothing, so the coupon is as without it. The
  make functions that build the leg, such as `Data.OisSwap.makeStandard`,
  take it too.
- **`Curves.fxForwardCashflows` takes `fxRate` and the discount curves
  when they are needed.** Before, it refused some of them without the
  others. Only a cash-settled forward that pays in the window needs them,
  all three. Otherwise they may be given or left out.

### Fixed

- **`RatesOption.calibrateCapletSabrTermRate` and
  `RatesOption.calibrateCapletSabrOis` fit a segment after one whose rho
  reached its bound.** Each maturity's smile is fitted from the previous
  maturity's rho. Where that fit ended with rho at -0.999 or 0.999, as a
  skew flatter than beta's own leads to, the next fit started from an
  infinite variable and threw "LevenbergMarquardt::minimize: start must be
  finite". It now starts from a rho of ±0.95 there, on the same side, and
  may go back to the bound. Likewise, a previous alpha of 0 gives way to
  the first segment's estimate from the quotes. Calibrations that did not
  throw are unchanged.

## 0.3.0 - 2026-11-13

### Interface changes

- **`Data.Cds`, `Data.NthToDefault`, `Data.IndexCdo`, `Data.BespokeCdo` and
  `Data.BespokeCds` no longer keep holiday calendar names.** Nothing used
  them: these instruments' dates are already adjusted. Their constructors
  lose their last input, `holidays`, and the types the field. The
  `makeStandard` functions still take the names and the calendars, to
  adjust the dates. Objects saved by 0.2.0 still load, without the names.
  `Data.IndexCds` keeps its names, which options on it use for their
  settlement and strike conversion.

## 0.2.0 - 2026-11-12

### Interface changes

These may need changes to workbooks and scripts written for 0.1.0.

- **Six Data types are built only by their make functions.** Their
  constructors took optional fields that had to be set in combination, or a
  swap of a kind they then refused. Each make function takes only arguments
  that are required, or optional on their own. The types' fields can still be
  read, and objects saved by 0.1.0 still load.
  - `Data.InterestRateSwap`: `makeFixedAgainstTermRate`,
    `makeFixedAgainstOvernight` and `makeTermRateAgainstOvernight`, as well
    as `makeStandard` and `makeBasisSwap`. A swap with all three kinds of leg
    can no longer be made.
  - `Data.CmsSwap`: `makeFixed`, `makeTermRate` and `makeOvernight`, one for
    each kind of funding leg, as well as `makeStandard`.
  - `Data.CrossCurrencySwap`: `makeConstantNotional` and `makeResetting`, as
    well as `makeStandard`.
  - `Data.TermRateStub`: `makeSingle` and `makeInterpolated`.
  - `Data.SwaptionTermRate` and `Data.BermudanSwaptionTermRate`: `make`, as
    well as `makeStandard`. `make` takes the strike, the notional, the fixed
    leg's day count and dates, and the term rate leg, in place of a swap.
- **`RatesOption.pvInterestRateLegsInstrument` and
  `RatesOption.greeksInterestRateLegsInstruments` take two more optional
  inputs**, `capletModels` and `rangeAccrualModel`, after `cmsModels`, for
  range accrual legs. In Excel, and in Python calls that pass inputs by
  position, `overnightProjection`, `calendars` and `valuationContext` move
  two places along.

### New

- **A Python wheel for macOS** 11 and later, with Python 3.14: one universal2
  wheel, for Apple Silicon and Intel Macs.
- **Range accrual legs**, `Data.RangeAccrualLeg`, which pay each coupon on
  the share of its days on which a rate is in a range. They are built from
  three parts: the coupons (`Data.RangeAccrualCoupons`, fixed or floating),
  the range (`Data.RangeAccrualRange`, between, above or below barriers) and
  what is observed (`Data.RangeAccrualObservation`, a term rate, an overnight
  rate or a swap rate). They sit in `Data.InterestRateLegsInstrument`, so a
  note is the leg and its notional, and a swap the leg and a funding leg.
  Each day is priced from the smile, on caplet models
  (`RatesOption.CapletModels`) or CMS models. A floating coupon not yet fixed
  also takes a one-factor Markov model, such as `RatesOption.LgmModel`.
- **Callable interest rate legs**, `Data.CallableInterestRateLegs`: legs of
  any kind that one side may call, at par or at call prices, such as
  callable notes and cancellable swaps.
  `RatesOption.pvCallableInterestRateLegsQuadrature` and
  `pvCallableInterestRateLegsFiniteDifference` price them on a one-factor
  Markov model, with greeks to match.
  `RatesOption.applyCallableInterestRateLegsCall` applies a call.
- **Cashflows of Bermudan swaptions and callable legs**, at zero volatility:
  `RatesOption.bermudanSwaptionTermRateCashflows`,
  `bermudanSwaptionOisCashflows` and `callableInterestRateLegsCashflows`.
- **A speed optimisation for calibrating base correlations again after
  quotes change**, `CreditCorrelation.BaseCorrelationPool`. It keeps the rows before the first
  changed quote and the loss distributions, and matches
  `calibrateBaseCorrelation`'s results to the last bit.
- **Calls from several threads at once.** qeLib keeps no state shared between
  calls without a lock. The ISDA CDS Standard Model's code has been changed
  for this alone; its results are unchanged, and `licenses/NOTICES.txt` lists
  the changes.

### Changed

- Base correlation calibration solves each row by secant steps inside its
  bracket, in fewer evaluations. Base correlations change within the
  calibration's tolerance.
- The greeks of tranches, and the Jacobian of base correlations, take about a
  quarter less time.
- Beyond the quoted strikes, the smiles of stripped caplet volatilities and of
  the swaption cube are smooth in the volatilities, so that greeks hedge to
  second order.

### Known issues

- Range accruals priced on stripped caplet volatilities
  (`RatesOption.CapletVolatilityCalculatorStripped`) are strongly curved in
  the volatilities quoted at the first and last strikes. Beyond those
  strikes, the smile's tail widens with its slope at the end, so a hedge
  sized by the greeks leaves more of a day's move than on SABR caplet models
  (`RatesOption.CapletSabrPiecewise`), whose smiles have no such tail.

## 0.1.0.post1 - 2026-11-10

The 0.1.0 wheels again, with only their metadata corrected: from PyPI, the
Linux wheel wouldn't install, PyPI having taken the Windows wheel's Python
3.13 requirement for every 0.1.0 file. Both wheels now require Python 3.13 or
later, their tags saying which Python each is for. The library is unchanged,
and still reports version 0.1.0; the files on the GitHub Release were never
affected.

## 0.1.0 - 2026-11-10

The first release of qeLib, a library of quantitative finance analytics for
Excel and Python.

### What a release contains

- The Excel add-in for 64-bit Excel on Windows, with the User Guide, example
  workbooks and the log tool, which turns a log of qeLib calls into a
  workbook.
- Python wheels for Python 3.13 on 64-bit Windows and Python 3.14 on x86-64
  Linux: `pip install qelib`, then `import qeLib`.
- An evaluation license, valid for 90 days. Named developer licenses are
  available on request.

Every function is available as `qeLib.<Service>.<Name>`, in both Excel and
Python.

### Services

- **Data:** dates, tenors, holiday calendars and business-day conventions;
  market data; trades and their legs.
- **Core:** numerics and date arithmetic.
- **IsdaCds:** the ISDA CDS Standard Model, with CDS from a flat spread or
  points upfront.
- **Curves:** discount, projection, survival and recovery curves. CDS, OIS,
  multi-curve and cross-currency stripping, with turns. Swap and CDS
  pricing.
- **CreditCorrelation:** one-factor copulas, recovery models and loss
  distributions for index and bespoke tranches and nth-to-default baskets,
  with base correlations calibrated to tranche quotes or expected losses.
- **RatesOption:** caps, floors, swaptions and CMS, on Black-Scholes
  volatilities or SABR, with SABR calibrated to cap volatilities and
  swaption cubes. Bermudan swaptions, by finite differences or by
  quadrature.
- **CreditOption:** options on CDS indices, with the default-adjusted
  forward, volatility surfaces and implied spread densities.
- **SRT:** significant risk transfer securitisations under the EU CRR: the
  capital before and after a transfer, the risk transfer tests, pool
  selection, tranche thickness and the output floor.
- **FxOption:** foreign exchange options on SABR, Vanna-Volga or SVI smiles
  calibrated to market quotes.
- **Bonds:** government bonds and bills: yields and prices in each market's
  convention, curve pricing, z-spreads, and government curves fitted to
  prices, including Nelson-Siegel-Svensson. Classic term repos and general
  collateral repos on them.

### Across the services

- Greeks by adjoint algorithmic differentiation, projected onto the quotes
  the curves were built from.
- Hedge notionals: the amounts of chosen hedge trades that offset a book's
  greeks.
- Expected cashflows for every instrument.
