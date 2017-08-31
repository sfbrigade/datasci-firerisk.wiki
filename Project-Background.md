## Summary

**Overarching Goal:** Decrease the number of fire incidents in San Francisco.

**Goal:** Increase awareness of fire risk in SF neighborhoods by displaying fire risk score on an Interactive Map.

**Problem:** Currently, there is no map that displays fire risk score in San Francisco.

**Objectives:**
* Increase awareness of fire risk in SF neighborhoods (Public-focused)
* Increase preparedness of fire risk in SF neighborhoods (Public-focused)
* Increase number of property inspections and effective fire resource distribution in SF, based on predictive modeling and inspection records (SFFD-focused)

**Solution:** 

By knowing the fire risk in a certain home, residents can be more prepared with fires, and fire departments can delegate educational/inspections resources more efficiently.

We are trying to build a web map using data from SF Open Data to help the general public and SFFD understand their fire risk.

## Background

This project is modeled after [Data Science for Social Good's (DSSG) Firebird Project](http://firebird.gatech.edu/) in Atlanta, GA. Consultation is occasionally provided by members of the DSSG and former members of the Atlanta project. For additional information about the Atlanta Firebird Project, see:
* [Project GitHub repository](https://github.com/DSSG-Firebird)
* [Project Paper](http://firebird.gatech.edu/KDD16_Firebird.pdf)

According to the Firebird Project, here are some of the top attributes that seem to contribute to fire risk.

* Floor Size (Larger = Higher Risk)
* Land Area (?)
* Number of Units (More = Higher Risk)
* Appraised Value (Higher Value = Lower Risk)
* Number of Buildings (More = Higher Risk)
* Total Taxes (Higher = Lower Risk)
* Property Type is Multi-Family (If Multi-Family = Higher Risk)
* Lot Size (Larger = Higher Risk)
* Number of Living Units (More = Higher Risk)

Additional insights about attributes after conversations and research related to fire risk:

* Number of dependents (Children contribute to Risk)

* Population density leads to higher risk, but fire departments prioritize buildings based on density as well, in order to minimize the loss of life.

* Incidents such as the Ghost Ship Fire may have happened because it was technically "off the grid" -- its conditions did not show up in the fire departments' usual inspection and fire fighting priorities.

* [Some research](https://reports.mysidewalk.com/64dc3a14d1) shows that linguistics may also be an indicator of risk.  "Linguistically-Isolated Households" may be at risk due to miscommunications/misunderstandings in fire code.

[Exploratory Data Analysis (EDA)](http://rpubs.com/sammyds/200246)

* 40%+ of all reported fire incidents in San Francisco are false alarms.  5x the national average.  Reasons TBD.

* Fire incidents in Tenderloin, Mission, and other low-income areas tend to have higher fire rates.  Fires in public spaces tend to be very low. (Probably due to the SFFD's prioritization.)

* Cooking and rubbish fires make up the vast majority of actual fire incidents.

* Fires happen more often during the night (~6pm) and less during early mornings (~5am).

## Map Visualization Wishlist

* **Recommendations on where to inspect next.**  Ex. Riskiest properties that can be inspected within a year that have not received an inspection in the last 3 years?
* **Fire Risk Score Window.**  Gives the risk score of the individual addressed searched.  (Will have to do some refinements on how the score is represented visually/narratively.) Model: [WalkScore](https://www.walkscore.com/)
* **Tips and Recommendations for Fire Risk Scores.** Displays information about what individuals could do to help improve their score, as well as procedures for improving community standards regarding fire.  (Will probably need the SFFD’s input on this one.)
* **Knowing your Rights as Tenants and Owners.**  There’s currently a lot of confusion surrounding tenant and owner’s rights.  Bring clarity to the table.

[CartoDB Visualization Mockup](https://sheffieldhale.carto.com/viz/c4d9c6b4-35f9-11e7-bb67-0e3a376473ab/public_map) by Sheffield Hale (This map uses preliminary data, so scores may not be accurate.)

![Fire Model CartoDB Mockup](http://product.ryangtanaka.com/images/sffireriskcartodb.png)

[Documentation on Google Docs (Depreciated)](https://docs.google.com/document/d/1yLQrG6fyxGw2z1n9ikM---qfl7bAh7MoZ2DOMosu_NU/edit)