<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Welcome to Newro Learning with AI</title>

<style>
body {
    font-family: Arial;
    background: #eef2f3;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
.box {
    background: white;
    padding: 25px;
    width: 400px;
    border-radius: 8px;
    box-shadow: 0 0 10px rgba(0,0,0,0.2);
    text-align: center;
    margin: 10px;
}
input, button {
    width: 100%;
    padding: 10px;
    margin-top: 10px;
}
button {
    background: #4CAF50;
    color: white;
    border: none;
    cursor: pointer;
}
.hidden { display: none; }
.error { color: red; }
.success { color: green; }
</style>
</head>

<body>

<!-- SIGN IN PAGE -->
<div class="box" id="signinBox">
    <h2>Welcome to Newro Learning with AI</h2>
    <button onclick="selectRole('teacher')">Teacher Login</button>
    <button onclick="selectRole('student')">Student Login</button>
</div>

<!-- LOGIN FORM -->
<div class="box hidden" id="loginBox">
    <h3 id="loginTitle"></h3>
    <input type="text" id="loginName" placeholder="Name">
    <input type="password" id="loginPassword" placeholder="Password">
    <button onclick="login()">Login</button>
    <p class="error" id="loginMsg"></p>
</div>

<!-- TEACHER HOME -->
<div class="box hidden" id="teacherBox">
    <h3>Create Class</h3>
    <input type="text" id="className" placeholder="Class Name">
    <button onclick="generateClassPassword()">Generate Class Password</button>
    <input type="text" id="classPassword" readonly>
    <button onclick="saveClass()">Save Class</button>
    <p class="success" id="teacherMsg"></p>

    <hr>
    <h4>Share Class via WhatsApp</h4>
    <input type="text" id="whatsappNumber" placeholder="10-digit mobile number">
    <button onclick="shareWhatsApp()">Share Class</button>
</div>

<!-- STUDENT HOME -->
<div class="box hidden" id="studentBox">
    <h3>Join Class</h3>
    <input type="text" id="studentClassName" placeholder="Class Name">
    <input type="password" id="studentClassPassword" placeholder="Class Password">
    <button onclick="joinClass()">Join</button>
    <p class="error" id="studentMsg"></p>
</div>

<!-- CLASS PAGE -->
<div class="box hidden" id="classPage">
    <h2>Class Opened 🎉</h2>
    <p class="success">Welcome to your class</p>
    <button onclick="location.reload()">Logout</button>
</div>

<script>
// ================= STATE =================
let role = "";
let savedClassName = "";
let savedClassPassword = "";

// ================= ROLE SELECTION =================
function selectRole(r) {
    role = r;
    signinBox.classList.add("hidden");
    loginBox.classList.remove("hidden");
    loginTitle.innerText = r === "teacher" ? "Teacher Login" : "Student Login";
}

// ================= LOGIN =================
function validLoginPassword(pwd) {
    return /^[A-Z]{2}[a-z]{4}$/.test(pwd);
}

function login() {
    if (!validLoginPassword(loginPassword.value)) {
        loginMsg.innerText = "Password must have 2 capital & 4 small letters";
        return;
    }
    loginBox.classList.add("hidden");
    role === "teacher"
        ? teacherBox.classList.remove("hidden")
        : studentBox.classList.remove("hidden");
}

// ================= TEACHER =================
function generateClassPassword() {
    const caps = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    const nums = "0123456789";
    const special = "@#$%&*";
    classPassword.value =
        caps[Math.floor(Math.random()*caps.length)] +
        caps[Math.floor(Math.random()*caps.length)] +
        nums[Math.floor(Math.random()*nums.length)] +
        nums[Math.floor(Math.random()*nums.length)] +
        nums[Math.floor(Math.random()*nums.length)] +
        nums[Math.floor(Math.random()*nums.length)] +
        special[Math.floor(Math.random()*special.length)] +
        special[Math.floor(Math.random()*special.length)];
}

function saveClass() {
    savedClassName = className.value;
    savedClassPassword = classPassword.value;
    if (!savedClassName || !savedClassPassword) {
        teacherMsg.innerText = "Please complete class details";
        return;
    }
    teacherMsg.innerText = Class Created: ${savedClassName};
}

// ================= WHATSAPP SHARE (HTTPS FIXED) =================
function shareWhatsApp() {
    const number = whatsappNumber.value;
    if (!/^\d{10}$/.test(number)) {
        alert("Enter valid 10-digit number");
        return;
    }

    // 🔒 Force HTTPS
    const baseUrl = https://${window.location.host}${window.location.pathname};
    const link = ${baseUrl}?class=${encodeURIComponent(savedClassName)}&pass=${encodeURIComponent(savedClassPassword)};

    const msg = `Join My Class
Class: ${savedClassName}
Password: ${savedClassPassword}
Secure Link: ${link}`;

    window.open(https://wa.me/91${number}?text=${encodeURIComponent(msg)}, "_blank");
}

// ================= STUDENT =================
function joinClass() {
    if (
        studentClassName.value === savedClassName &&
        studentClassPassword.value === savedClassPassword
    ) {
        studentBox.classList.add("hidden");
        classPage.classList.remove("hidden");
    } else {
        studentMsg.innerText = "Invalid class name or password";
    }
}

// ================= AUTO-FILL FROM LINK =================
window.onload = function () {
    const params = new URLSearchParams(window.location.search);
    if (params.get("class") && params.get("pass")) {
        studentClassName.value = params.get("class");
        studentClassPassword.value = params.get("pass");
        selectRole("student");
    }
};
</script>

</body>
</html>
