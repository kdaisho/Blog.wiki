Today I learned that I've been using Flexbox without fully understand how it works. What's wrong was to give fixed width (e.g. 250px) to flex items. This is not really good idea because it could potentially give huge whitespaces between flex items and viewport on certain screen width.

Flexbox is good. It makes a lot easier for us to solve many problems especially when positioning matters. But unfortunately Flexbox is not for grid layout. Creating grid layout using Flexbox may sound hack.

Today I learnt how to achieve a solid grid layout using Flexbox so I'm going to leave a note here.

## HTML
````html
<div class="wrapper">
<!-- row 1, 4 individual boxes -->
		<div class="row">
			<article class="col-1-2">
				<h3>Boston Cream Pie</h3>
			    <img src="img/boston-cream.jpg" alt="Boston creme pie.">
			    <p>Boston's famous dessert, a combination of yellow cake, vanilla pudding, and chocolate frosting.</p>
			    <p><a href="http://www.foodnetwork.com/recipes/boston-cream-pie-recipe0-1908702">Read more &gt;&gt;</a></p>
			</article>
			<article class="col-1-2">
		    	<h3>Coconut Cream Pie</h3>
		    	<img src="img/coconut-cream.jpg" alt="Coconut cream pie.">
		    	<p>Coconut cream pie will take you to an island escape. Especially delicious in winter.</p>
		    	<p><a href="https://www.favfamilyrecipes.com/coconut-cream-pie-2/">Read more &gt;&gt;</a></p>
		    </article>
		    <article class="col-1-2">
		    	<h3>Key Lime Pie</h3>
		    	<img src="img/keylime-pie.jpg" alt="Key lime pie.">
		    	<p>Key lime pie is based on the tiny key limes from Florida. These limes are less sour than conventional limes. </p>
		    	<p><a href="https://www.epicurious.com/recipes/food/views/key-lime-pie-108125" target="_blank">Read more &gt;&gt;</a></p>
		    </article>
		    <article class="col-1-2">
		    	<h3>Pumpkin Pie</h3>
		    	<img src="img/pumpkin-pie.jpg" alt="Pumpkin pie.">
		    	<p>A staple of every Thanksgiving dinner table, pumpkin pie is delicious any time of year.</p>
		    	<p><a href="http://www.kingarthurflour.com/recipes/pumpkin-pie-recipe" target="_blank">Read more &gt;&gt;</a></p>
		    </article>
		</div>
<!-- row 2, 2 boxes spanning 2 rows -->
		<div class="row">
		    <article class="col-2">
		    	<h3>Key Lime Pie</h3>
		    	<img src="img/keylime-pie.jpg" alt="Key lime pie.">
		    	<p>Key lime pie is based on the tiny key limes from Florida. These limes are less sour than conventional limes. </p>
		    	<p><a href="https://www.epicurious.com/recipes/food/views/key-lime-pie-108125" target="_blank">Read more &gt;&gt;</a></p>
		    </article>
		    <article class="col-2">
		    	<h3>Pumpkin Pie</h3>
		    	<img src="img/pumpkin-pie.jpg" alt="Pumpkin pie.">
		    	<p>A staple of every Thanksgiving dinner table, pumpkin pie is delicious any time of year.</p>
		    	<p><a href="http://www.kingarthurflour.com/recipes/pumpkin-pie-recipe" target="_blank">Read more &gt;&gt;</a></p>
		    </article>
		</div>
<!-- row 3: narrow left column, wide right/content column -->
		<div class="row">
			<article class="col-3 order-second">
		    	<h3>Coconut Cream Pie</h3>
		    	<img src="img/coconut-cream.jpg" alt="Coconut cream pie.">
		    	<p>Coconut cream pie will take you to an island escape. Especially delicious in winter.</p>
		    	<p><a href="https://www.favfamilyrecipes.com/coconut-cream-pie-2/">Read more &gt;&gt;</a></p>
		    </article>
		    <article class="col-1-4 order-first">
				<h3>Boston Cream Pie</h3>
			    <img src="img/boston-cream.jpg" alt="Boston creme pie.">
			    <p>Boston's famous dessert, a combination of yellow cake, vanilla pudding, and chocolate frosting.</p>
			    <p><a href="http://www.foodnetwork.com/recipes/boston-cream-pie-recipe0-1908702">Read more &gt;&gt;</a></p>
			</article>
		</div>
<!-- row 4: one column -->
		<div class="row">
			<article class="col-4">
				<h3>Boston Cream Pie</h3>
			    <img src="img/boston-cream.jpg" alt="Boston creme pie.">
			    <p>Boston's famous dessert, a combination of yellow cake, vanilla pudding, and chocolate frosting.</p>
			    <p><a href="http://www.foodnetwork.com/recipes/boston-cream-pie-recipe0-1908702">Read more &gt;&gt;</a></p>
			</article>
		</div>
		<!-- row 5, 1-2-1 boxes -->
		<div class="row">
			<article class="col-2-4 order-second">
		    	<h3>Coconut Cream Pie</h3>
		    	<img src="img/coconut-cream.jpg" alt="Coconut cream pie.">
		    	<p>Coconut cream pie will take you to an island escape. Especially delicious in winter.</p>
		    	<p><a href="https://www.favfamilyrecipes.com/coconut-cream-pie-2/">Read more &gt;&gt;</a></p>
		    </article>
			<article class="col-1-2 order-first">
				<h3>Boston Cream Pie</h3>
			    <img src="img/boston-cream.jpg" alt="Boston creme pie.">
			    <p>Boston's famous dessert, a combination of yellow cake, vanilla pudding, and chocolate frosting.</p>
			    <p><a href="http://www.foodnetwork.com/recipes/boston-cream-pie-recipe0-1908702">Read more &gt;&gt;</a></p>
			</article>
		    <article class="col-1-2 order-third">
		    	<h3>Key Lime Pie</h3>
		    	<img src="img/keylime-pie.jpg" alt="Key lime pie.">
		    	<p>Key lime pie is based on the tiny key limes from Florida. These limes are less sour than conventional limes. </p>
		    	<p><a href="https://www.epicurious.com/recipes/food/views/key-lime-pie-108125" target="_blank">Read more &gt;&gt;</a></p>
		    </article>

		</div>
	</div>

````