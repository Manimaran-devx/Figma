# Ex08 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
<!DOCTYPE html>
<html>
<head>
<title>Marathon Application</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 30px;
    background: #17252b;
    font-family: Arial, sans-serif;
}

.screens {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.phone {
    width: 300px;
    min-height: 620px;
    background: #f5fff0;
    border-radius: 20px;
    overflow: hidden;
    text-align: center;
    box-shadow: 0 8px 20px #0005;
}

.header {
    background: #d5f2b5;
    padding: 25px 10px;
    border-bottom: 5px solid #183d29;
}

.header h1 {
    margin: 0;
    font-size: 32px;
    color: #183d29;
}

.content {
    padding: 30px 20px;
}

img {
    width: 100%;
    height: 170px;
    object-fit: cover;
    border-radius: 15px;
}

h2 {
    color: #19482e;
    margin-top: 25px;
}

p {
    color: #607469;
    line-height: 1.5;
}

button {
    width: 100%;
    padding: 14px;
    margin-top: 20px;
    border: none;
    border-radius: 10px;
    background: #19482e;
    color: white;
    font-size: 20px;
    cursor: pointer;
}

button:hover {
    background: #287c49;
}

/* SECOND SCREEN */

.login {
    background: #eaffea;
}

.login .header {
    background: #17a63d;
}

.login .header h1 {
    color: white;
}

.logo {
    margin: 30px auto;
    width: 180px;
    height: 180px;
    background: white;
    border-radius: 20px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    color: #174b2c;
}

.runner {
    font-size: 65px;
}

.logo h3 {
    margin: 5px;
}

.login button:last-child {
    background: #d9f0d9;
    color: #19482e;
}

/* THIRD SCREEN */

.details {
    background: #e8fffa;
}

.details .header {
    background: #10bda0;
}

.details .header h1 {
    color: white;
}

.details .content {
    text-align: left;
}

label {
    display: block;
    margin-top: 25px;
    margin-bottom: 10px;
    color: #126451;
    font-size: 18px;
    font-weight: bold;
}

input {
    width: 100%;
    padding: 14px;
    border: 2px solid #b8e8dc;
    border-radius: 10px;
    font-size: 16px;
}

.thankyou {
    margin-top: 35px;
    padding: 20px;
    background: #d2f7ed;
    border-radius: 12px;
    text-align: center;
    color: #167461;
}

@media(max-width: 700px) {
    .screens {
        flex-direction: column;
        align-items: center;
    }
}
</style>
</head>

<body>

<div class="screens">

<!-- FIRST SCREEN -->

<div class="phone">

    <div class="header">
        <h1>Marathon</h1>
    </div>

    <div class="content">

        <p>RUN • CHALLENGE • ACHIEVE</p>

        <img src="https://images.unsplash.com/photo-1552674605-db6ffd4facb5?w=600"
        alt="Marathon runners">

        <h2>Ready to Run?</h2>

        <p>Join the marathon and make every mile count.</p>

        <button onclick="alert('Registration Started!')">
            Register Now
        </button>

    </div>
</div>


<!-- SECOND SCREEN -->

<div class="phone login">

    <div class="header">
        <h1>Marathon</h1>
    </div>

    <div class="content">

        <p>WELCOME BACK</p>

        <div class="logo">
            <div class="runner">🏃</div>
            <h3>MARATHON</h3>
            <small>EVENT</small>
        </div>

        <h2>Welcome Runner!</h2>

        <p>Sign in to continue your journey.</p>

        <button onclick="alert('Login Selected!')">
            Login
        </button>

        <button onclick="alert('Sign Up Selected!')">
            Sign Up
        </button>

    </div>
</div>


<!-- THIRD SCREEN -->

<div class="phone details">

    <div class="header">
        <h1>Marathon</h1>
    </div>

    <div class="content">

        <h2>Your Details</h2>

        <p>Complete your registration details.</p>

        <form onsubmit="showMessage(event)">

            <label>Username:</label>

            <input type="text"
            id="username"
            placeholder="Enter username"
            required>

            <label>E-Mail:</label>

            <input type="email"
            id="email"
            placeholder="Enter email"
            required>

            <button type="submit">
                Submit
            </button>

        </form>

        <div class="thankyou" id="message"
        style="display:none">

            <h3>Thank You!</h3>

            <p>All The Best...!</p>

        </div>

    </div>
</div>

</div>

<script>

function showMessage(event) {

    event.preventDefault();

    document.getElementById("message")
    .style.display = "block";

}

</script>

</body>
</html>

```
## OUTPUT:
<img width="417" height="801" alt="Screenshot 2026-12-18 101247" src="https://github.com/user-attachments/assets/d15bd1c1-5abc-4c37-beb2-741edb41eec7" />
<img width="407" height="777" alt="Screenshot 2026-12-18 101253" src="https://github.com/user-attachments/assets/0b285efc-aa27-45b4-8d27-52354545ea3b" />
<img width="415" height="782" alt="Screenshot 2026-12-18 101314" src="https://github.com/user-attachments/assets/752c1bce-2683-4573-8db7-9d7c0af4e3de" />




## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
