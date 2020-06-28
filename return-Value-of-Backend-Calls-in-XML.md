XML-Data for ISSDBKey Object
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
   <requestName>ISSDB</requestName>
   <data>
     <timeValue time="2020-06-05 14-25-04">
       <longitude>1.6688</longitude>
       <latitude>4.3681</latitude>
     </timeValue>
     <timeValue time="2020-06-05 14-15-04">
       <latitude>6.7505</latitude>
       <longitude>2.5784</longitude>
     </timeValue>
   </data>
</Request>
```
XML-Data for AstrosOnISS Object
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
    <requestName>AstrosOnISS</requestName>
    <data>
        <Astro name="Chris Cassidy">
            <picture>https://upload.wikimedia.org/wikipedia/commons/thumb/2/2d/JohnCassidyv2.jpg/300px-JohnCassidyv2.jpg</picture>
            <flag>https://upload.wikimedia.org/wikipedia/en/thumb/a/a4/Flag_of_the_United_States.svg/220px-Flag_of_the_United_States.svg.png</flag>
            <nation>USA</nation>
        </Astro>
        <Astro name="Anatoly Ivanishin">
            <picture>https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Anatoli_Ivanishin_2011.jpg/300px-Anatoli_Ivanishin_2011.jpg</picture>
            <flag>https://upload.wikimedia.org/wikipedia/en/thumb/f/f3/Flag_of_Russia.svg/255px-Flag_of_Russia.svg.png</flag>
            <nation>Russia</nation>
        </Astro>
        <Astro name="Ivan Vagner">
            <picture>https://upload.wikimedia.org/wikipedia/commons/thumb/c/c1/Ivan_Vagner_%28Jsc2020e014992%29.jpg/330px-Ivan_Vagner_%28Jsc2020e014992%29.jpg</picture>
            <flag>https://upload.wikimedia.org/wikipedia/en/thumb/f/f3/Flag_of_Russia.svg/255px-Flag_of_Russia.svg.png</flag>
            <nation>Russia</nation>
        </Astro>
        <Astro name="Doug Hurley">
            <picture>https://upload.wikimedia.org/wikipedia/commons/thumb/0/0a/Douglas_Hurley.jpg/200px-Douglas_Hurley.jpg</picture>
            <flag>https://upload.wikimedia.org/wikipedia/en/thumb/a/a4/Flag_of_the_United_States.svg/220px-Flag_of_the_United_States.svg.png</flag>
            <nation>USA</nation>
        </Astro>
        <Astro name="Bob Behnken">
            <picture>https://de.wikipedia.org/wiki/Datei:Robertbehnkenv2.jpg</picture>
            <flag>https://upload.wikimedia.org/wikipedia/en/thumb/a/a4/Flag_of_the_United_States.svg/220px-Flag_of_the_United_States.svg.png</flag>
            <nation>USA</nation>
        </Astro>
    </data>
</Request>


```
XML-Data for GeoJSON Object
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
	<requestName> GeoJson </requestName>
	<data>
		<countries>
			<country name="Uruguay">
				<point>
					<latitute>-57.62513342958296</latitude>
					<longitude>-30.216294854454258</longitude>
				</point>
			</country>
		</countries>
	</data>
</Request>
```

XML-Data for ISSFuturePasses Object
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
	<requestName> ISSfuturePasses </requestName>
	<data>
        <timeValue>
            <time index=1>
                <futurePassDatetime> 2020-06-05 14-15-04 </futurePassDatetime>
                <duration> 635 </duration>
            </time>
            <time index=2>
                <futurePassDatetime> 2020-06-05 18-15-04 </futurePassDatetime>
                <duration> 500 </duration>
            </time>
        </timeValue>
	</data>
</Request>
```

XML-Data for ISSFlyBys Object
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
	<requestName>ISSpastPasses/ISSCountryPasses</requestName>
	   <data>
	     <numberOfPasses>
		3
	     </numberOfPasses>
	     <passes>
		<pass>
                  <startTime>...</startTime>
                  <endTime>... </endTime>
                </pass>
		<pass>
                 <startTime>...</startTime>
                 <endTime>... </endTime>
                </pass>
	     </passes>
	  </data>
</Request>
```

XML-Data for RSSFeeds Object
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
  <requestName>RSS-Feed</requestName>
  <data>
      <RSS-Feed>
         <title>...</title>
         <summary>...</summary>
         <published>...</published>
         <link>...</link>
      </RSS-Feed>
      <RSS-Feed>
         <title>...</title>
         <summary>...</summary>
         <published>...</published>
         <link>...</link>
      </RSS-Feed>
  </data>
</Request>
```

XML-Data for ISSPosition Object
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
   <requestName>ISSpos</requestName>
   <data>
       <longitude>1.6688</longitude>
       <latitude>4.3681</latitude>
   </data>
</Request>
```