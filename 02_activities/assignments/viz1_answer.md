> What software did you use to create your data visualization?
python.

> Who is your intended audience? 
Ontario taxpayer, in particular those who just started working and are learning about the tax brackets.    

> What information or message are you trying to convey with your visualization? 
A common misconception that some people, including myself, might have about tax brackets is that "if your income falls into that tax bracket, all of your income gets taxed at that bracket's rate". However, this isn't true- only the portion of income inside each bracket is taxed at that rate. The marginal line shows the rate on your next 
dollar earned whearas the effective line shows what you actually pay overall. The gap between them is the headline insight: your bracket is not your rate.

> What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
I wanto to compare the marginal tax rate vs. the effective tax rate and thought that showing them as a simple two-line plot will be an effective in communicating the difference. I had to split the x-axis into many intervals so to make the line smooth. This is a two-dimentional plot with an example given to decrease cognitive load.

> How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
The chart was built in Python with matplotlib in a Jupyter notebook. The bracket values are hardcoded in plain Python with comments citing the original Ontario government dataset URL, so a reviewer can verify any number against the source. Re-running the notebook from top to bottom produces the same chart every time.    

> How did you ensure that your data visualization is accessible? 
bold line, grid lines, standard large text, two visually distinct colors, neutral toned title.
    
> Who are the individuals and communities who might be impacted by your visualization?  
Ontario taxpayers, especially first-time filers, students, and recent immigrants who may share the bracket misconception. The chart is also useful for anyone who has worried about "being pushed into a higher bracket" after a raise.
    
> How did you choose which features of your chosen dataset to include or exclude from your visualization? 
I included the five Ontario provincial brackets and computed both marginal and effective rates from $1 to $300,000. This was actually quite difficult since i have to imnput the data myself and generate the function base on the data to make the line on the graph. I excluded federal income tax, the Ontario surtax, and all non-refundable credits (Basic Personal Amount, Trillium Benefit, LIFT, etc.) to keep the viz simple and direct interms of the message that I am trying to convey. I made sure to label the chart as "provincial" to be transparent about the scope.
    
> What ‘underwater labour’ contributed to your final data visualization product?
For this chart, that includes the Ontario civil servants who maintain the tax framework, the Open Data team who publishes the dataset.