import csv
import hashlib
import os
import random
import sqlite3
import tkinter as tk
from collections import defaultdict
from datetime import date, datetime
from tkinter import filedialog, messagebox, ttk

APP_DIR = os.path.dirname(os.path.abspath(__file__))
DB_PATH = os.path.join(APP_DIR, "seatplanner.db")

BG = "#f1f5f9"
NAVY = "#172554"
BLUE = "#1d4ed8"
TEAL = "#0f766e"
WHITE = "#ffffff"
TEXT = "#0f172a"
MUTED = "#64748b"
BORDER = "#cbd5e1"


def hash_password(password: str) -> str:
    return hashlib.sha256(password.encode("utf-8")).hexdigest()


def connect_db():
    con = sqlite3.connect(DB_PATH)
    con.row_factory = sqlite3.Row
    con.execute("PRAGMA foreign_keys = ON")
    return con


def init_db():
    with connect_db() as con:
        con.executescript("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            full_name TEXT NOT NULL,
            username TEXT UNIQUE NOT NULL,
            password TEXT NOT NULL,
            role TEXT NOT NULL DEFAULT 'Exam Coordinator'
        );

        CREATE TABLE IF NOT EXISTS rooms (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            room_name TEXT UNIQUE NOT NULL,
            building TEXT NOT NULL,
            rows INTEGER NOT NULL,
            cols INTEGER NOT NULL,
            bench_capacity INTEGER NOT NULL DEFAULT 2
        );

        CREATE TABLE IF NOT EXISTS students (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            roll_no TEXT UNIQUE NOT NULL,
            name TEXT NOT NULL,
            course TEXT NOT NULL,
            semester TEXT NOT NULL
        );

        CREATE TABLE IF NOT EXISTS allocations (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            room_id INTEGER NOT NULL,
            student_id INTEGER NOT NULL,
            row_num INTEGER NOT NULL,
            col_num INTEGER NOT NULL,
            seat_pos TEXT NOT NULL,
            mode TEXT NOT NULL,
            exam_date TEXT NOT NULL,
            FOREIGN KEY (room_id) REFERENCES rooms(id) ON DELETE CASCADE,
            FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE
        );
        """)

        if con.execute("SELECT COUNT(*) FROM users").fetchone()[0] == 0:
            con.execute(
                "INSERT INTO users(full_name, username, password, role) VALUES(?,?,?,?)",
                ("Admin Coordinator", "admin", hash_password("admin123"), "Exam Coordinator")
            )

        if con.execute("SELECT COUNT(*) FROM rooms").fetchone()[0] == 0:
            sample_rooms = [
                ("LT-101", "Main Academic Block", 5, 4, 2),
                ("LT-102", "Main Academic Block", 6, 4, 2),
                ("CS-LAB-1", "Computing Block", 5, 5, 1),
            ]
            con.executemany(
                "INSERT INTO rooms(room_name, building, rows, cols, bench_capacity) VALUES(?,?,?,?,?)",
                sample_rooms
            )

        if con.execute("SELECT COUNT(*) FROM students").fetchone()[0] == 0:
            sample_students = [
                ("UU260101", "Aarav Sharma", "BCA-301 (Python)", "Sem 3"),
                ("UU260102", "Priya Nair", "BCA-301 (Python)", "Sem 3"),
                ("UU260103", "Rohan Mehta", "BCA-301 (Python)", "Sem 3"),
                ("UU260104", "Isha Kapoor", "BCA-301 (Python)", "Sem 3"),
                ("UU260201", "Vikram Singh", "BBA-302 (Finance)", "Sem 3"),
                ("UU260202", "Neha Verma", "BBA-302 (Finance)", "Sem 3"),
                ("UU260203", "Karan Patel", "BBA-302 (Finance)", "Sem 3"),
                ("UU260204", "Ananya Joshi", "BBA-302 (Finance)", "Sem 3"),
                ("UU260301", "Devansh Rawat", "BSC-305 (Physics)", "Sem 3"),
                ("UU260302", "Sneha Bisht", "BSC-305 (Physics)", "Sem 3"),
                ("UU260303", "Kabir Negi", "BSC-305 (Physics)", "Sem 3"),
                ("UU260304", "Meera Joshi", "BSC-305 (Physics)", "Sem 3"),
            ]
            con.executemany(
                "INSERT INTO students(roll_no, name, course, semester) VALUES(?,?,?,?)",
                sample_students
            )


def order_students_for_mode(students, mode: str):
    students_list = list(students)
    if mode == "Sequential (Roll No)":
        return sorted(students_list, key=lambda s: s["roll_no"])
    elif mode == "Randomized Shuffle":
        random.shuffle(students_list)
        return students_list
    else:
        buckets = defaultdict(list)
        for s in sorted(students_list, key=lambda x: x["roll_no"]):
            buckets[s["course"]].append(s)
        ordered = []
        while any(buckets.values()):
            for course in sorted(buckets.keys(), key=lambda k: len(buckets[k]), reverse=True):
                if buckets[course]:
                    ordered.append(buckets[course].pop(0))
        return ordered


class SeatPlannerApp(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("SeatPlanner Pro | Classroom Seating Planner System")
        self.geometry("1240x760")
        self.minsize(1040, 660)
        self.configure(bg=BG)
        self.current_user = None
        self.selected_room_id = None
        self.selected_student_id = None
        self.setup_styles()
        self.show_login()

    def setup_styles(self):
        style = ttk.Style(self)
        style.theme_use("clam")
        style.configure("TFrame", background=BG)
        style.configure("TLabel", background=BG, foreground=TEXT, font=("Segoe UI", 10))
        style.configure("TButton", font=("Segoe UI", 10, "bold"), padding=(12, 7))
        style.configure("Primary.TButton", background=BLUE, foreground=WHITE)
        style.map("Primary.TButton", background=[("active", "#1e40af")])
        style.configure("Accent.TButton", background=TEAL, foreground=WHITE)
        style.map("Accent.TButton", background=[("active", "#115e59")])
        style.configure("Treeview", rowheight=28, font=("Segoe UI", 9),
                        background=WHITE, fieldbackground=WHITE, foreground=TEXT)
        style.configure("Treeview.Heading", font=("Segoe UI", 9, "bold"),
                        background="#e2e8f0", foreground=NAVY, padding=6)
        style.configure("TNotebook", background=BG, borderwidth=0)
        style.configure("TNotebook.Tab", padding=(16, 9), font=("Segoe UI", 10, "bold"))

    def clear_window(self):
        for w in self.winfo_children():
            w.destroy()

    def show_login(self):
        self.clear_window()
        outer = tk.Frame(self, bg=BG)
        outer.pack(fill="both", expand=True)

        card = tk.Frame(outer, bg=WHITE, padx=40, pady=36,
                        highlightbackground=BORDER, highlightthickness=1)
        card.place(relx=0.5, rely=0.5, anchor="center", width=420, height=450)

        tk.Label(card, text="SEATPLANNER PRO", bg=WHITE, fg=BLUE,
                 font=("Segoe UI", 22, "bold")).pack(pady=(8, 2))
        tk.Label(card, text="CLASSROOM SEATING PLANNER", bg=WHITE, fg=MUTED,
                 font=("Segoe UI", 9, "bold")).pack(pady=(0, 24))
        tk.Label(card, text="Coordinator Login", bg=WHITE, fg=NAVY,
                 font=("Segoe UI", 15, "bold")).pack(anchor="w")
        tk.Label(card, text="Sign in to manage rooms and exam seating plans.",
                 bg=WHITE, fg=MUTED).pack(anchor="w", pady=(2, 16))

        self.u_entry = self.make_input(card, "Username", "admin")
        self.p_entry = self.make_input(card, "Password", "admin123", show="•")

        ttk.Button(card, text="SIGN IN", style="Primary.TButton",
                   command=self.handle_login).pack(fill="x", pady=(20, 10))
        tk.Label(card, text="Default Credentials: admin  |  admin123",
                 bg=WHITE, fg=MUTED, font=("Segoe UI", 9)).pack()

    def make_input(self, parent, label, default="", show=None):
        box = tk.Frame(parent, bg=WHITE)
        box.pack(fill="x", pady=6)
        tk.Label(box, text=label, bg=WHITE, fg=MUTED,
                 font=("Segoe UI", 9, "bold")).pack(anchor="w", pady=(0, 4))
        ent = ttk.Entry(box, show=show)
        ent.pack(fill="x", ipady=6)
        ent.insert(0, default)
        return ent

    def handle_login(self):
        uname = self.u_entry.get().strip()
        pwd = self.p_entry.get()
        with connect_db() as con:
            user = con.execute(
                "SELECT * FROM users WHERE username=? AND password=?",
                (uname, hash_password(pwd))
            ).fetchone()
        if not user:
            messagebox.showerror("Authentication Failed", "Invalid username or password.")
            return
        self.current_user = user
        self.show_main_app()

    def show_main_app(self):
        self.clear_window()
        shell = tk.Frame(self, bg=BG)
        shell.pack(fill="both", expand=True)

        sidebar = tk.Frame(shell, bg=NAVY, width=230)
        sidebar.pack(side="left", fill="y")
        sidebar.pack_propagate(False)

        tk.Label(sidebar, text="SEATPLANNER", bg=NAVY, fg=WHITE,
                 font=("Segoe UI", 20, "bold")).pack(anchor="w", padx=20, pady=(26, 2))
        tk.Label(sidebar, text="ACADEMIC SEATING ENGINE", bg=NAVY, fg="#93c5fd",
                 font=("Segoe UI", 8, "bold")).pack(anchor="w", padx=20, pady=(0, 28))

        nav_items = [
            ("Dashboard", 0),
            ("Classrooms", 1),
            ("Students", 2),
            ("Seating Generator", 3),
        ]
        for label, idx in nav_items:
            ttk.Button(sidebar, text=label,
                       command=lambda i=idx: self.notebook.select(i)).pack(fill="x", padx=14, pady=5)

        tk.Frame(sidebar, bg="#334155", height=1).pack(fill="x", padx=18, pady=22)
        tk.Label(
            sidebar,
            text=f"Logged in as:\n{self.current_user['full_name']}\n({self.current_user['role']})",
            bg=NAVY, fg="#cbd5e1", justify="left", font=("Segoe UI", 9)
        ).pack(anchor="w", padx=20)
        ttk.Button(sidebar, text="Log Out", command=self.show_login).pack(side="bottom", fill="x", padx=14, pady=18)

        content = tk.Frame(shell, bg=BG, padx=24, pady=20)
        content.pack(side="left", fill="both", expand=True)

        header = tk.Frame(content, bg=BG)
        header.pack(fill="x", pady=(0, 14))
        tk.Label(header, text="Classroom Seating Administration", bg=BG, fg=NAVY,
                 font=("Segoe UI", 19, "bold")).pack(side="left")
        tk.Label(header, text=datetime.now().strftime("%A, %d %B %Y"), bg=BG, fg=MUTED,
                 font=("Segoe UI", 10)).pack(side="right", pady=6)

        self.notebook = ttk.Notebook(content)
        self.notebook.pack(fill="both", expand=True)

        self.tab_dash = ttk.Frame(self.notebook, padding=14)
        self.tab_rooms = ttk.Frame(self.notebook, padding=14)
        self.tab_students = ttk.Frame(self.notebook, padding=14)
        self.tab_alloc = ttk.Frame(self.notebook, padding=14)

        self.notebook.add(self.tab_dash, text="Dashboard")
        self.notebook.add(self.tab_rooms, text="Classrooms")
        self.notebook.add(self.tab_students, text="Students")
        self.notebook.add(self.tab_alloc, text="Seating Generator")

        self.build_dashboard()
        self.build_rooms()
        self.build_students()
        self.build_allocator()

    def make_tree(self, parent, cols, height=10):
        wrap = tk.Frame(parent, bg=WHITE)
        wrap.pack(fill="both", expand=True)
        keys = [c[0] for c in cols]
        tree = ttk.Treeview(wrap, columns=keys, show="headings", height=height)
        for k, title, w in cols:
            tree.heading(k, text=title)
            tree.column(k, width=w, minwidth=60, anchor="w")
        sy = ttk.Scrollbar(wrap, orient="vertical", command=tree.yview)
        tree.configure(yscrollcommand=sy.set)
        tree.grid(row=0, column=0, sticky="nsew")
        sy.grid(row=0, column=1, sticky="ns")
        wrap.rowconfigure(0, weight=1)
        wrap.columnconfigure(0, weight=1)
        return tree

    def build_dashboard(self):
        for w in self.tab_dash.winfo_children():
            w.destroy()
        with connect_db() as con:
            r_cnt = con.execute("SELECT COUNT(*) FROM rooms").fetchone()[0]
            cap_sum = con.execute("SELECT COALESCE(SUM(rows*cols*bench_capacity),0) FROM rooms").fetchone()[0]
            s_cnt = con.execute("SELECT COUNT(*) FROM students").fetchone()[0]
            a_cnt = con.execute("SELECT COUNT(*) FROM allocations").fetchone()[0]
            recent = con.execute("""
                SELECT r.room_name, st.roll_no, st.name, st.course, a.row_num, a.col_num, a.seat_pos
                FROM allocations a
                JOIN rooms r ON r.id = a.room_id
                JOIN students st ON st.id = a.student_id
                ORDER BY a.id ASC LIMIT 15
            """).fetchall()

        cards = tk.Frame(self.tab_dash, bg=BG)
        cards.pack(fill="x", pady=(0, 16))
        metrics = [
            ("TOTAL CLASSROOMS", r_cnt, BLUE),
            ("TOTAL SEAT CAPACITY", cap_sum, TEAL),
            ("REGISTERED STUDENTS", s_cnt, "#7c3aed"),
            ("ALLOCATED SEATS", a_cnt, "#d97706"),
        ]
        for label, val, col in metrics:
            c = tk.Frame(cards, bg=WHITE, padx=16, pady=14,
                         highlightbackground=BORDER, highlightthickness=1)
            c.pack(side="left", fill="both", expand=True, padx=(0, 10))
            tk.Label(c, text=label, bg=WHITE, fg=MUTED, font=("Segoe UI", 8, "bold")).pack(anchor="w")
            tk.Label(c, text=str(val), bg=WHITE, fg=col, font=("Segoe UI", 24, "bold")).pack(anchor="w", pady=(4, 0))

        box = tk.Frame(self.tab_dash, bg=WHITE, padx=14, pady=14,
                       highlightbackground=BORDER, highlightthickness=1)
        box.pack(fill="both", expand=True)
        tk.Label(box, text="Current Seating Allocation Preview", bg=WHITE, fg=NAVY,
                 font=("Segoe UI", 12, "bold")).pack(anchor="w", pady=(0, 8))
        tree = self.make_tree(box, [
            ("room", "Room", 90), ("roll", "Roll No", 110), ("name", "Student Name", 160),
            ("course", "Course", 160), ("row", "Row", 60), ("col", "Col", 60), ("pos", "Seat Position", 110)
        ], height=10)
        for row in recent:
            tree.insert("", "end", values=(
                row["room_name"], row["roll_no"], row["name"], row["course"],
                f"R{row['row_num']}", f"C{row['col_num']}", row["seat_pos"]
            ))

    def build_rooms(self):
        form = tk.Frame(self.tab_rooms, bg=WHITE, padx=16, pady=14,
                        highlightbackground=BORDER, highlightthickness=1)
        form.pack(fill="x", pady=(0, 12))

        self.rm_name = self.grid_entry(form, "Room Name (e.g. LT-103)", 0, 0)
        self.rm_bldg = self.grid_entry(form, "Building / Block", 0, 1)
        self.rm_rows = self.grid_entry(form, "Total Rows", 0, 2)
        self.rm_cols = self.grid_entry(form, "Total Columns", 0, 3)
        self.rm_cap = self.grid_entry(form, "Seats per Bench (1 or 2)", 0, 4)

        btns = tk.Frame(form, bg=WHITE)
        btns.grid(row=1, column=0, columnspan=5, sticky="w", pady=(10, 0))
        ttk.Button(btns, text="Add Classroom", style="Primary.TButton", command=self.add_room).pack(side="left", padx=(0, 8))
        ttk.Button(btns, text="Delete Selected", command=self.delete_room).pack(side="left")

        self.room_tree = self.make_tree(self.tab_rooms, [
            ("id", "ID", 50), ("name", "Room Name", 130), ("bldg", "Building", 180),
            ("rows", "Rows", 80), ("cols", "Columns", 80), ("cap", "Bench Cap", 90), ("total", "Total Seats", 110)
        ], height=11)
        self.room_tree.bind("<<TreeviewSelect>>", self.on_select_room)
        self.load_rooms()

    def grid_entry(self, parent, label, r, c):
        f = tk.Frame(parent, bg=WHITE)
        f.grid(row=r, column=c, sticky="ew", padx=(0, 12))
        tk.Label(f, text=label, bg=WHITE, fg=MUTED, font=("Segoe UI", 8, "bold")).pack(anchor="w")
        e = ttk.Entry(f)
        e.pack(fill="x", ipady=4, pady=(2, 0))
        parent.columnconfigure(c, weight=1)
        return e

    def load_rooms(self):
        for i in self.room_tree.get_children():
            self.room_tree.delete(i)
        with connect_db() as con:
            rows = con.execute("SELECT * FROM rooms ORDER BY room_name").fetchall()
        for r in rows:
            total = r["rows"] * r["cols"] * r["bench_capacity"]
            self.room_tree.insert("", "end", values=(
                r["id"], r["room_name"], r["building"], r["rows"], r["cols"], r["bench_capacity"], total
            ))

    def on_select_room(self, _evt=None):
        sel = self.room_tree.selection()
        self.selected_room_id = int(self.room_tree.item(sel[0], "values")[0]) if sel else None

    def add_room(self):
        name = self.rm_name.get().strip()
        bldg = self.rm_bldg.get().strip()
        try:
            rows = int(self.rm_rows.get().strip())
            cols = int(self.rm_cols.get().strip())
            cap = int(self.rm_cap.get().strip())
            if rows <= 0 or cols <= 0 or cap not in (1, 2):
                raise ValueError
        except ValueError:
            messagebox.showwarning("Invalid Input", "Rows and Columns must be > 0, and Bench Capacity must be 1 or 2.")
            return
        if not name or not bldg:
            messagebox.showwarning("Missing Fields", "Enter both Room Name and Building.")
            return
        try:
            with connect_db() as con:
                con.execute("INSERT INTO rooms(room_name, building, rows, cols, bench_capacity) VALUES(?,?,?,?,?)",
                            (name, bldg, rows, cols, cap))
            for e in (self.rm_name, self.rm_bldg, self.rm_rows, self.rm_cols, self.rm_cap):
                e.delete(0, "end")
            self.load_rooms()
            self.build_dashboard()
        except sqlite3.IntegrityError:
            messagebox.showerror("Duplicate Room", "A room with that name already exists.")

    def delete_room(self):
        if not self.selected_room_id:
            messagebox.showwarning("Select Room", "Select a classroom from the list first.")
            return
        with connect_db() as con:
            con.execute("DELETE FROM rooms WHERE id=?", (self.selected_room_id,))
        self.selected_room_id = None
        self.load_rooms()
        self.build_dashboard()

    def build_students(self):
        form = tk.Frame(self.tab_students, bg=WHITE, padx=16, pady=14,
                        highlightbackground=BORDER, highlightthickness=1)
        form.pack(fill="x", pady=(0, 12))

        self.st_roll = self.grid_entry(form, "Roll Number", 0, 0)
        self.st_name = self.grid_entry(form, "Student Full Name", 0, 1)
        self.st_course = self.grid_entry(form, "Subject / Course Code", 0, 2)
        self.st_sem = self.grid_entry(form, "Semester", 0, 3)

        btns = tk.Frame(form, bg=WHITE)
        btns.grid(row=1, column=0, columnspan=4, sticky="w", pady=(10, 0))
        ttk.Button(btns, text="Add Student", style="Primary.TButton", command=self.add_student).pack(side="left", padx=(0, 8))
        ttk.Button(btns, text="Import Students CSV", style="Accent.TButton", command=self.import_students_csv).pack(side="left", padx=(0, 8))
        ttk.Button(btns, text="Delete Selected", command=self.delete_student).pack(side="left")

        self.stu_tree = self.make_tree(self.tab_students, [
            ("id", "ID", 50), ("roll", "Roll Number", 130), ("name", "Full Name", 200),
            ("course", "Course / Subject", 190), ("sem", "Semester", 100)
        ], height=11)
        self.stu_tree.bind("<<TreeviewSelect>>", self.on_select_student)
        self.load_students()

    def load_students(self):
        for i in self.stu_tree.get_children():
            self.stu_tree.delete(i)
        with connect_db() as con:
            rows = con.execute("SELECT * FROM students ORDER BY roll_no").fetchall()
        for r in rows:
            self.stu_tree.insert("", "end", values=(r["id"], r["roll_no"], r["name"], r["course"], r["semester"]))

    def on_select_student(self, _evt=None):
        sel = self.stu_tree.selection()
        self.selected_student_id = int(self.stu_tree.item(sel[0], "values")[0]) if sel else None

    def add_student(self):
        vals = [self.st_roll.get().strip(), self.st_name.get().strip(),
                self.st_course.get().strip(), self.st_sem.get().strip()]
        if not all(vals):
            messagebox.showwarning("Missing Fields", "All student fields are required.")
            return
        try:
            with connect_db() as con:
                con.execute("INSERT INTO students(roll_no, name, course, semester) VALUES(?,?,?,?)", vals)
            for e in (self.st_roll, self.st_name, self.st_course, self.st_sem):
                e.delete(0, "end")
            self.load_students()
            self.build_dashboard()
        except sqlite3.IntegrityError:
            messagebox.showerror("Duplicate Roll No", "That roll number is already registered.")

    def import_students_csv(self):
        path = filedialog.askopenfilename(filetypes=[("CSV Files", "*.csv")])
        if not path:
            return
        added = 0
        with open(path, newline="", encoding="utf-8") as f, connect_db() as con:
            reader = csv.DictReader(f)
            for row in reader:
                try:
                    con.execute(
                        "INSERT INTO students(roll_no, name, course, semester) VALUES(?,?,?,?)",
                        (row["roll_no"].strip(), row["name"].strip(),
                         row["course"].strip(), row.get("semester", "Sem 3").strip())
                    )
                    added += 1
                except Exception:
                    continue
        messagebox.showinfo("CSV Import Complete", f"Successfully imported {added} new student records.")
        self.load_students()
        self.build_dashboard()

    def delete_student(self):
        if not self.selected_student_id:
            messagebox.showwarning("Select Student", "Select a student record first.")
            return
        with connect_db() as con:
            con.execute("DELETE FROM students WHERE id=?", (self.selected_student_id,))
        self.selected_student_id = None
        self.load_students()
        self.build_dashboard()

    def build_allocator(self):
        ctrl = tk.Frame(self.tab_alloc, bg=WHITE, padx=16, pady=14,
                        highlightbackground=BORDER, highlightthickness=1)
        ctrl.pack(fill="x", pady=(0, 12))

        tk.Label(ctrl, text="Allocation Mode:", bg=WHITE, fg=NAVY, font=("Segoe UI", 9, "bold")).pack(side="left", padx=(0, 6))
        self.mode_combo = ttk.Combobox(ctrl, state="readonly", width=28, values=[
            "Anti-Cheating (Subject Separated)",
            "Sequential (Roll No)",
            "Randomized Shuffle"
        ])
        self.mode_combo.current(0)
        self.mode_combo.pack(side="left", padx=(0, 14))

        tk.Label(ctrl, text="Exam Date:", bg=WHITE, fg=NAVY, font=("Segoe UI", 9, "bold")).pack(side="left", padx=(0, 6))
        self.date_entry = ttk.Entry(ctrl, width=14)
        self.date_entry.insert(0, date.today().isoformat())
        self.date_entry.pack(side="left", padx=(0, 14))

        ttk.Button(ctrl, text="Generate Seating Plan", style="Primary.TButton",
                   command=self.run_allocation).pack(side="left", padx=(0, 8))
        ttk.Button(ctrl, text="Export CSV Chart", style="Accent.TButton",
                   command=self.export_csv).pack(side="left")

        self.alloc_tree = self.make_tree(self.tab_alloc, [
            ("room", "Room", 100), ("row", "Row", 70), ("col", "Column", 70),
            ("seat", "Seat Position", 110), ("roll", "Roll No", 120),
            ("name", "Student Name", 180), ("course", "Course / Subject", 180)
        ], height=13)
        self.load_allocations()

    def run_allocation(self):
        mode = self.mode_combo.get()
        exam_dt = self.date_entry.get().strip() or date.today().isoformat()
        with connect_db() as con:
            rooms = con.execute("SELECT * FROM rooms ORDER BY room_name").fetchall()
            students = con.execute("SELECT * FROM students").fetchall()

            total_seats = sum(r["rows"] * r["cols"] * r["bench_capacity"] for r in rooms)
            if not students:
                messagebox.showwarning("No Students", "Please register students before generating a seating plan.")
                return
            if len(students) > total_seats:
                messagebox.showerror("Insufficient Capacity",
                                     f"Total students ({len(students)}) exceed available seats ({total_seats}).")
                return

            ordered_students = order_students_for_mode(students, mode)
            con.execute("DELETE FROM allocations")

            idx = 0
            for rm in rooms:
                for r in range(1, rm["rows"] + 1):
                    for c in range(1, rm["cols"] + 1):
                        for b in range(1, rm["bench_capacity"] + 1):
                            if idx >= len(ordered_students):
                                break
                            pos = "Single" if rm["bench_capacity"] == 1 else ("Left Seat" if b == 1 else "Right Seat")
                            st = ordered_students[idx]
                            con.execute("""
                                INSERT INTO allocations(room_id, student_id, row_num, col_num, seat_pos, mode, exam_date)
                                VALUES(?,?,?,?,?,?,?)
                            """, (rm["id"], st["id"], r, c, pos, mode, exam_dt))
                            idx += 1

        messagebox.showinfo("Allocation Complete", f"Successfully assigned seats for {idx} students using {mode}.")
        self.load_allocations()
        self.build_dashboard()

    def load_allocations(self):
        for i in self.alloc_tree.get_children():
            self.alloc_tree.delete(i)
        with connect_db() as con:
            rows = con.execute("""
                SELECT r.room_name, a.row_num, a.col_num, a.seat_pos, st.roll_no, st.name, st.course
                FROM allocations a
                JOIN rooms r ON r.id = a.room_id
                JOIN students st ON st.id = a.student_id
                ORDER BY r.room_name, a.row_num, a.col_num, a.seat_pos
            """).fetchall()
        for r in rows:
            self.alloc_tree.insert("", "end", values=(
                r["room_name"], f"Row {r['row_num']}", f"Col {r['col_num']}",
                r["seat_pos"], r["roll_no"], r["name"], r["course"]
            ))

    def export_csv(self):
        with connect_db() as con:
            rows = con.execute("""
                SELECT r.room_name, r.building, a.row_num, a.col_num, a.seat_pos,
                       st.roll_no, st.name, st.course, a.exam_date, a.mode
                FROM allocations a
                JOIN rooms r ON r.id = a.room_id
                JOIN students st ON st.id = a.student_id
                ORDER BY r.room_name, a.row_num, a.col_num
            """).fetchall()
        if not rows:
            messagebox.showwarning("No Data", "Generate a seating plan before exporting.")
            return
        path = filedialog.asksaveasfilename(defaultextension=".csv",
                                            initialfile="classroom_seating_plan.csv",
                                            filetypes=[("CSV Files", "*.csv")])
        if not path:
            return
        with open(path, "w", newline="", encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerow(["Room", "Building", "Row", "Column", "Seat Position",
                             "Roll Number", "Student Name", "Course", "Exam Date", "Allocation Mode"])
            for r in rows:
                writer.writerow(list(r))
        messagebox.showinfo("Export Successful", f"Seating chart saved to:\n{path}")


if __name__ == "__main__":
    init_db()
    app = SeatPlannerApp()
    app.mainloop()
