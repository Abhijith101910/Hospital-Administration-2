# City Hospital - Hospital Administration Website

A Django web application where patients can browse departments and doctors, create an account and book appointments online, and where hospital staff review and approve those bookings from an admin panel.

---

## 1. Features

**For patients**
- Browse the home page, about page, departments and doctors
- Search doctors by name or speciality, and filter by department
- Register, log in and log out
- Book an appointment by choosing a doctor, a date and a time slot
- See which time slots are already taken before booking
- View upcoming and past appointments and cancel an upcoming one
- Send a message through the contact form

**For the hospital (admin)**
- Add, edit, hide or delete doctors and departments, including doctor photos
- See every appointment with patient, doctor, date, time, reason and status
- Approve (Confirm), Complete or Cancel appointments
- Read messages sent through the contact form

**Built-in checks**
- Booking requires a login
- Past dates, days the doctor does not work, and already booked slots are rejected
- A patient can only cancel their own appointments

---

## 2. Technology

| Part | Technology |
|---|---|
| Backend | Python, Django |
| Database | SQLite (a file called `db.sqlite3`, created automatically) |
| Frontend | HTML templates, Bootstrap 5, Font Awesome, Google Fonts, custom CSS and JavaScript |
| Images | Pillow (needed by Django for uploaded doctor photos) |

---

## 3. Requirements

- Python 3.10 or newer (check with `python --version`)
- An internet connection (the design libraries load from the internet, and `pip` needs it for the first install)
- VS Code or any code editor (optional)

---

## 4. How to run it (Windows, step by step)

1. **Extract the zip.** Right-click `city_hospital_website.zip` and choose **Extract All**.
2. **Open the project folder in VS Code.** Open the extracted folder, then open the folder named `python_project`. It must contain `manage.py`, `home`, `templates` and `static`.
3. **Open a terminal.** In VS Code press `Ctrl + backtick` (the key above Tab).
4. **Make sure you are in the right folder.** Type `dir`. If you do not see `manage.py` in the list, move into the project folder:
   ```
   cd python_project
   ```
5. **Install the requirements:**
   ```
   pip install -r requirements.txt
   ```
6. **Create the database:**
   ```
   python manage.py migrate
   ```
7. **Add sample departments and doctors** (optional but recommended):
   ```
   python manage.py seed_data
   ```
8. **Create your admin account:**
   ```
   python manage.py createsuperuser
   ```
   It asks for a username, an email (you can press Enter to skip) and a password. The password stays invisible while you type. This is normal.
9. **Start the website:**
   ```
   python manage.py runserver
   ```
10. **Open your browser:**
    - Website: http://127.0.0.1:8000/
    - Admin panel: http://127.0.0.1:8000/admin/

To stop the server, click in the terminal and press `Ctrl + C`.

Shortcut: on Windows you can double-click `setup_and_run.bat` to do steps 5, 6, 7 and 9 automatically. You still need step 8 once.

**Next time you want to run it,** you only need to open the terminal in the project folder and run `python manage.py runserver`.

---

## 5. Two kinds of accounts

| Account | How you get it | What it can do |
|---|---|---|
| **Patient** | Click **Register** on the website | Book and cancel their own appointments |
| **Admin** | `python manage.py createsuperuser` | Everything in the admin panel |

The website and the admin panel share one login in the same browser. To test as a patient and as admin at the same time, use a normal window for one and an incognito window for the other.

---

## 6. How an appointment works

1. A patient registers, logs in and opens **Book Appointment**.
2. They choose a doctor, a date and a free time slot, then click **Confirm booking**.
3. The booking is saved with the status **Pending**.
4. The admin opens the admin panel, finds the booking and changes it to **Confirmed**.
5. The patient sees the new status under **My appointments**.
6. After the visit, the admin can mark it **Completed**.

### How the admin approves a booking

1. Go to http://127.0.0.1:8000/admin/ and log in as the admin.
2. Click **Appointments** (in the **HOME** section). Do not click **Add**.
3. Click the patient's name in the booking's row to open it.
4. Change **Status** from **Pending** to **Confirmed**.
5. Click **Save**.

To change several bookings at once, tick their boxes, choose an option such as **Mark selected appointments as Confirmed** in the **Action** dropdown above the list, and click **Go**. The Action bar appears only after you tick at least one row.

To refuse a booking, set its status to **Cancelled**. This also frees the time slot for other patients.

> The website does not send emails or SMS messages. Patients see status changes when they log in.

---

## 7. Everyday admin tasks

