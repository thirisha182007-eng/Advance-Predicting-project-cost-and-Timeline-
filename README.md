from kivy.app import App
from kivy.uix.screenmanager import ScreenManager, Screen
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.button import Button
from kivy.uix.gridlayout import GridLayout
from reportlab.pdfgen import canvas
import matplotlib.pyplot as plt
from kivy.uix.image import Image
import sqlite3



class LoginScreen(Screen):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = BoxLayout(orientation="vertical", padding=20, spacing=15)

        layout.add_widget(Label(text="Project Cost & Timeline Predictor", font_size=24))

        self.username = TextInput(hint_text="Username", multiline=False)
        layout.add_widget(self.username)

        self.password = TextInput(
            hint_text="Password",
            password=True,
            multiline=False
        )
        layout.add_widget(self.password)

        self.msg = Label(text="")
        layout.add_widget(self.msg)

        btn = Button(text="Login", size_hint=(1, None), height=50)
        btn.bind(on_press=self.login)
        layout.add_widget(btn)

        self.add_widget(layout)

    def login(self, instance):
        if self.username.text == "admin" and self.password.text == "1234":
            self.manager.current = "dashboard"
        else:
            self.msg.text = "Invalid Username or Password"


class DashboardScreen(Screen):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = BoxLayout(orientation="vertical", padding=20, spacing=10)

        layout.add_widget(Label(text="Dashboard", font_size=24))

        btn = Button(text="New Project")
        btn.bind(on_press=self.new_project)
        layout.add_widget(btn)

        prediction = Button(text="Prediction")
        prediction.bind(on_press=self.open_prediction)
        layout.add_widget(prediction)

        graphs = Button(text="Graphs")
        graphs.bind(on_press=self.open_graphs)
        layout.add_widget(graphs)
        
        history = Button(text="History")
        history.bind(on_press=self.open_history)
        layout.add_widget(history)

        pdf = Button(text="Generate PDF")
        pdf.bind(on_press=self.generate_pdf)
        layout.add_widget(pdf)

        logout = Button(text="Logout")
        logout.bind(on_press=self.logout)
        layout.add_widget(logout)

        self.add_widget(layout)


    def new_project(self, instance):
        self.manager.current = "new_project"


    def open_prediction(self, instance):
        self.manager.current = "prediction"


    def open_graphs(self, instance):
        self.manager.current = "graphs"
        
 
        
        


    def generate_pdf(self, instance):

        app = App.get_running_app()

        pdf = canvas.Canvas("Project_Report.pdf")

        pdf.drawString(100, 750, "Project Cost & Timeline Report")
        pdf.drawString(100, 700, "Project Name : " + app.project_name)
        pdf.drawString(100, 650, "Cost : ₹" + str(app.project_cost))
        pdf.drawString(100, 600, "Timeline : " + str(app.project_days) + " Days")

        pdf.save()


    def open_history(self, instance):
        self.manager.current = "history"

    def logout(self, instance):
        self.manager.current = "login"   
        

class NewProjectScreen(Screen):

    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = BoxLayout(
            orientation="vertical",
            padding=20,
            spacing=10
        )

        title = Label(
            text="New Project",
            font_size=22
        )
        layout.add_widget(title)

        grid = GridLayout(
            cols=2,
            spacing=10,
            padding=10,
            size_hint_y=None,
            row_default_height=50,
            row_force_default=True
        )
        grid.bind(minimum_height=grid.setter("height"))

        grid.add_widget(Label(text="Project Name"))
        self.project = TextInput(multiline=False)
        grid.add_widget(self.project)

        grid.add_widget(Label(text="Project Type"))
        self.ptype = TextInput(multiline=False)
        grid.add_widget(self.ptype)

        grid.add_widget(Label(text="Team Size"))
        self.team = TextInput(multiline=False, input_filter="int")
        grid.add_widget(self.team)

        grid.add_widget(Label(text="Features"))
        self.features = TextInput(multiline=False, input_filter="int")
        grid.add_widget(self.features)

        grid.add_widget(Label(text="Complexity"))
        self.complexity = TextInput(text="Low", multiline=False)
        grid.add_widget(self.complexity)

        grid.add_widget(Label(text="Budget"))
        self.budget = TextInput(multiline=False, input_filter="float")
        grid.add_widget(self.budget)

        layout.add_widget(grid)
        self.result = Label(text="")
        layout.add_widget(self.result)

        predict = Button(text="Predict",            size_hint_y=None, height=50)
        predict.bind(on_press=self.predict)
        layout.add_widget(predict)

        # Result Label
        

        back = Button(
            text="Back",
            size_hint_y=None,
            height=50
        )
        back.bind(on_press=self.go_back)
        layout.add_widget(back)

        self.add_widget(layout)


    def predict(self, instance):
        team = int(self.team.text)
        features = int(self.features.text)
        budget = float(self.budget.text)

        cost = team * features * 10000
        days = features * 7

        if self.complexity.text.lower() == "medium":
            days += 15
        elif self.complexity.text.lower() == "high":
            days += 30

        risk = "Low"

        if days > 60:
            risk = "Medium"

        if days > 120:
            risk = "High"

        result = f"""Cost : ₹{cost}

Timeline : {days} Days

Risk : {risk}"""

        self.result.text = result

        app = App.get_running_app()
        app.prediction_result = result
        app.project_name = self.project.text
        app.project_cost = cost
        app.project_days = days
        
        conn = sqlite3.connect("projects.db")
        cursor = conn.cursor()

        cursor.execute(
    "INSERT INTO projects(name, type, cost, days) VALUES(?,?,?,?)",
        (
            self.project.text,
            self.ptype.text,
            cost,
            days
        )
        )

        conn.commit()
        conn.close()
        
    def go_back(self, instance):
        self.manager.current = "dashboard"        
    
        
