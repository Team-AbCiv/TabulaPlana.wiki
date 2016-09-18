Caution: This page is deprecated. It is here for legacy reason. Please don't use this page.
------

A custom flat-world type file looks like this:
````xml
<CustomFlatWorldInfo>
        <name>OurTestWorld</name>
        <generator>1;7x1,1x1;</generator>
        <structure>true</structure>
        <cloudHeight>260.0</cloudHeight>
        <horizon>64</horizon>
</CustomFlatWorldInfo>
````

`name`: the internal name. When in language file, use something like `generator.CuFWOurTestWorld` instead.  
`generator`: See [here](http://minecraft.gamepedia.com/Superflat#Customization).  
`structure`: Set true to enable generating additional structure (like dungeons and strongholds).  
`cloudHeight`: the default height of cloud.  
`horizon`: the height of horizon.  