# Patient Portal Full Project

## Features

- Login and sign up
- Admin and client roles
- Admin can view all client appointments
- Admin can mark appointments as done
- Admin inputs test result and explanation
- Client can create appointments
- Client can only cancel pending appointments
- Appointment schedule includes Morning and Afternoon
- Medical records appear only after admin completion
- Smart search for medical records
- Floating upper-center popup messages
- Improved UI
- Includes Vercel configuration

## Run Locally

```bash
pip install -r requirements.txt
python data/init_db.py
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## Admin Account

```text
username: admin
password: Admin123!
```

## Important

If you already have an old database, delete it before running:

```bash
rm data/database.db
python data/init_db.py
```

On Windows PowerShell:

```powershell
Remove-Item data/database.db
python data/init_db.py
```
