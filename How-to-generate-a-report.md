# How to generate a report

This project contains a `/docs` folder that, through GitHubPages and Jekyll, generates a static web page. 

```
docs
│   _config.yml
│   index.md    
│
└───_ layouts
|   │   default.html
│   
└─── assets
    │   generate_results.js
    └───css
    |   │   style.scss
    └───js
    |   │   bubble-chart.js
    |   │   line-chart.js
    |   |   results.js
    └───results
        │   ... (results in .json)
```

To generate your own report:

- Put your .json results in `/docs/assets/results/` folder 
- Go to `/docs/assets/` folder and run:
```sh
node generate_results.js
```

If you push this changes to your master branch in github and goes to `https://<your-github-name>.github.io/TFG-WebChat/`, you can see that your results are now include in charts.

Now, you only have to edit `index.md` to put your own content and conclusions

## How to display dinamic graphics

To generate a dinamic chart to show your results, you must use the following template

```html
<div width="400" height="400">
	<canvas id="canvasId" ></canvas>
</div>
<script>
	createChart("canvasId", yAxisLabel, metric, numChatRooms);
</script>
```

- You must to declare a different canvasId for each chart you put in your report
- Availiable metrics are: 
  - `avgTime`
  - `avgCpuUse`
  - `avgRam`
- NumCharRooms only can set to 1,2 or 4

For example:

```html
<div width="400" height="400">
	<canvas id="compare-time-1" ></canvas>
</div>
<script>
	createChart("compare-time-1", 'Time in milliseconds', "avgTime", 1);
</script>
```

## How set Disqus 

[Disqus](https://disqus.com/) is a tool that allows us to insert a comment box on our site for feedback. To incluide your own comment box:
- SignUp in [Disqus](https://disqus.com/profile/signup/)
- Change the following code in `/docs/_layouts/default.html`

```js
var disqus_config = function () {
  // Replace PAGE_URL with your page's canonical URL variable
  this.page.url = PAGE_URL;  
  // Replace PAGE_IDENTIFIER with your page's unique identifier variable
  this.page.identifier = PAGE_IDENTIFIER; 
};
```
