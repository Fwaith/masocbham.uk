<section class="hero" style="background-image: url('/background.JPG')">
</section>

<section class="content">
	<div class="stationary-bg"></div>
</section>

<style>
	.hero {
		display: grid;
		place-items: center;
		width: 100%;
		min-height: 75svh;
		background-size: cover;
		background-position: center;
		background-repeat: no-repeat;
	}

	.content {
		position: relative;
		height: 250svh;
		background: linear-gradient(180deg, #391100, #a2480e);
	}

	.stationary-bg {
		position: sticky;
		top: 0;
		height: 100svh;
		z-index: 0;
	}

	.stationary-bg::before {
		content: "";
		position: absolute;
		inset: 0;
		background-image: url('/header-texture.png');
		background-size: 140vw;
		background-position: center top 10vh;
		background-repeat: no-repeat;
		opacity: 0.3;
		z-index: -1;
	}

	.stationary-bg::after {
		content: "";
		position: absolute;
		inset: 0;
		background-image: url('/Old-Joe.png'), url('/snf.png');
		background-size: 12vw, 25vw;
		background-position: right top 19vh, left top 53vh;
		background-repeat: no-repeat;
		z-index: 1;
	}
</style>
