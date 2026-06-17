# Data Visualization
## Assignment 3: Final Project
### Excel:

Data used: Bike Share Toronto Ridership Data from 2026
Source: https://open.toronto.ca/dataset/bike-share-toronto-ridership-data/

What software did you use to create your data visualization?
> Excel

Who is your intended audience? 
> Residents of the Greater Toronto Area or visitors

What information or message are you trying to convey with your visualization? 
> That members and casual riders use Bike Share Toronto differently.Members drive the sharp morning and evening commuter peaks while casual riders ride more evenely throughout the day peaking at midday/afternoons.

What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
> I used a colourblind-safe blue/orange palette for the two rider types and paired an absolute-count column chart with a normalized "% of each group's own day" line chart—removing gridlines and adding clear axis and chart titles—so that the members' larger volume couldn't hide the underlying difference in when each group rides.

How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
> I kept every derived value (totals and percentages) as live Excel formulas and documented the source dataset and Python aggregation step, but because Excel chart styling is partly manual rather than scripted, exact visual reproduction depends on someone following those documented steps instead of re-running a single program.

How did you ensure that your data visualization is accessible?  
> I used a colourblind-safe palette, labelled both axes and each series directly rather than relying on colour alone, formatted numbers clearly (thousands separators and one-decimal percentages), and stated the key takeaway in text so the message survives even if the chart can't be seen.

Who are the individuals and communities who might be impacted by your visualization?  
> Bike Share riders, the Toronto Parking Authority and transit planners who decide where to add bikes and stations, and underserved neighbourhoods whose access can hinge on whether expansion follows commuter or leisure demand.

How did you choose which features of your chosen dataset to include or exclude from your visualization? 
> I included start time and user type because they directly answer the "who rides when" question, and excluded fields like bike ID, station names, and trip duration that weren't relevant to an hourly member-versus-casual comparison.

What 'underwater labour' contributed to your final data visualization product?
> The clean charts rest on hidden work—decoding a 552,000-row file, parsing timestamps into hours, aggregating counts by rider type in Python because Excel can't process the raw CSV, checking for outliers, and the City's ongoing collection, anonymization, and publishing of the open data.
