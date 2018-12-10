# Setting the sampling proportion to 0 before the first sample was collected

## Why do this?

## With TreeSlicer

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

![Sampling proportion 0 before oldest sample](images/SamplingProp2.pdf)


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
