<!DOCTYPE html>
<html>
<head>
<title>Surpriz Oyun</title>
<style>
body{
    text-align:center;
    font-family:Arial;
    background:linear-gradient(to right, #ff9a9e, #fad0c4);
}

#box{
    width:200px;
    height:200px;
    background:red;
    margin:100px auto;
    display:flex;
    align-items:center;
    justify-content:center;
    color:white;
    font-size:24px;
    cursor:pointer;
    border-radius:20px;
}

#message{
    font-size:30px;
    color:darkblue;
    margin-top:20px;
}
</style>
</head>

<body>

<h1>Surpriz Qutunu Aç! 🎁</h1>

<div id="box" onclick="openBox()">Klik et</div>

<div id="message"></div>

<script>
function openBox(){
    document.getElementById("message").innerHTML = "🎉 Təbriklər! Gizli sürpriz qazandın!";
}
</script>

</body>
</html>
