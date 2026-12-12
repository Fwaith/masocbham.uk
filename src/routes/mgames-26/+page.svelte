<div class="page-section">
	<section class="hero" style="background-image: url('/background.JPG')">
	</section>

	<section class="page-content">
		<div class="stationary-bg"></div>
	</section>
</div>

<style>
	.page-section {
		display: flex;
		flex-direction: column;
		min-height: 100svh
	}

	.hero {
		flex: 1;
		aspect-ratio: 16 / 9;
		display: flex;
		align-items: center;
		justify-content: center;
		width: 100%;
		max-height: 75svh;
		background-size: cover;
		background-position: center;
		background-repeat: no-repeat;
	}

	@media (max-width: 768px) {
		.hero {
			aspect-ratio: 4 / 3;
			max-height: 40svh;
		}
	}

	.page-content {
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
		background-repeat: repeat-y;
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
