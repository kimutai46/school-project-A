# school-project-A
smart attendance system
from flask import Flask, render_template, request, redirect, url_for, session, flash, jsonify, send_file
import sqlite3, csv, io, os
from datetime import datetime, date
from functools import wraps
from reportlab.lib.pagesizes import A4
from reportlab.lib import colors
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.platypus import SimpleDocTemplate, Table, TableStyle, Paragraph, Spacer
from reportlab.lib.units import inch

app = Flask(__name__)
app.secret_key = 'smart_attendance_secret_2024'
DB = 'attendance.db'

# ── DB INIT ──────────────────────────────────────────────────────────────────
def get_db():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    return conn

def init_db():
    with get_db() as db:
        db.executescript('''
            CREATE TABLE IF NOT EXISTS users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                username TEXT UNIQUE NOT NULL,
                password TEXT NOT NULL,
                role TEXT NOT NULL CHECK(role IN ('admin','lecturer')),
                full_name TEXT NOT NULL,
                email TEXT
            );
            CREATE TABLE IF NOT EXISTS students (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                student_id TEXT UNIQUE NOT NULL,
                full_name TEXT NOT NULL,
                email TEXT,
                parent_name TEXT,
                parent_email TEXT,
                parent_phone TEXT,
                created_at TEXT DEFAULT CURRENT_TIMESTAMP
            );
            CREATE TABLE IF NOT EXISTS courses (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                course_code TEXT UNIQUE NOT NULL,
                course_name TEXT NOT NULL,
                lecturer_id INTEGER,
                FOREIGN KEY(lecturer_id) REFERENCES users(id)
            );
            CREATE TABLE IF NOT EXISTS classes (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                course_id INTEGER NOT NULL,
                class_date TEXT NOT NULL,
                start_time TEXT,
                end_time TEXT,
                room TEXT,
                created_by INTEGER,
                FOREIGN KEY(course_id) REFERENCES courses(id),
                FOREIGN KEY(created_by) REFERENCES users(id)
            );
            CREATE TABLE IF NOT EXISTS enrollments (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                student_id INTEGER NOT NULL,
                course_id INTEGER NOT NULL,
                UNIQUE(student_id, course_id),
                FOREIGN KEY(student_id) REFERENCES students(id),
                FOREIGN KEY(course_id) REFERENCES courses(id)
            );
            CREATE TABLE IF NOT EXISTS attendance (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                class_id INTEGER NOT NULL,
                student_id INTEGER NOT NULL,
                status TEXT NOT NULL CHECK(status IN ('present','absent','late')),
                marked_at TEXT DEFAULT CURRENT_TIMESTAMP,
                note TEXT,
                UNIQUE(class_id, student_id),
                FOREIGN KEY(class_id) REFERENCES classes(id),
                FOREIGN KEY(student_id) REFERENCES students(id)
            );
            CREATE TABLE IF NOT EXISTS notifications (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                student_id INTEGER NOT NULL,
                class_id INTEGER NOT NULL,
                message TEXT NOT NULL,
                sent_at TEXT DEFAULT CURRENT_TIMESTAMP,
                FOREIGN KEY(student_id) REFERENCES students(id),
                FOREIGN KEY(class_id) REFERENCES classes(id)
            );
        ''')
        # Seed default admin
        existing = db.execute("SELECT id FROM users WHERE username='admin'").fetchone()
        if not existing:
            db.execute("INSERT INTO users(username,password,role,full_name,email) VALUES(?,?,?,?,?)",
                       ('admin','admin123','admin','System Administrator','admin@school.ac'))
            db.execute("INSERT INTO users(username,password,role,full_name,email) VALUES(?,?,?,?,?)",
                       ('lecturer1','pass123','lecturer','Dr. Jane Mwangi','jane@school.ac'))
        db.commit()

