<!doctype html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>How Basketball Works</title>

	<style>
		body {
			margin: 0;
			font-family: Arial, Helvetica, sans-serif;
			line-height: 1.6;
			color: #fff;
			background: #000;
		}

		header {
			padding: 45px 20px;
			text-align: center;
			background: linear-gradient(135deg, #1d428a, #000 70%);
			border-bottom: 4px solid #c8102e;
			box-shadow: 0 4px 25px rgba(200, 16, 46, 0.6);
		}

		header h1 {
			margin: 0;
			font-size: 2.4rem;
			text-transform: uppercase;
			letter-spacing: 3px;
		}

		nav {
			display: flex;
			justify-content: center;
			flex-wrap: wrap;
			gap: 10px;
			padding: 14px;
			background: #0a0a0a;
		}

		nav button {
			padding: 9px 20px;
			font-size: 1rem;
			font-weight: bold;
			font-family: inherit;
			color: #fff;
			background: transparent;
			border: 2px solid #3d6fd1;
			border-radius: 25px;
			cursor: pointer;
			transition: 0.2s;
		}

		nav button:hover,
		nav button.active {
			background: #c8102e;
			border-color: #c8102e;
			box-shadow: 0 0 15px rgba(200, 16, 46, 0.8);
		}

		main {
			max-width: 700px;
			margin: 0 auto;
			padding: 20px;
		}

		.page { display: none; }
		.page.show { display: block; }

		img {
			display: block;
			width: 100%;
			max-width: 380px;
			height: auto;
			margin: 20px auto;
			border: 3px solid #3d6fd1;
			border-radius: 10px;
			box-shadow: 0 0 25px rgba(61, 111, 209, 0.7);
		}

		h2 {
			margin-top: 35px;
			color: #fff;
			border-left: 6px solid #c8102e;
			padding-left: 12px;
			text-transform: uppercase;
		}

		strong { color: #6fa0ff; }

		ul, ol { padding-left: 22px; }
		li { margin-bottom: 6px; }

		footer {
			margin-top: 40px;
			padding: 20px;
			text-align: center;
			color: #aaa;
			background: #0a0a0a;
			border-top: 4px solid #1d428a;
		}
	</style>
</head>

<body>

	<header>
		<h1>How Basketball Works</h1>
	</header>

	<nav>
		<button class="active" onclick="showPage('game', this)">How the Game Works</button>
		<button onclick="showPage('offense', this)">Offense</button>
		<button onclick="showPage('defense', this)">Defense</button>
	</nav>

	<main>

		<!-- PAGE 1: HOW THE GAME WORKS -->
		<div id="game" class="page show">

			<img src="https://images.unsplash.com/photo-1585072064782-205b7be47bc3?q=80&w=687&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D" alt="A basketball game being played">

			<h2>The Basics</h2>
			<p>Basketball is played by two teams of five players. The goal is to score more points than the other team by shooting the ball through their hoop, which is 10 feet (3.05 metres) high. An NBA game has four 12-minute quarters. If the score is tied, teams play five-minute overtimes until someone wins.</p>
			<p><strong>Scoring:</strong> 1 point for a free throw, 2 points for a shot inside the three-point line, 3 points for a shot behind it.</p>

			<h2>The Rules</h2>
			<ul>
				<li><strong>Dribbling:</strong> you can only move with the ball by dribbling. Extra steps are travelling.</li>
				<li><strong>Shot clock:</strong> the offense has 24 seconds to shoot.</li>
				<li><strong>Fouls:</strong> pushing, holding or hitting is a foul. Six fouls and you leave the game.</li>
				<li><strong>Out of bounds:</strong> if the ball goes out, the other team gets it.</li>
			</ul>

			<h2>How to Get Into the NBA</h2>
			<ol>
				<li>Build your skills at school and club level for many years.</li>
				<li>Play at a high level: college (NCAA), overseas, or the NBA G League.</li>
				<li>Be draft eligible: at least 19 years old during the draft year and one year out of high school.</li>
				<li>Enter the NBA Draft: two rounds and 60 picks.</li>
				<li>If you are not drafted, try the Summer League or a two-way or G League contract.</li>
			</ol>

		</div>

		<!-- PAGE 2: OFFENSE -->
		<div id="offense" class="page">

			<h2>What Is Offense?</h2>
			<p>Offense is what a team does when it has the ball. The goal is to create a good shot and score. One defender can usually stop one player, but not five players who pass and move well, so teamwork matters.</p>

			<h2>The Five Positions</h2>
			<ul>
				<li><strong>Point guard:</strong> runs the offense and passes</li>
				<li><strong>Shooting guard:</strong> shoots from distance</li>
				<li><strong>Small forward:</strong> does a bit of everything</li>
				<li><strong>Power forward:</strong> scores close to the hoop and rebounds</li>
				<li><strong>Center:</strong> usually the tallest player, scores and rebounds near the basket</li>
			</ul>

			<h2>Ways to Score</h2>
			<ul>
				<li><strong>Layup:</strong> a close shot near the hoop</li>
				<li><strong>Jump shot:</strong> a shot from further away while jumping</li>
				<li><strong>Three-pointer:</strong> a shot from behind the three-point line</li>
				<li><strong>Dunk:</strong> putting the ball straight down through the hoop</li>
			</ul>

			<h2>Offensive Skills</h2>
			<p><strong>Passing</strong> gets the ball to an open teammate. <strong>Dribbling</strong> helps a player get past defenders. A <strong>screen</strong> is when a player stands still to block a defender so a teammate can get open. In a <strong>pick and roll</strong>, the screener moves toward the hoop after setting the screen. <strong>Spacing</strong> means spreading out so defenders cannot guard everyone at once.</p>

			<h2>Fast Break</h2>
			<p>A fast break is when a team wins the ball and runs up the court quickly, before the defense is set. It often ends in an easy layup or dunk.</p>

		</div>

		<!-- PAGE 3: DEFENSE -->
		<div id="defense" class="page">

			<h2>What Is Defense?</h2>
			<p>Defense is what a team does when the other team has the ball. The goal is to stop them from scoring and to win the ball back. Every stop gives your team a chance to score, which is why coaches say good defense wins games.</p>

			<h2>Types of Defense</h2>
			<ul>
				<li><strong>Man-to-man:</strong> each player guards one opponent</li>
				<li><strong>Zone:</strong> each player guards an area of the court</li>
			</ul>
			<p>Teams often switch between the two depending on the opponent.</p>

			<h2>Defensive Skills</h2>
			<ul>
				<li><strong>Stance:</strong> stay low, keep your feet moving and stay between your player and the hoop</li>
				<li><strong>Steal:</strong> taking the ball away from the other team</li>
				<li><strong>Block:</strong> knocking a shot away</li>
				<li><strong>Help defense:</strong> a teammate steps in to stop a player who got past their defender</li>
			</ul>

			<h2>Rebounding</h2>
			<p>When a shot misses, players fight for the ball. A defensive rebound ends the other team's turn with the ball. To win rebounds, players <strong>box out</strong>, which means using their body to keep the opponent away from the hoop before jumping for the ball.</p>

			<h2>Defensive Rules</h2>
			<p>Defenders cannot hit, push or hold the player with the ball. They also cannot touch a shot that is on its way down to the hoop or is above the rim. This is called <strong>goaltending</strong>.</p>

		</div>

	</main>

	<footer>Website designed by:Vishaant Gounder/ looks and colors from clude AI, 2026</footer>

	<script>
		function showPage(id, button) {
			var pages = document.querySelectorAll('.page');
			var buttons = document.querySelectorAll('nav button');

			for (var i = 0; i < pages.length; i++) {
				pages[i].classList.remove('show');
			}
			for (var j = 0; j < buttons.length; j++) {
				buttons[j].classList.remove('active');
			}

			document.getElementById(id).classList.add('show');
			button.classList.add('active');
			window.scrollTo(0, 0);
		}
	</script>
</body>
</html>