class PredictionScreen(Screen):

    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = BoxLayout(
            orientation="vertical",
            padding=20,
            spacing=15
        )

        layout.add_widget(Label(text="Prediction Result", font_size=24))

        self.result = Label(text="", font_size=18)
        layout.add_widget(self.result)

        back = Button(text="Back", size_hint_y=None, height=50)
        back.bind(on_press=self.go_back)
        layout.add_widget(back)

        self.add_widget(layout)

    def on_enter(self):
        self.result.text = App.get_running_app().prediction_result

    def go_back(self, instance):
        self.manager.current = "dashboard"       

class GraphsScreen(Screen):

    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = BoxLayout(
            orientation="vertical",
            padding=20,
            spacing=15
        )

        layout.add_widget(
            Label(
                text="Project Statistics",
                font_size=24
            )
        )

        self.graph = Image()
        layout.add_widget(self.graph)

        self.info = Label(
            text="",
            font_size=18
        )
        layout.add_widget(self.info)

        back = Button(
            text="Back",
            size_hint_y=None,
            height=50
        )
        back.bind(on_press=self.go_back)
        layout.add_widget(back)

        self.add_widget(layout)

    def on_enter(self):
        app = App.get_running_app()

        labels = ["Cost", "Days"]
        values = [app.project_cost, app.project_days]

        plt.figure(figsize=(4, 3))
        plt.bar(labels, values)
        plt.title("Project Cost & Timeline")
        plt.savefig("graph.png")
        plt.close()

        self.graph.source = "graph.png"
        self.graph.reload()

        self.info.text = (
            f"Project Name : {app.project_name}\n"
            f"Cost : ₹{app.project_cost}\n"
            f"Timeline : {app.project_days} Days"
        )

    def go_back(self, instance):
        self.manager.current = "dashboard"
        
class HistoryScreen(Screen):

    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        layout = BoxLayout(
            orientation="vertical",
            padding=20,
            spacing=10
        )

        layout.add_widget(Label(
            text="Project History",
            font_size=24
        ))

        self.history = Label(text="")
        layout.add_widget(self.history)

        delete = Button(
            text="Delete All History",
            size_hint_y=None,
            height=50
        )
        delete.bind(on_press=self.delete_history)
        layout.add_widget(delete)
        back = Button(
            text="Back",
            size_hint_y=None,
            height=50
         )
        back.bind(on_press=self.go_back)
        layout.add_widget(back)

        self.add_widget(layout)

    def on_enter(self):
        conn = sqlite3.connect("projects.db")
        cursor = conn.cursor()

        cursor.execute("SELECT name, type, cost, days FROM projects")

        rows = cursor.fetchall()

        conn.close()

        text = ""

        for row in rows:
            text += (
                f"Project: {row[0]}\n"
                f"Type: {row[1]}\n"
                f"Cost: ₹{row[2]}\n"
                f"Days: {row[3]}\n\n"
            )

        self.history.text = text
        
    def delete_history(self, instance):
        conn = sqlite3.connect("projects.db")
        cursor = conn.cursor()

        cursor.execute("DELETE FROM projects")

        conn.commit()
        conn.close()

        self.history.text = "No project history available."
        
    def go_back(self, instance):
        self.manager.current = "dashboard"        
        
class MyApp(App):

    prediction_result = ""
    project_name = ""
    project_cost = 0
    project_days = 0

    def build(self):
        sm = ScreenManager()

        sm.add_widget(LoginScreen(name="login"))
        sm.add_widget(DashboardScreen(name="dashboard"))
        sm.add_widget(NewProjectScreen(name="new_project"))
        sm.add_widget(PredictionScreen(name="prediction"))
        sm.add_widget(GraphsScreen(name="graphs"))
        sm.add_widget(HistoryScreen(name="history"))
        
        conn = sqlite3.connect("projects.db")
        cursor = conn.cursor()

        cursor.execute("""
CREATE TABLE IF NOT EXISTS projects(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    type TEXT,
    cost INTEGER,
    days INTEGER
)
        """)

        conn.commit()
        conn.close()

        return sm


if __name__ == "__main__":
    MyApp().run()

