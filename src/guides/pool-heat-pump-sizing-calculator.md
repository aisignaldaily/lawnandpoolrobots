---
title: Pool heat pump sizing calculator: what BTU for your pool?
description: Pool heat pump sizing calculator that corrects the label BTU for cool air. A covered 16x32 pool needs about 82,000 BTU/h, or 164,000 without a cover.
hub: pool-robots
type: How-to
date: 2026-12-19
updated: 2026-12-19
minutes: 10
---

**A 16x32 ft pool kept at 80°F needs a heat pump rated around 82,000 BTU/h if you use a cover, and about 164,000 if you don't, when the air averages 60°F.** In practice, that's a 90,000 BTU class unit with a cover. Without one, the biggest model in our table falls short of the sizing rule. If you only swim once the air averages 70°F, about 75,000 is enough either way.

Those are label numbers, already corrected for cool air. Most sizing charts skip that step, and it's the one that catches people: the AquaCal and Pentair models we checked lose about a third of their label output at 50°F.

## What size pool heat pump do I need?

Put in your pool and the average air temperature of the coolest month you want to swim. Day and night average, not the afternoon high.

<div class="calc" id="calculator">
<div class="calc-grid">
<div><label for="hp-shape">Pool shape</label><select id="hp-shape"><option value="rect">Rectangle</option><option value="round">Round</option><option value="oval">Oval</option></select></div>
<div><label for="hp-len" id="hp-len-l">Length (ft)</label><input id="hp-len" type="number" min="1" value="32"></div>
<div id="hp-wid-w"><label for="hp-wid">Width (ft)</label><input id="hp-wid" type="number" min="1" value="16"></div>
<div><label for="hp-dep">Average depth (ft)</label><input id="hp-dep" type="number" min="1" step="0.5" value="4.5"><div class="hint">Shallow end plus deep end, divided by two.</div></div>
<div><label for="hp-tar">Water temperature you want (°F)</label><input id="hp-tar" type="number" min="60" max="95" value="80"></div>
<div><label for="hp-city">First swim month</label><select id="hp-city"><option value="">I'll type the air temperature</option><option value="58.5">May in Boston</option><option value="59.2">May in Chicago</option><option value="57.6">May in Denver</option><option value="62.4">May in New York</option><option value="65.5">May in Sacramento</option><option value="65.8">May in Kansas City</option><option value="69.8">May in Atlanta</option><option value="72.8">May in Dallas</option></select></div>
<div><label for="hp-air">Average air that month (°F)</label><input id="hp-air" type="number" min="50" max="90" step="0.1" value="60"><div class="hint">50°F or warmer. Colder than that, the ratings we used run out.</div></div>
<div><label for="hp-cov">Pool cover</label><select id="hp-cov"><option value="1">On whenever nobody's swimming</option><option value="0">No cover, or rarely</option></select></div>
<div><label for="hp-mod">Label BTU/h of a model you're considering</label><input id="hp-mod" type="number" min="0" step="1000" value="96000"><div class="hint">Optional. Use the figure at 80°F air and 80% humidity.</div></div>
</div>
<div class="calc-out" aria-live="polite">
<div><b id="hp-o-lab">–</b><span>label BTU/h to shop for</span></div>
<div><b id="hp-o-need">–</b><span>BTU/h the pool needs at that air temperature</span></div>
<div><b id="hp-o-real">–</b><span>what your model really delivers then</span></div>
<div><b id="hp-o-hrs">–</b><span>hours for your model to add 10°F</span></div>
</div>
<p class="calc-note" id="hp-note"></p>
</div>
<script>(function(){var $=function(i){return document.getElementById(i)};function v(i){return parseFloat($(i).value)||0}function r(x){return (Math.round(x/1000)*1000).toLocaleString()}function calc(){var s=$("hp-shape").value,L=v("hp-len"),W=v("hp-wid");$("hp-wid-w").style.display=s==="round"?"none":"block";$("hp-len-l").textContent=s==="round"?"Diameter (ft)":"Length (ft)";var A=s==="rect"?L*W:(s==="round"?Math.PI*L*L/4:Math.PI*L*W/4),G=A*v("hp-dep")*7.48,T=v("hp-air"),f=0.65+(Math.min(Math.max(T,50),80)-50)/30*0.295,hold=A*Math.max(0,v("hp-tar")-T)*12*($("hp-cov").value==="1"?0.5:1),warm=G*8.33*10/24,need=Math.max(hold,warm),lab=need/f,m=v("hp-mod");$("hp-o-need").textContent=r(need);$("hp-o-lab").textContent=r(lab);$("hp-o-real").textContent=m?r(m*f):"–";$("hp-o-hrs").textContent=m?Math.round(G*83.3/(m*f)):"–";var n="Pool: "+Math.round(A).toLocaleString()+" sq ft, about "+Math.round(G).toLocaleString()+" gallons. ";if(T<50)n+="Below 50°F air, most heat pumps fade fast, so treat this as too low. ";if(lab>145000)n+="That's more than any heat pump in our table. Use a cover, open a few weeks later, lower the target, or get a gas quote. ";else if(m)n+=m>=lab?"Your model meets the target. ":"Your model is under the target. It may still hold the pool, but it'll warm it slowly and run long hours. ";n+="Estimate only: wind, shade and dry air raise the number.";$("hp-note").textContent=n}$("hp-city").addEventListener("change",function(){if(this.value)$("hp-air").value=this.value;calc()});$("hp-air").addEventListener("input",function(){$("hp-city").value=""});["hp-shape","hp-len","hp-wid","hp-dep","hp-tar","hp-air","hp-cov","hp-mod"].forEach(function(i){$(i).addEventListener("input",calc);$(i).addEventListener("change",calc)});calc()})();</script>

