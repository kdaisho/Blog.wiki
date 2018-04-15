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