![Element width 240px](https://user-images.githubusercontent.com/10104683/35299805-68e5a352-0054-11e8-95c0-0efdac4dde91.jpg)

#### Use calc()
To let the element stay the same position regardless of screen width, use calc and subtract element's width from position (e.g. right: 40%) like code below.
 
````css
.tops-we-love .sections.is-03 .text-gp {
	bottom: -4%;
	right: calc(40% - 240px);
	/*transform: translate(-50%, -50%);*/
	width: 240px;

}
````