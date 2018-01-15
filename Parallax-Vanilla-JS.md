````
const html = document.getElementsByTagName('html');
                const body = document.getElementsByTagName('body');
                // (function() {
					// $("html, body, *").mousewheel(function(event, delta) {
					// html.mousewheel(function(event, delta) {
					// 	console.log('wheel rolling');
					// 	this.scrollLeft -= (delta * 50);
					// 	event.preventDefault();
					// });
					// window.addEventListener("mousewheel", MouseWheelHandler, false);
				let stopper = false;
				window.addEventListener("wheel", MouseWheelHandler, false);
					// window.addEventListener("DOMMouseScroll", MouseWheelHandler, false);
				// }());
				let count = 0;
				
				const _dot = document.getElementById('dot');
				console.log(_dot);
				function MouseWheelHandler(event) {
prevent(event);
					event.deltaY < 0 ? console.log('scrolling up'):console.log('scrolling down');
					count++;
					let newcount = 600;
					newcount -= 1;
					console.log('NEWCOUNT 1 ' + newcount);

					// if (event.deltaY > 0 && newcount > 500) {
					if (event.deltaY > 0 && stopper == false) {
						// count++;
						dot.style.left = (600 - count) + 'px';
						console.log(dot.style.left);
						newcount = dot.style.left;
 
						console.log('NEWCOUNT 2 ' + newcount);
						// if (newcount < '500') {
						// 	stopper = true;
						// 	console.log('stopper: ' + stopper);
						// }
					}
					// else if (event.deltaY < 0){
					// 	// count++;
					// 	// var amount = dot.style.left;
					// 	// console.log("Amount: " + amount);
					// 	console.log('CUrrent LEft: ' + dot.style.left);
					// 	// dot.style.left = (dot.style.left + count) + 'px';
					// 	dot.style.left -= (count + 'px');
					// }
					if (newcount < '500') {
						stopper = true;
						console.log('stopper: ' + stopper);
					}
				}
var prevent = function prevent(x) {
					if (!stopper) {
						console.log('preventing');
						return x.preventDefault();
					}
				}
````