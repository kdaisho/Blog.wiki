````javascript
(function() {
	//video script starts
	var videoContainerDesktop = document.getElementById('iframeForDeskTop'),
		videoContainerMobile = document.getElementById('reit-vimeo-vid'),
		videoThumbnail = document.getElementById('reit-vimeo_play_v_2017'),
		player,
		options = {
			id: xxxxxxxx,//put your video id
			loop: false,
			autoplay: false,
			byline: false,
			background: true,
			title: false
		};

	isMobile() ? setForMobile() : setForDesktop();

	function setForDesktop() {
		player = new Vimeo.Player(videoContainerDesktop, options);
	}

	function setForMobile() {
		//force background false on mobile otherwise won't play
		options.background = false;
		//then instantiate
		player = new Vimeo.Player(videoContainerMobile, options);

		videoContainerDesktop.style.display = 'none';
		videoThumbnail.style.display = 'block';

		videoThumbnail.addEventListener('click', function() {
			playVideo();
		}, false);
	}

	function playVideo() {
		player.play();
		hideThumbnail();
	}

	function hideThumbnail() {
		videoThumbnail.style.display = 'none';
		videoContainerMobile.style.display = 'block';
	}

	function showThumbnail() {
		videoThumbnail.style.display = 'block';
		videoContainerMobile.style.display = 'none';
	}

	player.on('ended', showThumbnail);
	//video script ends
}());
````