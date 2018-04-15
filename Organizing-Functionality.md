They say being able to organize functions is one of necessary skillsets for JS dev who has two to three years of experience. Agreed.

### state 1
````js
$(document).ready(function(){

	var $items = $("[rel=js-carousel] > [rel=js-content] > [rel=js-items]");
	var $content = $("[rel=js-details]");

	function loadPerson(ID) {
		$.ajax('details/' + ID + '.html', {
			dataType: 'text'
		}).then(function(content) {
			$('[rel="js-details"]').html(content);
		});
	}

	function personClicked(event) {
		event.preventDefault();
	
		var ID = $(event.target).attr('rel').replace(/^.*(\d+)$/, '$1');
		loadPerson(ID);
	}

	$items.on('click', '> [rel^="js-item-"]', personClicked);

});

````

### Task
Refactor "header.js", "carousel.js", and "details.js" to use the "module pattern". Each file should expose one module name (Header, Carousel, and Details, respectively).

#### header.js: before
````js
var $modal = $("[rel=js-modal]");

$("[rel=js-header]").on("click","> [rel^=js]",function(evt){
	evt.preventDefault();
	evt.stopPropagation();
	evt.stopImmediatePropagation();

	var url = $(evt.target).attr("href");

	$.ajax(url,{ dataType: "text" })
	.then(function(contents){
		$modal.html(contents).show();
	});
});
````

#### header.js: after
````js
var Header = (function() {

	var modal;

	function clickHeaderLink(event) {
		event.preventDefault();
		event.stopPropagation();
		event.stopImmediatePropagation();

		var url = $(event.target).attr("href");

		$.ajax(url,{ dataType: "text" })
		.then(function(contents){
			$modal.html(contents).show();
		});
	}

	function init() {
		$modal = $("[rel=js-modal]");
		$("[rel=js-header]").on("click","> [rel^=js]", clickHeaderLink);
	}

	return {
		init: init
	};

})();
````

#### app.js
````js
$(document).ready(function() {
    Header.init();
});
````

#### index.html
````html
...
<script src="js/header.js"></script>
<script src="js/app.js"></script>
...
````