# ── AUTH ─────────────────────────────────────────────────────────────────────
def login_required(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        if 'user_id' not in session:
            return redirect(url_for('login'))
        return f(*args, **kwargs)
    return decorated

def admin_required(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        if session.get('role') != 'admin':
            flash('Admin access required.', 'error')
            return redirect(url_for('dashboard'))
        return f(*args, **kwargs)
    return decorated

# ── ROUTES ───────────────────────────────────────────────────────────────────
@app.route('/')
def index():
    return redirect(url_for('login'))

@app.route('/login', methods=['GET','POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        db = get_db()
        user = db.execute("SELECT * FROM users WHERE username=? AND password=?", (username, password)).fetchone()
        if user:
            session['user_id'] = user['id']
            session['username'] = user['username']
            session['role'] = user['role']
            session['full_name'] = user['full_name']
            return redirect(url_for('dashboard'))
        flash('Invalid credentials.', 'error')
    return render_template('login.html')

@app.route('/logout')
def logout():
    session.clear()
    return redirect(url_for('login'))

@app.route('/dashboard')
@login_required
def dashboard():
    db = get_db()
    stats = {
        'students': db.execute("SELECT COUNT(*) as c FROM students").fetchone()['c'],
        'courses':  db.execute("SELECT COUNT(*) as c FROM courses").fetchone()['c'],
        'classes':  db.execute("SELECT COUNT(*) as c FROM classes").fetchone()['c'],
        'today_classes': db.execute("SELECT COUNT(*) as c FROM classes WHERE class_date=?", (date.today().isoformat(),)).fetchone()['c'],
    }
    recent_classes = db.execute('''
        SELECT cl.id, cl.class_date, cl.start_time, cl.room,
               co.course_name, co.course_code,
               (SELECT COUNT(*) FROM attendance a WHERE a.class_id=cl.id AND a.status='present') as present_count,
               (SELECT COUNT(*) FROM enrollments e WHERE e.course_id=co.id) as total_students
        FROM classes cl JOIN courses co ON cl.course_id=co.id
        ORDER BY cl.class_date DESC, cl.start_time DESC LIMIT 5
    ''').fetchall()
    return render_template('dashboard.html', stats=stats, recent_classes=recent_classes)

# ── STUDENTS ─────────────────────────────────────────────────────────────────
@app.route('/students')
@login_required
def students():
    db = get_db()
    all_students = db.execute("SELECT * FROM students ORDER BY full_name").fetchall()
    return render_template('students.html', students=all_students)

@app.route('/students/add', methods=['GET','POST'])
@login_required
@admin_required
def add_student():
    if request.method == 'POST':
        db = get_db()
        try:
            db.execute('''INSERT INTO students(student_id,full_name,email,parent_name,parent_email,parent_phone)
                          VALUES(?,?,?,?,?,?)''',
                       (request.form['student_id'], request.form['full_name'],
                        request.form.get('email',''), request.form.get('parent_name',''),
                        request.form.get('parent_email',''), request.form.get('parent_phone','')))
            db.commit()
            flash('Student registered successfully.', 'success')
            return redirect(url_for('students'))
        except sqlite3.IntegrityError:
            flash('Student ID already exists.', 'error')
    return render_template('add_student.html')

@app.route('/students/edit/<int:sid>', methods=['GET','POST'])
@login_required
@admin_required
def edit_student(sid):
    db = get_db()
    student = db.execute("SELECT * FROM students WHERE id=?", (sid,)).fetchone()
    if not student:
        flash('Student not found.', 'error')
        return redirect(url_for('students'))
    if request.method == 'POST':
        db.execute('''UPDATE students SET full_name=?,email=?,parent_name=?,parent_email=?,parent_phone=?
                      WHERE id=?''',
                   (request.form['full_name'], request.form.get('email',''),
                    request.form.get('parent_name',''), request.form.get('parent_email',''),
                    request.form.get('parent_phone',''), sid))
        db.commit()
        flash('Student updated.', 'success')
        return redirect(url_for('students'))
    return render_template('edit_student.html', student=student)

@app.route('/students/delete/<int:sid>', methods=['POST'])
@login_required
@admin_required
def delete_student(sid):
    db = get_db()
    db.execute("DELETE FROM students WHERE id=?", (sid,))
    db.commit()
    flash('Student deleted.', 'success')
    return redirect(url_for('students'))

@app.route('/students/import', methods=['GET','POST'])
@login_required
@admin_required
def import_students():
    if request.method == 'POST':
        file = request.files.get('csv_file')
        if not file:
            flash('No file selected.', 'error')
            return redirect(url_for('import_students'))
        stream = io.StringIO(file.stream.read().decode('utf-8'))
        reader = csv.DictReader(stream)
        db = get_db()
        count = 0
        for row in reader:
            try:
                db.execute('''INSERT OR IGNORE INTO students(student_id,full_name,email,parent_name,parent_email,parent_phone)
                              VALUES(?,?,?,?,?,?)''',
                           (row.get('student_id',''), row.get('full_name',''),
                            row.get('email',''), row.get('parent_name',''),
                            row.get('parent_email',''), row.get('parent_phone','')))
                count += 1
            except: pass
        db.commit()
        flash(f'{count} students imported.', 'success')
        return redirect(url_for('students'))
    return render_template('import_students.html')

# ── COURSES ──────────────────────────────────────────────────────────────────
@app.route('/courses')
@login_required
def courses():
    db = get_db()
    all_courses = db.execute('''
        SELECT c.*, u.full_name as lecturer_name,
               (SELECT COUNT(*) FROM enrollments e WHERE e.course_id=c.id) as enrolled
        FROM courses c LEFT JOIN users u ON c.lecturer_id=u.id
        ORDER BY c.course_code
    ''').fetchall()
    return render_template('courses.html', courses=all_courses)

@app.route('/courses/add', methods=['GET','POST'])
@login_required
@admin_required
def add_course():
    db = get_db()
    lecturers = db.execute("SELECT id, full_name FROM users WHERE role='lecturer'").fetchall()
    if request.method == 'POST':
        try:
            db.execute("INSERT INTO courses(course_code,course_name,lecturer_id) VALUES(?,?,?)",
                       (request.form['course_code'], request.form['course_name'],
                        request.form.get('lecturer_id') or None))
            db.commit()
            flash('Course added.', 'success')
            return redirect(url_for('courses'))
        except sqlite3.IntegrityError:
            flash('Course code already exists.', 'error')
    return render_template('add_course.html', lecturers=lecturers)

@app.route('/courses/<int:cid>/enroll', methods=['GET','POST'])
@login_required
@admin_required
def enroll_students(cid):
    db = get_db()
    course = db.execute("SELECT * FROM courses WHERE id=?", (cid,)).fetchone()
    enrolled_ids = [r['student_id'] for r in db.execute("SELECT student_id FROM enrollments WHERE course_id=?", (cid,)).fetchall()]
    all_students = db.execute("SELECT * FROM students ORDER BY full_name").fetchall()
    if request.method == 'POST':
        selected = request.form.getlist('student_ids')
        db.execute("DELETE FROM enrollments WHERE course_id=?", (cid,))
        for sid in selected:
            db.execute("INSERT OR IGNORE INTO enrollments(student_id,course_id) VALUES(?,?)", (sid, cid))
        db.commit()
        flash('Enrollment updated.', 'success')
        return redirect(url_for('courses'))
    return render_template('enroll_students.html', course=course, all_students=all_students, enrolled_ids=enrolled_ids)

# ── CLASSES ──────────────────────────────────────────────────────────────────
@app.route('/classes')
@login_required
def classes():
    db = get_db()
    if session['role'] == 'admin':
        all_classes = db.execute('''
            SELECT cl.*, co.course_name, co.course_code, u.full_name as lecturer_name
            FROM classes cl JOIN courses co ON cl.course_id=co.id
            LEFT JOIN users u ON co.lecturer_id=u.id
            ORDER BY cl.class_date DESC, cl.start_time DESC
        ''').fetchall()
    else:
        all_classes = db.execute('''
            SELECT cl.*, co.course_name, co.course_code, u.full_name as lecturer_name
            FROM classes cl JOIN courses co ON cl.course_id=co.id
            LEFT JOIN users u ON co.lecturer_id=u.id
            WHERE co.lecturer_id=?
            ORDER BY cl.class_date DESC, cl.start_time DESC
        ''', (session['user_id'],)).fetchall()
    return render_template('classes.html', classes=all_classes)

@app.route('/classes/add', methods=['GET','POST'])
@login_required
def add_class():
    db = get_db()
    if session['role'] == 'admin':
        available_courses = db.execute("SELECT * FROM courses ORDER BY course_code").fetchall()
    else:
        available_courses = db.execute("SELECT * FROM courses WHERE lecturer_id=? ORDER BY course_code", (session['user_id'],)).fetchall()
    if request.method == 'POST':
        db.execute('''INSERT INTO classes(course_id,class_date,start_time,end_time,room,created_by)
                      VALUES(?,?,?,?,?,?)''',
                   (request.form['course_id'], request.form['class_date'],
                    request.form.get('start_time',''), request.form.get('end_time',''),
                    request.form.get('room',''), session['user_id']))
        db.commit()
        flash('Class session added.', 'success')
        return redirect(url_for('classes'))
    return render_template('add_class.html', courses=available_courses)

# ── ATTENDANCE ────────────────────────────────────────────────────────────────
@app.route('/attendance/<int:class_id>', methods=['GET','POST'])
@login_required
def mark_attendance(class_id):
    db = get_db()
    cls = db.execute('''SELECT cl.*, co.course_name, co.course_code
                        FROM classes cl JOIN courses co ON cl.course_id=co.id
                        WHERE cl.id=?''', (class_id,)).fetchone()
    if not cls:
        flash('Class not found.', 'error')
        return redirect(url_for('classes'))
    students = db.execute('''
        SELECT s.*, COALESCE(a.status,'absent') as att_status, a.note
        FROM enrollments e
        JOIN students s ON e.student_id=s.id
        LEFT JOIN attendance a ON a.student_id=s.id AND a.class_id=?
        WHERE e.course_id=?
        ORDER BY s.full_name
    ''', (class_id, cls['course_id'])).fetchall()
    if request.method == 'POST':
        for s in students:
            status = request.form.get(f'status_{s["id"]}', 'absent')
            note = request.form.get(f'note_{s["id"]}', '')
            db.execute('''INSERT INTO attendance(class_id,student_id,status,note,marked_at)
                          VALUES(?,?,?,?,?)
                          ON CONFLICT(class_id,student_id) DO UPDATE SET status=excluded.status, note=excluded.note, marked_at=excluded.marked_at''',
                       (class_id, s['id'], status, note, datetime.now().isoformat()))
            # Notification for absent students
            if status == 'absent':
                msg = f"Dear {s['parent_name'] or 'Parent'}, your child {s['full_name']} was ABSENT from {cls['course_name']} on {cls['class_date']} at {cls['start_time']}."
                db.execute("INSERT OR IGNORE INTO notifications(student_id,class_id,message) VALUES(?,?,?)",
                           (s['id'], class_id, msg))
        db.commit()
        flash('Attendance saved successfully.', 'success')
        return redirect(url_for('classes'))
    return render_template('mark_attendance.html', cls=cls, students=students)

@app.route('/attendance/history')
@login_required
def attendance_history():
    db = get_db()
    records = db.execute('''
        SELECT a.*, s.full_name as student_name, s.student_id as reg_no,
               co.course_name, co.course_code, cl.class_date, cl.start_time
        FROM attendance a
        JOIN students s ON a.student_id=s.id
        JOIN classes cl ON a.class_id=cl.id
        JOIN courses co ON cl.course_id=co.id
        ORDER BY cl.class_date DESC, cl.start_time DESC LIMIT 200
    ''').fetchall()
    return render_template('attendance_history.html', records=records)

# ── REPORTS ───────────────────────────────────────────────────────────────────
@app.route('/reports')
@login_required
def reports():
    db = get_db()
    courses_list = db.execute("SELECT * FROM courses ORDER BY course_code").fetchall()
    return render_template('reports.html', courses=courses_list)

@app.route('/reports/export/csv/<int:course_id>')
@login_required
def export_csv(course_id):
    db = get_db()
    course = db.execute("SELECT * FROM courses WHERE id=?", (course_id,)).fetchone()
    records = db.execute('''
        SELECT s.student_id as reg_no, s.full_name, cl.class_date, cl.start_time,
               co.course_code, co.course_name, a.status, a.note
        FROM attendance a
        JOIN students s ON a.student_id=s.id
        JOIN classes cl ON a.class_id=cl.id
        JOIN courses co ON cl.course_id=co.id
        WHERE co.id=?
        ORDER BY cl.class_date, s.full_name
    ''', (course_id,)).fetchall()
    output = io.StringIO()
    writer = csv.writer(output)
    writer.writerow(['Reg No','Full Name','Date','Time','Course Code','Course Name','Status','Note'])
    for r in records:
        writer.writerow([r['reg_no'], r['full_name'], r['class_date'], r['start_time'],
                         r['course_code'], r['course_name'], r['status'], r['note']])
    output.seek(0)
    return send_file(io.BytesIO(output.getvalue().encode()), mimetype='text/csv',
                     as_attachment=True, download_name=f'attendance_{course["course_code"]}.csv')

@app.route('/reports/export/pdf/<int:course_id>')
@login_required
def export_pdf(course_id):
    db = get_db()
    course = db.execute("SELECT * FROM courses WHERE id=?", (course_id,)).fetchone()
    records = db.execute('''
        SELECT s.student_id as reg_no, s.full_name, cl.class_date, cl.start_time, a.status
        FROM attendance a
        JOIN students s ON a.student_id=s.id
        JOIN classes cl ON a.class_id=cl.id
        JOIN courses co ON cl.course_id=co.id
        WHERE co.id=?
        ORDER BY cl.class_date, s.full_name
    ''', (course_id,)).fetchall()
    buf = io.BytesIO()
    doc = SimpleDocTemplate(buf, pagesize=A4, topMargin=0.5*inch)
    styles = getSampleStyleSheet()
    elements = []
    elements.append(Paragraph('Smart Attendance System', ParagraphStyle('title', fontSize=18, spaceAfter=4, textColor=colors.HexColor('#1a3c5e'), fontName='Helvetica-Bold')))
    elements.append(Paragraph(f'Attendance Report — {course["course_name"]} ({course["course_code"]})', styles['Normal']))
    elements.append(Paragraph(f'Generated: {datetime.now().strftime("%Y-%m-%d %H:%M")}', styles['Normal']))
    elements.append(Spacer(1, 0.2*inch))
    data = [['Reg No', 'Full Name', 'Date', 'Time', 'Status']]
    for r in records:
        status_color = colors.green if r['status']=='present' else (colors.orange if r['status']=='late' else colors.red)
        data.append([r['reg_no'], r['full_name'], r['class_date'], r['start_time'] or '-', r['status'].upper()])
    t = Table(data, colWidths=[1.1*inch, 2.2*inch, 1.1*inch, 0.9*inch, 1*inch])
    t.setStyle(TableStyle([
        ('BACKGROUND',(0,0),(-1,0),colors.HexColor('#1a3c5e')),
        ('TEXTCOLOR',(0,0),(-1,0),colors.white),
        ('FONTNAME',(0,0),(-1,0),'Helvetica-Bold'),
        ('FONTSIZE',(0,0),(-1,-1),9),
        ('ROWBACKGROUNDS',(0,1),(-1,-1),[colors.white, colors.HexColor('#f0f4f8')]),
        ('GRID',(0,0),(-1,-1),0.5,colors.HexColor('#cbd5e0')),
        ('ALIGN',(0,0),(-1,-1),'CENTER'),
        ('VALIGN',(0,0),(-1,-1),'MIDDLE'),
        ('TOPPADDING',(0,0),(-1,-1),4),
        ('BOTTOMPADDING',(0,0),(-1,-1),4),
    ]))
    elements.append(t)
    doc.build(elements)
    buf.seek(0)
    return send_file(buf, mimetype='application/pdf', as_attachment=True,
                     download_name=f'attendance_{course["course_code"]}.pdf')

# ── NOTIFICATIONS ─────────────────────────────────────────────────────────────
@app.route('/notifications')
@login_required
def notifications():
    db = get_db()
    notes = db.execute('''
        SELECT n.*, s.full_name as student_name, co.course_name, cl.class_date
        FROM notifications n
        JOIN students s ON n.student_id=s.id
        JOIN classes cl ON n.class_id=cl.id
        JOIN courses co ON cl.course_id=co.id
        ORDER BY n.sent_at DESC LIMIT 100
    ''').fetchall()
    return render_template('notifications.html', notifications=notes)

# ── USERS ─────────────────────────────────────────────────────────────────────
@app.route('/users')
@login_required
@admin_required
def users():
    db = get_db()
    all_users = db.execute("SELECT id, username, role, full_name, email FROM users ORDER BY role, full_name").fetchall()
    return render_template('users.html', users=all_users)

@app.route('/users/add', methods=['GET','POST'])
@login_required
@admin_required
def add_user():
    if request.method == 'POST':
        db = get_db()
        try:
            db.execute("INSERT INTO users(username,password,role,full_name,email) VALUES(?,?,?,?,?)",
                       (request.form['username'], request.form['password'],
                        request.form['role'], request.form['full_name'], request.form.get('email','')))
            db.commit()
            flash('User created.', 'success')
            return redirect(url_for('users'))
        except sqlite3.IntegrityError:
            flash('Username already exists.', 'error')
    return render_template('add_user.html')

@app.context_processor
def inject_globals():
    return {'now': datetime.now(), 'today': date.today().isoformat()}

if __name__ == '__main__':
    init_db()
    app.run(debug=True)
