Konichiwa, writing ajax call with native JavaScript is a pain. For that reason I sometimes use jQuery.
There was an update using jQuery `then` method. The other day it came to my attention.

````js
//Old school ajax call
$.ajax(url, {
	dataType: "text",
	success: function(contents) {
		$modal.html(contents).show();
	}
});
````

````js
//Using `then` method
$.ajax(url,{ dataType: "text" })
.then(function(contents){
	$modal.html(contents).show();
});
````

By using `then` method, ajax call makes more sense to me.