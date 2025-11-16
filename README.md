<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Solar Power Dashboard</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
    background: radial-gradient(circle at top, #000000, #0a0a0a);
    font-family: Arial, sans-serif;
    color: white;
    text-align: center;
}

h1 {
    margin-top: 20px;
    text-shadow: 0 0 20px #00eaff;
}

/* CARD DESIGN */
.card {
    background: rgba(255, 255, 255, 0.05);
    border-radius: 20px;
    padding: 25px;
    margin: 20px auto;
    width: 80%;
    backdrop-filter: blur(5px);
    border: 2px solid rgba(0,255,255,0.2);
    box-shadow: 0 0 25px #00eaff80;
    transition: 0.3s;
}

/* GLOW ANIMATION */
.card:hover {
    box-shadow: 0 0 40px #00eaff;
    transform: scale(1.02);
}

/* BIG NUMBER *
