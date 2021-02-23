### Google chart tools are powerful, simple to use, and free. Try out this rich gallery of interactive charts and data tools at https://developers.google.com/chart

# How to use by Andrei Cruceru

## Step 1
### Create a container for your chart within the page, and assign an id to it.
![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/chart-container.JPG)

## Step 2
### Go on https://developers.google.com/chart and pick a chart from the list they offer. For this example, I have picked the following pie-chart.
![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/pick-a-chart.JPG)

<p>Look at the code. What can we see?</p>
<p>This script needs to be placed within the header or an external script file and needs to be referenced in the header of your page. The first script will import the online Google Charts library into your project. The second script will load the type of chart and call the 'drawChart' function to be loaded with the page.</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/script.JPG)

<p>The second part is the 'drawChart' function. This assigns the chart values to a variable 'data'. For our pie chart the values are set in ['Name','Value'] pairs. For other chart types this data can represent the X and Y values for a X0Y Graph, or contain more attributes(e.g. colours).</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/function.JPG)

<p>There are also options you can set, such as Title, or Legend.</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/options.JPG)


<p>The next part will create an empty google chart and assign it to a location on your page by calling its id.</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/create-chart.JPG)

<p>And last, we are calling the chart to draw our data and options.</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/draw.JPG)

## Step 3 
### Copy the code example for your chosen chart and paste it in your page header so it looks like this: 

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/chart-code.JPG)

## Step 4

<p>All we have to do now is to replace the data with our own.</p>
<p>In this example, we are using razor syntax to iterate over the Model. The model is an SQL Database passed to the view as a Collection. </p>
<p>While we iterate this collection of objects, we are counting how many students find themselves in each grade category, and calculate the total number of marks across all students. We then divide the total marks by the number of students in the collection using 'Model.Count()'.</p>

<p>This can be placed anywhere on the page, although it make sense to be placed in the header.</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/razor.JPG)

<p>Now we have our data, all we have to do is to add it to the chart. We can do this by calling the variable names using razor syntax.</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/modify-draw-chart.JPG)

## Result

<p>This is our result!</p>

![Screen Shot](https://github.com/andreicruceru95/CO453-C-Apps/blob/master/chart/result.JPG)

<p>You can add more charts on your page by following the same steps. Except now you already have imported the Google Charts Library.</p>