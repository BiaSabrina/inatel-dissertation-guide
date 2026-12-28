# Worked example

<sub>[Home](../README.md) / [Toolkit](README.md) / Worked example</sub>

This is one small dissertation, from the question to the conclusion. Read it to see how the same thread goes through every part.

> [!NOTE]
> The project and all the numbers are invented. Use the structure, not the content.

## 1. From a topic to a question

| Version | Text | Problem with it |
|---|---|---|
| Topic | Indoor positioning | It is not a question |
| First try | How can we improve indoor positioning? | Too wide, and "improve" cannot be checked |
| Better | Can we use fewer beacons? | Fewer than what, and at what cost? |
| **Final** | **How many Bluetooth beacons can we remove from an office floor before the mean positioning error passes 2 m?** | It says what to change, what to measure and where to stop |

## 2. The one-page map

**Problem:** positioning people inside buildings with Bluetooth requires many beacons, which are expensive to install and maintain.

**Gap:** previous studies compare algorithms. However, they keep the number of beacons fixed.

**General objective:** determine how the number and the position of the beacons affect the positioning error on an office floor.

| Specific objective | Method | Evidence | Chapter | Status |
|---|---|---|---|---|
| 1. Build and validate a simulator of the floor | Compare it with 50 measured points | Table 3.2 | 3 | Ready |
| 2. Compare three layouts, with 5 to 20 beacons | 1000 simulations for each case | Figure 4.1 | 4 | In progress |
| 3. Test the best layout on the real floor | Measurements in the laboratory | Figure 4.3 | 4 | Not started |

**Not included:** moving users, other technologies, more than one floor.

## 3. The introduction, move by move

| Move | Text |
|---|---|
| Context | Indoor positioning helps people find their way in hospitals, airports and offices. |
| Problem | Systems based on Bluetooth need many beacons, and each one has a cost of installation and maintenance. |
| Gap | Several works propose more accurate algorithms. However, they keep the number of beacons fixed, so the cost of each layout is unknown. |
| Proposal | This work investigates how many beacons can be removed before the mean error passes 2 m. |
| Contribution | The main contribution is a comparison of three layouts, validated with measurements on a real floor. |

## 4. One figure, four moves

> **(Point)** Figure 4.1 compares the mean error of the three layouts for 5 to 20 beacons. **(Read)** With 9 beacons, the staggered layout has an error of 1.8 m, and the grid layout has an error of 2.6 m. **(Explain)** This happens because the staggered layout leaves fewer areas covered by only two beacons. **(Connect)** This result meets the second objective and shows that the floor can operate with 9 beacons instead of 16.

## 5. The conclusion answers the introduction

| In Chapter 1, you promised | In Chapter 5, you deliver |
|---|---|
| How many beacons can we remove? | Seven of the 16 beacons can be removed, and the mean error stays at 1.8 m. |
| Objective 1: simulator | The simulator differs from the measurements by 0.3 m on average. |
| Objective 2: comparison | The staggered layout needs the fewest beacons. |
| Objective 3: real test | On the real floor, the error with 9 beacons was 1.9 m. |

**Limitation:** the result is valid for one floor without moving people.

**Future work:** repeat the test during working hours, with people walking.

## 6. The abstract, in five steps

> **(Context)** Indoor positioning with Bluetooth depends on beacons that are expensive to install and maintain. **(Gap)** Previous works improve the algorithms but keep the number of beacons fixed. **(Method)** This work compares three layouts with 5 to 20 beacons, using a simulator validated with 50 measured points. **(Results)** The staggered layout keeps the mean error at 1.8 m with 9 beacons, instead of the 16 of the original installation. **(Conclusion)** The number of beacons can be reduced by 44% without passing the limit of 2 m.

---

**Your turn:** fill in the [one-page map](one-page-map.md).
