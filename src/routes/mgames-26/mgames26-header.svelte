<script lang="ts">
</script>

<header class="header">
	<div class="header-container">
		<a href="/mgames-26" class="logo">
			<img src="/mgames-logo.png" alt="MGames logo"/>
			<span>MGAMES 2026</span>
		</a>
		<nav class="nav">
			<a href="/mgames-26/standings">Standings</a>
		</nav>
	</div>
</header>

<style>
	.header {
		position: relative;
		background: linear-gradient(90deg, #391100, #a2480e);
		color: #FAFAFA;
		z-index: 0;
	}

	header::before {
		content: "";
		position: absolute;
		inset: 0;
		background-image: url('/header-texture.png');
		background-size: 100% auto;
		background-repeat: repeat-y;
		opacity: 0.30;
		z-index: -1;
	}

	.header-container {
		margin: 1rem 2rem;
		display: flex;
		align-items: normal;
		justify-content: space-between;
	}

	.logo {
		margin: 0;
		font-family: 'Bebas Neue';
		font-size: 3.0rem;
		line-height: 1;

		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.logo img {
		height: 3.0rem;
	}

	.logo span {
		line-height: 0.85;
		transform: translateY(2px);
		transition: color 0.15s ease;
	}

	.logo span:hover {
		color: #391100;
	}

	.nav {
		display: flex;
		gap: 2rem;
		align-items: center;
	}

	.nav a {
		margin: 0;
		font-family: 'Bebas Neue';
		font-size: 1.67rem;
		line-height: 1;
		color: transparent;
		transition: color 0.15s ease;

		background-color: #FAFAFA;
		background-image: url('/nav-texture.png');
		background-blend-mode: multiply;
		background-size: cover;
		background-clip: text;
	}

	.nav a:hover {
		background-color: #a2480e;
		background-image: url('/nav-texture.png');
		background-blend-mode: multiply;
	}

	@media (max-width: 450px) {
		.header-container {
			flex-direction: column;
			align-items: flex-start; /* Keeps the logo on the left */
			gap: 1rem; /* Adds space between logo and nav */
		}

		.nav {
			align-self: flex-end; /* Pushes the nav to the right side */
		}

		.logo span {
			white-space: nowrap; /* Forces "MGAMES 2026" to stay on one line */
		}
	}
</style>
