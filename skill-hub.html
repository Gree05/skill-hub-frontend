<!DOCTYPE html>
<html>
<head>
    <title>Skill Hub</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #f4f4f4;
        }
        .container {
            margin-top: 50px;
        }
        input, button {
            padding: 10px;
            margin: 8px;
            width: 200px;
        }
        button {
            background: green;
            color: white;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background: darkgreen;
        }
        ul {
            list-style: none;
        }
    </style>
</head>
<body>

<div class="container" id="home">
    <h1>Welcome to Skill Hub</h1>
    <p>Learn skills. Build your career.</p>
    <button onclick="showLogin()">Login</button>
</div>

<div class="container" id="login" style="display:none;">
    <h2>Login</h2>
    <input type="text" id="username" placeholder="Username"><br>
    <input type="password" id="password" placeholder="Password"><br>
    <button onclick="login()">Login</button>
</div>

<div class="container" id="dashboard" style="display:none;">
    <h2>Available Courses</h2>
    <ul id="courseList"></ul>
</div>

<script>
function showLogin(){
    document.getElementById("home").style.display="none";
    document.getElementById("login").style.display="block";
}

function login(){
    fetch("http://127.0.0.1:5000/login",{
        method:"POST",
        headers:{"Content-Type":"application/json"},
        body:JSON.stringify({
            username:document.getElementById("username").value,
            password:document.getElementById("password").value
        })
    })
    .then(res=>res.json())
    .then(data=>{
        if(data.success){
            document.getElementById("login").style.display="none";
            document.getElementById("dashboard").style.display="block";
            loadCourses();
        } else {
            alert("Invalid Login");
        }
    });
}

function loadCourses(){
    fetch("http://127.0.0.1:5000/courses")
    .then(res=>res.json())
    .then(data=>{
        let list=document.getElementById("courseList");
        list.innerHTML="";
        data.forEach(course=>{
            let li=document.createElement("li");
            li.innerHTML="<b>"+course[0]+"</b><br>"+course[1]+"<br><br>";
            list.appendChild(li);
        });
    });
}
</script>

</body>
</html>
