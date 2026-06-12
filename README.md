# Smart-Tracking-Device
Helps to find missing items but you first need to report them then we will be able to locate them
from flask import Flask, render_template_string, request, redirect, session

app = Flask(__name__)
app.secret_key = "smarttracker123"

users = {}

home_page = """
<h1>Smart Tracker App</h1>

<h2>Login</h2>
<form method="POST" action="/login">
    Username: <input type="text" name="username"><br><br>
    Password: <input type="password" name="password"><br><br>
    <input type="submit" value="Login">
</form>

<h2>Register</h2>
<form method="POST" action="/register">
    Username: <input type="text" name="username"><br><br>
    Password: <input type="password" name="password"><br><br>
    <input type="submit" value="Register">
</form>
"""

dashboard_page = """
<h1>Welcome {{user}}</h1>

<h2>Report Lost Item</h2>

<form method="POST" action="/report">
    Item Name:
    <input type="text" name="item"><br><br>

    Category:
    <input type="text" name="category"><br><br>

    Color:
    <input type="text" name="color"><br><br>

    Description:
    <input type="text" name="description"><br><br>

    Location Lost:
    <input type="text" name="location"><br><br>

    <input type="submit" value="Submit Report">
</form>

<br><br>

<a href="/find">
    <button>Find Missing Items</button>
</a>

<br><br>

<a href="/logout">Logout</a>
"""

@app.route("/")
def home():
    return render_template_string(home_page)

@app.route("/register", methods=["POST"])
def register():
    username = request.form["username"]
    password = request.form["password"]

    if username in users:
        return "User already exists"

    users[username] = password
    return redirect("/")

@app.route("/login", methods=["POST"])
def login():
    username = request.form["username"]
    password = request.form["password"]

    if username in users and users[username] == password:
        session["user"] = username
        return redirect("/dashboard")

    return "Invalid login details"

@app.route("/dashboard")
def dashboard():
    if "user" not in session:
        return redirect("/")

    return render_template_string(
        dashboard_page,
        user=session["user"]
    )

@app.route("/report", methods=["POST"])
def report():

    item = request.form["item"]
    category = request.form["category"]
    color = request.form["color"]
    description = request.form["description"]
    location = request.form["location"]

    with open("reports.txt", "a") as file:
        file.write(
            f"{item}, {category}, {color}, "
            f"{description}, {location}\n"
        )

    return """
    <h2>Lost Item Report Saved Successfully</h2>
    <a href='/dashboard'>Back to Dashboard</a>
    """

@app.route("/find", methods=["GET", "POST"])
def find():

    results = []

    if request.method == "POST":

        keyword = request.form["keyword"].lower()

        try:
            with open("reports.txt", "r") as file:
                for line in file:
                    if keyword in line.lower():
                        results.append(line.strip())

        except FileNotFoundError:
            results.append("No reports found.")

    return render_template_string("""
    <h1>Find Missing Items</h1>

    <form method="POST">
        Search:
        <input type="text" name="keyword">
        <input type="submit" value="Find">
    </form>

    <br>

    {% if results %}
        <h3>Results:</h3>
        {% for item in results %}
            <p>{{ item }}</p>
        {% endfor %}
    {% endif %}

    <br>
    <a href="/dashboard">Back to Dashboard</a>
    """, results=results)

@app.route("/logout")
def logout():
    session.clear()
    return redirect("/")

if __name__ == "__main__":
    app.run(debug=True)
