# Setting the sampling proportion to 0 before the first sample was collected

![Sampling proportion 0 before oldest sample](images/SamplingProp2.png)

In this example we set the sampling proportion (or sampling rate) to 0 during the period from the origin until the first sample is collected. Thus, the sampling proportion is 0 between t_0 and t_1 (x_1) and constant between t_1 and t_2 (x_2).

## Why do this?
Usually no sampling effort was made until (or shortly before) the first sample was collected. For example, in infectious disease outbreaks, there is often a period of cryptic transmission before the outbreak is detected. 
By default, BDSKY assumes a constant (or at least non-zero) sampling proportion from the origin to the present. During periods where no sampling effort was made, setting a non-zero sampling rate in the model will result in biasing estimates of other model parameters.

With a small modification the examples below can be adapted to set the sampling proportion to 0 during other periods when no sampling effort was made (e.g. seasonal influenza where samples are only collected during winter months).

## With TreeSlicer

Add the following line inside the birth-death skyline tree-prior, to set the sampling proportion change-times. This line adds a single change-point time at the time of the oldest sample.

```xml

<samplingRateChangeTimes spec="TreeSlicer" id="SamplingTreeSlice" tree="@Tree" dimension="2" stop="oldestsample" includeLast="true"/>

```

Example file: []()

```xml

<distribution id="BirthDeathSkySerial"
              spec="beast.evolution.speciation.BirthDeathSkylineModel"
              tree="@Tree"
              reproductiveNumber="@reproductiveNumber"
              becomeUninfectiousRate="@becomeUninfectiousRate"
              samplingProportion="@samplingProportion"
              origin="@origin">    
    <samplingRateChangeTimes spec="TreeSlicer" id="SamplingTreeSlice" tree="@Tree" dimension="2" stop="oldestsample" includeLast="true"/>
    <reverseTimeArrays spec="BooleanParameter" value="false false true false false false"/>
</distribution>

```




```xml

<distribution id="BirthDeathSkySerial"
              spec="beast.evolution.speciation.BirthDeathSkylineModel"
              tree="@Tree"
              reproductiveNumber="@reproductiveNumber"
              becomeUninfectiousRate="@becomeUninfectiousRate"
              samplingProportion="@samplingProportion"
              origin="@origin">    
    <samplingRateChangeTimes spec="TreeSlicer" id="SamplingTreeSlice" tree="@Tree" dimension="10" stop="oldestsample" includeLast="true"/>
    <reverseTimeArrays spec="BooleanParameter" value="false false true false false false"/>
</distribution>

```

Figure:


## Without TreeSlicer

Example file:

```xml

<distribution id="BirthDeathSkySerial"
              spec="beast.evolution.speciation.BirthDeathSkylineModel"
              tree="@Tree"
              reproductiveNumber="@reproductiveNumber"
              becomeUninfectiousRate="@becomeUninfectiousRate"
              samplingProportion="@samplingProportion"
              origin="@origin">
    <samplingRateChangeTimes spec="RealParameter" value="0 38.0000001"/>
    <reverseTimeArrays spec="BooleanParameter" value="false false true false false false"/>
</distribution>

```