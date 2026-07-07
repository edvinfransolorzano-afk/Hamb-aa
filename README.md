<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Promediar es del diablo</title>

<style>
    body{
        margin:0;
        height:100vh;
        display:flex;
        justify-content:center;
        align-items:center;
        background:linear-gradient(135deg,#1a0000,#4b0000,#000);
        overflow:hidden;
        font-family:Arial, Helvetica, sans-serif;
    }

    h1{
        color:#ff4444;
        font-size:4rem;
        text-align:center;
        text-shadow:0 0 10px #ff0000,
                    0 0 20px #ff0000,
                    0 0 40px #ff6600;
        animation:flotar 2s ease-in-out infinite,
                  temblar .12s infinite alternate;
    }

    @keyframes flotar{
        0%,100%{transform:translateY(0);}
        50%{transform:translateY(-15px);}
    }

    @keyframes temblar{
        from{margin-left:-2px;}
        to{margin-left:2px;}
    }

    .emoji{
        position:absolute;
        font-size:2rem;
        animation:caer linear infinite;
    }

    @keyframes caer{
        from{
            transform:translateY(-10vh) rotate(0deg);
        }
        to{
            transform:translateY(110vh) rotate(360deg);
        }
    }
</style>
</head>
<body>

<h1>😈 Promediar es del diablo 🔥</h1>

<script>
for(let i=0;i<25;i++){
    const e=document.createElement("div");
    e.className="emoji";
    e.textContent=Math.random()>0.5?"😈":"🔥";
    e.style.left=Math.random()*100+"vw";
    e.style.animationDuration=(3+Math.random()*5)+"s";
    e.style.animationDelay=(-Math.random()*5)+"s";
    document.body.appendChild(e);
}
</script>

</body>
</html>