| Task | Where |
|---|---|
| Change a doctor's name, photo, fee or days | Admin -> **Doctors** -> click the doctor -> **Save** |
| Add a new doctor | Admin -> **Doctors** -> **Add** |
| Hide a doctor without deleting | Untick **Accepting patients** on the doctor |
| Add or edit a department | Admin -> **Departments** |
| Read contact messages | Admin -> **Contact messages** |
| See registered patients | Admin -> **Users** and **Patient profiles** |

Doctor available days are written as short names separated by commas, for example `Mon,Wed,Fri`. Time slots are 30 minutes long from 9:00 AM to 5:00 PM, with a lunch break from 1:00 to 2:00 PM.

> Do not run `python manage.py seed_data` again after renaming the sample doctors. It looks doctors up by name, so it would add the original sample doctors back.

---

## 8. Changing the hospital details

| What | File |
|---|---|
| Hospital name, phone, address, email, opening hours | `templates/base.html` (top bar and footer) and `templates/contact.html` |
| Home page text and carousel images | `templates/index.html` and the images in `static/images/` |
| Colours (navy, gold, ivory) | The first lines of `static/css/style.css` |
| Time slots and lunch break | `home/models.py` (function `_build_slots`) |
| How far ahead patients can book (60 days) | `home/forms.py` |

The doctor names, photos, phone number and address that come with the project are sample placeholders. Replace them with your real details.

---

## 9. Project structure

```
python_project/
|-- manage.py                  Command-line tool for the project
|-- requirements.txt           Python packages needed
|-- setup_and_run.bat / .sh    One-click setup scripts
|-- python_project/            Project settings and main URL routes
|   |-- settings.py
|   `-- urls.py
|-- home/                      The main app
|   |-- models.py              Departments, Doctors, Appointment, PatientProfile, ContactMessage
|   |-- views.py               Page logic
|   |-- urls.py                Page addresses
|   |-- forms.py               Register, booking and contact forms with validation
|   |-- admin.py               Admin panel setup
|   |-- tests.py               Automated tests
|   |-- migrations/            Database structure
|   `-- management/commands/seed_data.py   Sample data loader
|-- templates/                 HTML pages (base.html is the shared layout)
|   `-- partials/              Reusable pieces (doctor card, appointment card)
|-- static/                    CSS, JavaScript and site images
`-- media/doctors/             Doctor photos
```

---

## 10. Pages and addresses

| Address | Page |
|---|---|
| `/` | Home |
| `/about/` | About |
| `/departments/` | Departments |
| `/doctors/` | Doctors (search and filter) |
| `/booking/` | Book an appointment (login required) |
| `/my-appointments/` | Patient's appointments (login required) |
| `/contact/` | Contact form |
| `/register/`, `/login/`, `/logout/` | Patient accounts |
| `/admin/` | Admin panel |

---

## 11. Testing

The project includes automated tests for the pages, registration, booking, double-booking protection, cancelling and search. Run them with:

```
python manage.py test
```

---

## 12. Troubleshooting

| Problem | Fix |
|---|---|
| `can't open file ... manage.py: No such file` | You are in the wrong folder. Run `cd python_project`, then `dir` and check that `manage.py` is listed. |
| `python` is not recognised | Try `py` instead, for example `py manage.py runserver`. If that also fails, reinstall Python and tick **Add Python to PATH**. |
| The site looks plain with no styling or icons | You are offline. The design libraries load from the internet. |
| Doctor photos do not show | Make sure the `media` folder is still inside the project, next to `manage.py`. |
| `That port is already in use` | Another server is running. Close it, or start on another port: `python manage.py runserver 8001`. |
| I do not see the **Go** button in the admin | Tick a booking's box first. Or open the booking and change **Status** there instead. |
| I forgot the admin password | Run `python manage.py changepassword your_username`. |
| A new patient booking is missing in the admin | Open **Appointments** (not **Add**), and clear any filters on the right. |

---

## 13. Before using it for real patients

This project is a learning and demonstration project. Before putting it on a real server you should at least:
- Change `SECRET_KEY` and set `DEBUG = False` in `python_project/settings.py`
- Set `ALLOWED_HOSTS` to your domain
- Use a stronger database and proper email settings
- Keep a backup of `db.sqlite3` and the `media` folder
- Remember that medical data is sensitive, so follow the privacy laws that apply to you

---

## 14. Credits

Built as a college project in Django. The carousel images were supplied with the project. Icons are from Font Awesome, fonts from Google Fonts, and layout from Bootstrap.
