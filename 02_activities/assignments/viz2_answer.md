> What software did you use to create your data visualization?
excel.

> Who is your intended audience? 
Ontario taxpayer, in particular those who are interesting in available tax credits/ benefits. This include families, people with disabilities and their caregivers, seniors, tax filer helping clients with filing taxes. 

> What information or message are you trying to convey with your visualization? 
Beyond the bracket structure, Ontario offers many credits and benefits aimed at specific groups. The chart shows the maximum amount of each credit, ranked from largest to smallest, so a viewer can quickly see what relief is available and to whom.

> What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
I used a horizontal bar chart with bar length encoding the amount — a familiar, position-based encoding, while also including the label displaying the exact amount at the end of each bar. Bars are sorted largest-to-smallest to make the relative scale obvious at a glance. I consolidated eight original categories into four (Universal, Family & Dependants, Disability/Caregiver, Seniors) and colour-coded each. I included the source citation at the bottom satisfies provenance rhetoric. The layout is two-dimensional with a restrained palette, consistent with the trust conventions, and colors are chosen to 

> How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
The original Ontario government dataset is included as a sheet in the Excel file (viz2.xlsx). The chart uses only Excel's standard chart features (Insert → Bar Chart) without add-ins or scripts. A reviewer can open the file, inspect the data, and recreate or modify the chart. 

> How did you ensure that your data visualization is accessible? 
Bar length is the primary encoding, so the chart remains readable in greyscale or for viewers with full colour blindness. The palette (blue, grey, pink, yellow) avoids the red-green pairing that's hardest under deuteranopia. Dollar labels appear at the end of each bar so values are read precisely rather than estimated from gridlines. The legend and labels use 12-point font or larger.
    
> Who are the individuals and communities who might be impacted by your visualization?  
Ontario residents who could be claiming credits but don't know which apply to them. Tax preparers, settlement workers, and community organisations supporting newcomers may use it as a quick reference. Indirectly, the chart shapes how readers think about who Ontario chooses to support financially.
    
> How did you choose which features of your chosen dataset to include or exclude from your visualization? 
I included 14 credits with a clear maximum dollar amount so they could be visualised as bars. I excluded the bracket structure (covered in viz1), the surtax, alternative minimum tax, dividend credits, and CARE expense limits because they don't fit a "maximum amount" format or would clutter the chart. I also collapsed eight original categories into four to keep the colour palette manageable.
    
> What ‘underwater labour’ contributed to your final data visualization product?
The unseen contributors include the Ontario civil servants who define each credit, the Open Data team who publishes them annually, the Microsoft Excel development team whose product enables non-coders to build polished charts.