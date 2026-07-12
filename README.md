# Gamified-Educational-learning-
from flask import Flask, render_template_string, request, redirect, session

app = Flask(__name__)
app.secret_key = "gamified_platform"

students = {
    "student": {
        "password": "1234",
        "points": 0,
        "badge": "Beginner"
    }
}

questions = [
    {
        "question": "What is the capital of India?",
        "options": ["Delhi", "Mumbai", "Chennai", "Kolkata"],
        "answer": "Delhi"
    },
    {
        "question": "2 + 2 = ?",
        "options": ["3", "4", "5", "6"],
        "answer": "4"
    },
    {
        "question": "Python is a ______?",
        "options": ["Programming Language", "Game", "Browser", "Database"],
        "answer": "Programming Language"
    }
]

login_page = """
<h2>Gamified Educational Platform</h2>
<form method="POST">
Username:<br><input name="username"><br>
Password:<br><input type="password" name="password"><br><br>
<input type="submit" value="Login">
</form>
"""

dashboard = """
<h2>Welcome {{user}}</h2>
<p>Points: {{points}}</p>
<p>Badge: {{badge}}</p>

<a href="/quiz">Start Quiz</a><br><br>

<h3>Leaderboard</h3>
{% for s,d in students.items() %}
<p>{{s}} - {{d["points"]}} Points</p>
{% endfor %}

<br>
<a href="/logout">Logout</a>
"""

@app.route("/", methods=["GET","POST"])
def login():
    if request.method == "POST":
        user = request.form["username"]
        pwd = request.form["password"]

        if user in students and students[user]["password"] == pwd:
            session["user"] = user
            return redirect("/dashboard")

    return render_template_string(login_page)

@app.route("/dashboard")
def home():
    if "user" not in session:
        return redirect("/")

    user = session["user"]

    return render_template_string(
        dashboard,
        user=user,
        points=students[user]["points"],
        badge=students[user]["badge"],
        students=students
    )

@app.route("/quiz", methods=["GET","POST"])
def quiz():
    if "user" not in session:
        return redirect("/")

    user = session["user"]

    if request.method == "POST":
        score = 0

        for i, q in enumerate(questions):
            if request.form.get(str(i)) == q["answer"]:
                score += 10

        students[user]["points"] += score

        if students[user]["points"] >= 30:
            students[user]["badge"] = "Gold"
        elif students[user]["points"] >= 20:
            students[user]["badge"] = "Silver"

        return redirect("/dashboard")

    html = "<h2>Quiz</h2><form method='POST'>"

    for i, q in enumerate(questions):
        html += f"<p>{q['question']}</p>"
        for option in q["options"]:
            html += f"<input type='radio' name='{i}' value='{option}'>{option}<br>"

    html += "<br><input type='submit' value='Submit'></form>"

    return html
