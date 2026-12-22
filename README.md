
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Cartoon Maker</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#101426;color:white}
header{padding:22px;background:#202949;text-align:center}
header h1{color:#8ee8ff;margin:0}
nav{display:flex;gap:8px;flex-wrap:wrap;padding:12px;background:#171e35}
nav button{background:#303d60;color:white;border:0;padding:11px;border-radius:8px}
main{padding:18px;max-width:850px;margin:auto}
.panel{background:#202949;padding:18px;border-radius:14px;margin-bottom:16px}
h2{color:#8ee8ff}
label{display:block;margin-top:14px;margin-bottom:7px}
input,textarea,select{width:100%;padding:12px;border:0;border-radius:8px;background:#f1f4ff;color:#17203b}
textarea{min-height:100px}
.action{background:#19b8c9;color:#071526;font-weight:bold;border:0;padding:13px 18px;border-radius:9px;margin-top:15px;width:100%}
#result{white-space:pre-wrap;line-height:1.6}
small{color:#c4cce0}
</style>
</head>
<body>
<header>
<h1>🎬 AI Cartoon Maker</h1>
<p>Create your own cartoon stories and episodes</p>
</header>
<nav>
<button onclick="show('home')">Home</button>
<button onclick="show('character')">Characters</button>
<button onclick="show('story')">Story Generator</button>
<button onclick="show('episode')">Episode Maker</button>
<button onclick="show('voice')">Voice & Dialogue</button>
<button onclick="show('projects')">My Projects</button>
</nav>
<main>
<section id="home" class="panel">
<h2>Welcome to AI Cartoon Maker!</h2>
<p>Create original cartoon characters, stories and animation plans.</p>
<p>🎨 Character Creator</p>
<p>📖 Story Generator</p>
<p>🎞️ 3–5 Minute Cartoon Episodes</p>
<p>🎙️ Voice & Dialogue Planning</p>
<p>🖼️ AI Image and Video Generation (service connection needed)</p>
</section>
<section id="character" class="panel" hidden>
<h2>Character Creator</h2>
<label>Character Name</label>
<input id="charName" placeholder="Enter character name">
<label>Character Appearance and Clothes</label>
<textarea id="charDetails" placeholder="Describe face, hair, clothes and personality"></textarea>
<button class="action" onclick="makeCharacter()">Save Character Details</button>
<p id="charResult"></p>
</section>
<section id="story" class="panel" hidden>
<h2>Cartoon Story Generator</h2>
<label>Your Story Idea</label>
<textarea id="storyIdea" placeholder="Write your cartoon story idea"></textarea>
<label>Animation Style</label>
<select id="style">
<option>3D Cartoon</option>
<option>2D Cartoon</option>
<option>Anime Style</option>
<option>Funny Kids Cartoon</option>
</select>
<button class="action" onclick="makeStory()">Create Story Plan</button>
</section>
<section id="episode" class="panel" hidden>
<h2>Cartoon Episode Maker</h2>
<label>Episode Duration</label>
<select id="duration">
<option value="180">3 Minutes</option>
<option value="300">5 Minutes</option>
</select>
<label>Duration of Each Scene</label>
<select id="sceneDuration">
<option value="5">5 Seconds</option>
<option value="10">10 Seconds</option>
<option value="15">15 Seconds</option>
</select>
<label>Full Episode Story</label>
<textarea id="episodeStory" placeholder="Write your complete episode story"></textarea>
<button class="action" onclick="makeEpisode()">Create Episode Plan</button>
</section>
<section id="voice" class="panel" hidden>
<h2>Voice & Dialogue</h2>
<label>Character Name</label>
<input id="voiceName" placeholder="Character name">
<label>Dialogue</label>
<textarea id="dialogue" placeholder="Write character dialogue"></textarea>
<p><small>Voice generation will be added after connecting an AI voice service.</small></p>
</section>
<section id="projects" class="panel" hidden>
<h2>My Projects</h2>
<p>Your generated plans will appear here in a future update.</p>
</section>
<section class="panel">
<h2>Your Result</h2>
<div id="result">Your cartoon plan will appear here.</div>
</section>
</main>
<script>
function show(id){
document.querySelectorAll('main section').forEach(s=>s.hidden=true);
document.getElementById(id).hidden=false;
}
function makeCharacter(){
let n=document.getElementById('charName').value;
let d=document.getElementById('charDetails').value;
document.getElementById('charResult').textContent="Character details saved for this session: "+n;
document.getElementById('result').textContent="CHARACTER: "+n+"\nDETAILS: "+d;
}
function makeStory(){
let idea=document.getElementById('storyIdea').value;
let style=document.getElementById('style').value;
document.getElementById('result').textContent="STORY PLAN\nStyle: "+style+"\nStory idea: "+idea+"\n\nDevelop this idea into scenes with a beginning, middle and ending.";
}
function makeEpisode(){
let total=Number(document.getElementById('duration').value);
let scene=Number(document.getElementById('sceneDuration').value);
let story=document.getElementById('episodeStory').value;
if(!story.trim()){alert("Please write your episode story first.");return;}
let count=Math.ceil(total/scene);
let output="CARTOON EPISODE PLAN\nDuration: "+total/60+" minutes\nScene length: "+scene+" seconds\nNumber of scenes: "+count+"\n\nStory: "+story+"\n\n";
for(let i=1;i<=count;i++){
output+="Scene "+i+": "+scene+" seconds\nContinue the story while keeping the same character appearance, clothes, voice and location where appropriate.\n\n";
}
document.getElementById('result').textContent=output;
}
</script>
</body>
</html>
