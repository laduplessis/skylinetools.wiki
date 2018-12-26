# Estimating the same change-point dates over multiple trees

In this example we are interested in estimating the time of a major transition, using sequences from more than one tree as input. That is, we believe that an event independent of the trees caused a shift in one of the rates at some point in the past. 

## Why do this? 

This may be the case when analysisng an HIV epidemic with multiple co-circulating subtypes or clusters. Implementing a single harm-reduction policy would affect all clusters. This model allows us to use data from multiple co-circulating outbreaks to estimate the time of such a major transition. 


## Without TreeSlicer

This may be possible without using TreeSlicer by making use of multiple `RPNCalculators` to transform the estimated date to a height on each of the trees. Since the trees do not generally all have the same most recent sample, a separate `RPNCalculator` is needed for each tree, which makes it very easy to introduce errors, especially when the data are modified in any way (since the most recent dates of each tree is now part of the model, and not restricted to the data). 

However, this may actually not be possible (I did not bother to check), because of BDSKY's requirement that every tree's change-point times include 0. It is possible estimate a change-point time with a vector such as _(0, t)_, but when this vector needs to be shifted for multiple trees, the first element of the vector will not be 0 anymore, and BEAST2 would likely crash because of inconsistencies (negative change-point times or change-point time vectors not including 0). This idiosyncracy means that it is probably not possible to jointly estimate a single change-point time for multiple trees using BDSKY alone.


## With TreeSlicer

**Example XML:** [dengue4_bdsky_csc.xml](../blob/master/examples/treeslicer/comparison/dengue4_bdsky_csc.xml)

It is possible to estimate the time of a single parameter shift using BDSKY. First, add the change-point times to the state:

```xml
<parameter id="reproductiveNumberChangeTime" name="stateNode" value="0 24"/>
```

Note that this vector needs to be of length 2 for estimating 1 change-point time (BDSKY requires a 0 in the change-point times vector for a reason I don't quite understand). We initialise the change-point time to 1970 (the most recent sampling time is 1994, 1994-1970=24). 

Next, we add this parameter to the birth-death skyline tree-prior as the `birthRateChangeTimes`:

```xml
<distribution id="BirthDeathSkySerial" 
              spec="beast.evolution.speciation.BirthDeathSkylineModel" 
              tree="@Tree"
              reproductiveNumber="@reproductiveNumber" 
              becomeUninfectiousRate="@becomeUninfectiousRate" 
              samplingProportion="@samplingProportion" 
              origin="@origin">
    <birthRateChangeTimes idref="reproductiveNumberChangeTime"/>
    <reverseTimeArrays spec="beast.core.parameter.BooleanParameter" value="true false false false false false"/>
</distribution>
```

We also need to indicate to BDSKY that the reproductive number (or birth-rate) change-point times should be reversed, meaning that change-point times are measured as time between the present and the change-point time (heights on the tree), instead of between the origin and the change-point time (default behaviour for BDSKY). Measuring the change-point time from the origin would lead to possibly poor convergence, because the change-point time will change every time the origin time is changed. We do this using the `reverseTimeArrays` array. Reproductive number (or birth-rate) change-point times are the first in the array (see BDSKY code/documentation), which is why the first element is set to `true`.

To set a prior on the change-point time we first have to select only the second element in the change-point times vector and then place a prior on it alone. This is because the prior probability is evaluated at every element of a vector, and we don't necessarily want to include 0 in our prior on the change-point height (meaning that the present, 1994 in this case, is included in the prior for the change-point date). To do this we can use `beast.core.util.Slice` or `ExcludablePrior` (can be found in `multitypetree.distributions` or `beast.math.distributions`). I prefer to use `Slice`, since it is part of the BEAST2 core and it involves less typing. First declare the slice somewhere in the XML file (not inside the MCMC object):

```xml
<function spec="beast.core.util.Slice" id="reproductiveNumberChangeTimeSlice" 
          arg="@reproductiveNumberChangeTime" index="1" count="1"/> 
```

This tells BEAST2 to select 1 element from `reproductiveNumberChangeTime`, starting at element 1 (`Slice` starts number at 0). Now we can place a prior on the change-point time, in this case we add a uniform prior between 1960 and 1980. Since the most recent sample is from 1994, the uniform prior is between 14 and 34 (note that the upper and lower limits reverse when switching from dates to heights):

```xml
<prior id="reproductiveNumberChangeTimePrior" name="distribution" x="@reproductiveNumberChangeTimeSlice">
    <Uniform name="distr" upper="34" lower="14"/>
</prior>
```

Finally, it is possible to log the change-point time as a date using an `RPNCalculator`:

```xml
<RPNcalculator id="ReChangeDateRPN" spec="beast.math.statistic.RPNcalculator" 
               expression="1994 reproductiveNumberChangeTime -">
    <parameter idref="reproductiveNumberChangeTime"/>
</RPNcalculator>
```

## With TreeSlicer

**Example XML:** [dengue4_bdsky_csc_treeslicer_joint.xml](../blob/master/examples/treeslicer/dengue4_bdsky_csc_treeslicer_joint.xml)

With TreeSlicer it is possible to directly estimate the change-point time as a date, and place a prior on the date (without needing to select parts of the vector). First, add the change-point date to the state (initialised to 1970):

```xml
<parameter id="reproductiveNumberChangeDate" name="stateNode" value="1978"/>
```

Then change `birthRateChangeTimes` to a TreeSlicer object for both trees: 

```
<!-- Treeprior on tree 1 -->
<distribution id="BirthDeathSkySerial.C1" 
              spec="beast.evolution.speciation.BirthDeathSkylineModel" 
              tree="@Tree.C1"
              reproductiveNumber="@reproductiveNumber.C1" 
              becomeUninfectiousRate="@becomeUninfectiousRate" 
              samplingProportion="@samplingProportion.C1" 
              origin="@origin.C1">
      <birthRateChangeTimes spec="TreeSlicer" id="ReTreeSlice.C1" tree="@Tree.C1" dates="@reproductiveNumberChangeDate" type="dates"/>
      <reverseTimeArrays spec="beast.core.parameter.BooleanParameter" value="true false false false false"/>
</distribution>

<!-- Treeprior on tree 2 -->
<distribution id="BirthDeathSkySerial.C2" 
              spec="beast.evolution.speciation.BirthDeathSkylineModel" 
              tree="@Tree.C2"
              reproductiveNumber="@reproductiveNumber.C2" 
              becomeUninfectiousRate="@becomeUninfectiousRate" 
              samplingProportion="@samplingProportion.C2" 
              origin="@origin.C2">
      <birthRateChangeTimes spec="TreeSlicer" id="ReTreeSlice.C2" tree="@Tree.C2" dates="@reproductiveNumberChangeDate" type="dates"/>
      <reverseTimeArrays spec="beast.core.parameter.BooleanParameter" value="true false false false false"/>
</distribution>
```

Now add a prior on the change-point _**date**_:

```xml 
<prior id="reproductiveNumberChangeDatePrior" name="distribution" x="@reproductiveNumberChangeDate">
    <Uniform name="distr" upper="1980" lower="1975"/>
</prior>
```

and that's it!