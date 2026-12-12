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
		min-height: 75dvh;
		background-size: cover;
		background-position: center;
		background-repeat: no-repeat;
	}

	.content {
		position: relative;
		height: 100vh;
		background: linear-gradient(180deg, #391100, #a2480e);
	}

	.stationary-bg {
		position: sticky;
		top: 0;
		height: 50vh;
		background-image: url('Old-Joe.png');
		background-attachment: fixed;
		background-size: 20vw;
		background-position: right bottom;
		background-repeat: no-repeat;
		z-index: 0;
	}
</style>