Here's what it does, so you can check it by hand:

1. **Heat to hold the pool:** surface area x (water temperature minus air temperature) x 12. That's the [Department of Energy's formula](https://www.energy.gov/energysaver/heat-pump-swimming-pool-heaters), which assumes a light 3.5 mph wind.
2. Cover: we halve that number. DOE says covers save [50% to 70%](https://www.energy.gov/node/1266136) on heating, and we used the low end.
3. Warm-up floor: enough output to add 10°F in 24 hours, ignoring heat lost along the way. The 24 hours is our choice. The calculator takes whichever is bigger, step 2 or step 3.
4. Cool-air correction: a typical single-speed unit gives about 65% of its label at 50°F air, 75% at 60°F and 85% at 70°F. We averaged the published ratings below and drew a straight line between them.

This was researched from specs, prices and owner feedback on December 19, 2026. We haven't tested these units.

## What size heat pump for a 10,000, 15,000 or 20,000 gallon pool?

With a cover and 60°F air, look for roughly 46,000 BTU/h at 10,000 gallons, 73,000 at 15,000 gallons and 104,000 at 22,000 gallons. Surface area matters more than gallons, because that's where the heat escapes.

| Pool (4.5 ft average depth) | Gallons | 60°F air, covered | 60°F air, no cover | 70°F air, covered | 70°F air, no cover |
|---|---|---|---|---|---|
| 18 ft round | 8,600 | 41,000 | 82,000 | 35,000 | 36,000 |
| 12x24 ft | 9,700 | 46,000 | 92,000 | 40,000 | 41,000 |
| 14x28 ft | 13,200 | 63,000 | 126,000 | 54,000 | 56,000 |
| 24 ft round | 15,200 | 73,000 | 145,000 | 62,000 | 64,000 |
| 16x32 ft | 17,200 | 82,000 | 164,000 | 71,000 | 73,000 |
| 18x36 ft | 21,800 | 104,000 | 208,000 | 89,000 | 92,000 |
| 20x40 ft | 26,900 | 128,000 | 257,000 | 110,000 | 113,000 |

*Label BTU/h to shop for, with the water at 80°F. Our math from the steps above.*

The 70°F columns barely change with a cover because the warm-up floor takes over. A cover still cuts the bill. It just stops shrinking the machine.

For climate, May averages 58.5°F in Boston, 59.2°F in Chicago, 62.4°F in New York, 65.8°F in Kansas City, 69.8°F in Atlanta and 72.8°F in Dallas, according to the [Climate Prediction Center](https://cpc.ncep.noaa.gov/products/predictions/new_climates/30day/May.html). So a covered 16x32 pool opening in May needs about 86,000 BTU/h near Chicago and 71,000 near Atlanta. If you open in April, use April's average.

## Why do pool heater sizing charts disagree so much?

They're answering different questions. For one identical 16x32 pool we got anything from 75,000 to 184,000 BTU/h, depending on whose rule we followed.

![Bar chart of the heater size seven sources suggest for the same 16x32 ft pool: Aquastrong model rating 75,000 BTU/h, California energy code 82,000, The Pool Factory 86,000, Poolonomics 90,000 to 120,000, Department of Energy 123,000, Leslie's minimum 171,000, Leslie's precise method 184,000](/img/pool-heat-pump-sizing-calculator-seven-rules.png)

*Same 16x32 ft pool, about 17,200 gallons. Our math from each source's published rule, December 19, 2026.*

| Source | The rule | For this pool | What it leaves out |
|---|---|---|---|
| [Aquastrong](https://aquastrong.co/collections/heat-pumps) | HEX075 "for 21,000 gallons" | 75,000 | Doesn't say at what air temperature |
| [California energy code](https://energycodeace.com/content/cy25-ja16.3-heat-pump-pool-heater-sizing) | Add 10°F in 17.5 hours or less, if the maker gives no sizing | 82,000 | Heat lost while warming |
| [The Pool Factory](https://www.thepoolfactory.com/blogs/equipment/sizing-your-heat-pump-pool-heater) | 5 BTU per gallon at a 60°F average | 86,000 | Depth skews it: a deep pool looks needier than it is |
| [Poolonomics](https://poolonomics.com/pool-heat-pump-sizing/) | Table by gallons | 90,000 to 120,000 | Air temperature |
| [Department of Energy](https://www.energy.gov/energysaver/heat-pump-swimming-pool-heaters) | Area x rise x 12 | 123,000 | Cover, and the output you lose in cool air |
| [Leslie's, minimum](https://lesliespool.com/blog/how-to-size-a-pool-heater-how-many-btus.html) | Area / 3 x 1,000 | 171,000 | It's built around a 50°F month |
| Leslie's, "precise" | Area x 30 x 12 | 184,000 | Same; it also suggests 50,000 to 100,000 extra |

We'd ignore any rating that gives gallons with no air temperature. Leslie's method isn't wrong, but it fits a gas heater better. Pentair's [own calculator](https://www.pentair.com/pool-spa/education-support/homeowner-support/calculators/heat-pump-calculator.html) estimates savings and sends you to a pool pro for sizing.

## How much heat do real models make in cool air?

About three quarters of the label at 60°F, and less for the one small inverter we could check. The last column is the one to shop by: the largest covered pool each unit suits at 80°F water and 60°F air.

| Model | Price, Dec 19 | Label BTU/h | Output at 50°F air | Our estimate at 60°F | Max breaker | Covered pool it suits |
|---|---|---|---|---|---|---|
| [AquaCal T55](https://www.poolsupplymall.com/pool-heaters/electric-heat-pumps/aquacal-heat-pumps/aquacal-heatwave-tropical-economy-t55-heat-pump/) | $3,085 | 52,000 | 33,000 (this seller says 25,000) | 38,700 | 30A | 320 sq ft |
| [Raypak Crosswind 65-I](https://www.poolsupplyunlimited.com/pool/raypak-017741-crosswind-heat-pump/180043p1), inverter | $3,137 | 61,000 | 24,500 | 35,600 | 25A | 300 sq ft |
| [AquaCal T75](https://primepoolmarket.com/product/aquacal-tropical-75000-btu-heat-pumps-t75/) | $3,559, out of stock | 74,000 | 49,000 | 56,000 | 50A | 470 sq ft |
| [AquaCal T90](https://gooutdoordirect.com/products/aquacal-tropical-t90-heat-pump-heat-only) | $4,148 | 96,000 | 65,000 | 73,300 | 60A | 610 sq ft |
| [AquaCal T115](https://gooutdoordirect.com/collections/aquacal-tropical-heat-pumps) | $4,576 | 112,000 | 74,000 | 84,700 | 60A | 710 sq ft |
| [AquaCal T135](https://gooutdoordirect.com/collections/aquacal-tropical-heat-pumps) | $5,081 | 132,000 | 84,000 | 97,700 | 60A | 810 sq ft |
| [Pentair UltraTemp 140](https://www.epoolsupply.com/products/pentair-143k-btu-230v-almond-ultratemp-140-heat-pump) | $4,999.95 | 145,000 | 90,000 | 105,000 | [50A](https://poolsupply4less.com/products/pentair-ultratemp-140-pool-heat-pump-460934) | 880 sq ft |
| [Hayward W3HP50HA2](https://www.vitafilters.com/products/hayward-w3hp50ha2-heatpro-heat-cool-pump) | $3,079 | 50,000 | Not listed | Unknown | 35A | Ask for the 50°F figure |
| [Gulfstream HE125RA](https://www.poolheatpumps.com/pool-heat-pumps/gulfstream-he125ra-pool-heat-pump.html) | $4,095 | 125,000 | Not listed | Unknown | 60A | Ask for the 50°F figure |
| [Hayward W3HP21405T](https://www.inyopools.com/Products/02203185090549.htm) | $6,999 | 140,000 | Not listed | Unknown | [50A](https://www.hayward.com/heatpro-mchx-series-heat-pump-140-000-btu-heat-only-open-line-w3hp21405t.html) | Ask for the 50°F figure |
| [Aquastrong HEX100](https://aquastrong.co/products/hex100-100-000-btu-heat-pump-for-26-000-gallons-pools-220v) | $3,099 | 100,000 | Not listed | Unknown | Not listed | Ask for the 50°F figure |
| [Aquastrong HEX140TOP](https://aquastrong.co/products/hex140top-140-000-btu-top-discharge-heat-pump-for-42-000-gallons-pools-220v) | $3,699 | 140,000 in the specs, 110,000 in the description | Not listed | Unknown | Not listed | Ask which BTU is right first |

AquaCal's outputs and breaker sizes come from its [TropiCal brochure](https://www.poolwarehouse.com/wp-content/uploads/2020/11/AC-1393-TropiCal-Brochure-60Hz-V5.pdf). The 60°F column is a straight line between each maker's 50°F and 80°F ratings at 63% humidity.

Price check (2026-12-19): for a covered 16x32 pool opening in cool weather, the AquaCal T90 at $4,148 was the cheapest unit we found with a published cool-air rating that fits. The Pentair costs about $850 more and adds 43% more heat at 60°F. Pentair cuts the warranty on online sales, though. ePoolSupply lists [one year, parts only](https://www.epoolsupply.com/products/pentair-143k-btu-230v-almond-ultratemp-140-heat-pump), and Pentair itself says [60 days for trade-grade products](https://www.pentair.com/en-us/pool-spa/products/heaters-heat-pumps/ultratemp-high-performance-heat-pump.html).

## What do owners say about buying too small?

The worry that keeps coming up is spring and fall. In the threads we read, nobody complained about July.

On Trouble Free Pool, a New York owner with an 8,500-gallon pool was [shown an installer's chart](https://www.troublefreepool.com/goto/post?id=2472884) that matched a 53,000 BTU unit to a 13,000-gallon pool. Another member pointed out it makes about 29,000 at 50°F air. The owner went with 90,000. A Pittsburgh owner who'd already bought a 112,000 BTU AquaCal for a new 18x36 pool [wondered if he should've gone bigger](https://www.troublefreepool.com/threads/heat-pump-help.283189/) for April and October. An Ohio member says a friend's Hayward [struggles in May and September](https://www.troublefreepool.com/threads/being-slowly-broken-down-over-buying-a-heater.261840/).

There's evidence the other way too. That same Pittsburgh owner says a previous 20x40 pool in Maryland gained about 10°F a day on 110,000 BTU. A San Diego County owner holds [a 25,000 to 35,000-gallon pool at 87°F](https://www.troublefreepool.com/threads/pool-heat-pump-in-socal.272669/) with 100,000 BTU, running about 7 hours a day.

These are a few forum posts, not a survey. But they match the math.

## Can I get away with a smaller heat pump?

Yes, if you're patient. The DOE rule is a pace as much as a holding load: it assumes the water gains [1 to 1.25°F an hour](https://www.energy.gov/energysaver/heat-pump-swimming-pool-heaters).

Average demand is far lower. Working back from the [season costs we calculated yesterday](/guides/pool-heat-pump-vs-gas-heater/), a covered 16x32 pool near Chicago needs about 248,000 BTU a day across May through September. A T90 covers that in under 3.5 hours at 60°F air. Without a cover it's closer to 8.5 hours. May will be worse than the average, August better.

What you give up is speed:

| Unit, 60°F air | Hours to add 10°F to 17,200 gallons |
|---|---|
| Raypak Crosswind 65-I | About 40 |
| AquaCal T75 | About 26 |
| AquaCal T90 | About 20 |
| AquaCal T135 | About 15 |
| Pentair UltraTemp 140 | About 14 |

Those hours ignore heat lost while warming, so real ones run longer. Your filter pump has to run the whole time as well. If you heat once in May and then hold, 26 hours is no big deal. If you let the pool cool all week and reheat on Fridays, it is. That's when [gas makes more sense](/guides/pool-heat-pump-vs-gas-heater/).

## Will a bigger heat pump fit my electrical panel?

Check this before you pick a size, because it can settle the question for you. The units above need anything from a 25A to a 60A breaker on 240V.

One Wisconsin owner had [30 to 35 amps to spare](https://www.troublefreepool.com/threads/being-slowly-broken-down-over-buying-a-heater.261840/), while another member warned that a 140,000 BTU unit needs almost 50. HomeGuide puts a dedicated circuit at [$250 to $900](https://homeguide.com/costs/pool-heater-cost). If the panel's full, River Pools says a service upgrade typically runs [$1,200 to $2,000](https://riverpoolsandspas.com/blog/will-i-need-an-electrical-service-panel-upgrade-for-my-swimming-pool) in its area. That could wipe out any bargain on the bigger machine.

Have a licensed electrician size the circuit from the unit's nameplate and handle the bonding and shutoff. Follow the maker's clearances and electrical instructions, and keep children away from the fan and the pad.

## Does a bigger heat pump cost more to run?

Barely, for the same water temperature. The pool loses the same heat either way, and the models that publish it all have a COP near 4.0 at 50°F. A bigger one just finishes sooner. The purchase price is the real difference, and so is the cover.

| 16x32 ft pool near Chicago | Unit | Install | 5 seasons of power | 5-year total |
|---|---|---|---|---|
| AquaCal T90, covered | $4,148 | $1,325 | $2,015 | ≈ $7,490 plus a cover |
| AquaCal T135, covered | $5,081 | $1,325 | $2,015 | ≈ $8,420 plus a cover |
| Pentair UltraTemp 140, no cover | $5,000 | $1,325 | $5,035 | ≈ $11,360 |

Power is $403 a season covered and $1,007 uncovered, from [our cost guide](/guides/pool-heat-pump-vs-gas-heater/) (18.15¢ per kWh, COP 5.0, 80°F, May through September). Install is the midpoint of HomeGuide's labor and circuit ranges. We left out repairs, a panel upgrade and extra filter-pump power.

The uncovered Pentair costs about $3,900 more over five years than the covered T90, before you price the cover, and it still misses the DOE target in May. Buy the cover first. Use one rated as a safety cover if children or pets can reach the pool, because a thin solar blanket won't hold a person.

## Who shouldn't size up, or shouldn't buy one at all?

Don't size up if you only swim from June to August and use a cover. Go by the 70°F column and put the difference toward the cover.

Skip heat pumps altogether if your table number is past 145,000 and you won't use a cover, or you want to swim when the air averages under 50°F. Same if you need a spa hot in an hour. Get a gas quote, or ask a pool pro about two units.

## What we couldn't verify

- The AquaCal brochure is an older version, and one seller notes there are 2025 models. Its T90 figures match that seller's current page. The T55's 50°F output doesn't: 33,000 in the brochure, 25,000 at Pool Supply Mall.
- Five of the 12 listings give no 50°F output, so we didn't guess one for them.
- California's sizing equation didn't load as text. We rebuilt it from the variables the page defines.
- The Climate Prediction Center page calls its numbers "base period normals" without naming the years.
- We found no measured data on how much a cover shrinks the heater size. Halving it is our estimate from DOE's savings range.

## FAQ

### How many BTU do I need to heat a 20,000 gallon pool?

About 100,000 on the label if it's covered and the air averages 60°F. At 70°F air, about 85,000 does it.

### Can a pool heat pump be too big?

For the pool, not really. For your wiring, plumbing and budget, yes: check the breaker size and the minimum water flow before you order.

### Is a 50,000 BTU heat pump enough for an above-ground pool?

For an 18 ft round pool with a cover, yes. A 24 ft round needs about 62,000 even in 70°F weather.

### How long does a heat pump take to heat a pool?

At 60°F air, plan on 14 to 26 hours of running to add 10°F to a 17,000-gallon pool with a 74,000 to 145,000 BTU unit. Smaller ones can take two days or so.

### Do I size a pool heat pump by gallons or surface area?

Surface area for holding temperature, gallons for how fast it warms up. Work out both and go with the bigger number.

### At what temperature do pool heat pumps stop working?

It varies by model. Hayward lists a 40°F minimum for its 140,000 BTU HeatPro, and DOE says efficiency drops below about 45 to 50°F.

## Keep planning

- [Pool heat pump vs gas heater: cost per season in 8 cities](/guides/pool-heat-pump-vs-gas-heater/)
- [All pool robot and pool heating guides](/pool-robots/)
- [Pool robot cost calculator](/pool-robot-cost-calculator/)
- [How long robotic pool cleaners last](/guides/how-long-do-robotic-pool-cleaners-last/)

## Sources

All checked on 2026-12-19. Product and forum pages are linked where we use them.

- Department of Energy: [heat pump pool heaters](https://www.energy.gov/energysaver/heat-pump-swimming-pool-heaters), [pool covers](https://www.energy.gov/node/1266136)
- [California energy code JA16.3, heat pump pool heater sizing](https://energycodeace.com/content/cy25-ja16.3-heat-pump-pool-heater-sizing)
- [Climate Prediction Center: May normals by city](https://cpc.ncep.noaa.gov/products/predictions/new_climates/30day/May.html)
- [AquaCal TropiCal brochure](https://www.poolwarehouse.com/wp-content/uploads/2020/11/AC-1393-TropiCal-Brochure-60Hz-V5.pdf)
- Sizing rules: [Leslie's](https://lesliespool.com/blog/how-to-size-a-pool-heater-how-many-btus.html), [The Pool Factory](https://www.thepoolfactory.com/blogs/equipment/sizing-your-heat-pump-pool-heater), [Poolonomics](https://poolonomics.com/pool-heat-pump-sizing/), [Aquastrong](https://aquastrong.co/collections/heat-pumps)
- [HomeGuide pool heater costs](https://homeguide.com/costs/pool-heater-cost), [River Pools on panel upgrades](https://riverpoolsandspas.com/blog/will-i-need-an-electrical-service-panel-upgrade-for-my-swimming-pool)
