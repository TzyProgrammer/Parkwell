# Parkwell

A parking system that shows which spots are free, and lets drivers reserve one online.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagram-dark.svg">
  <img src="docs/diagram-light.svg" width="100%" alt="Sensors above four parking spots send distances to a web app through a small computer, and the app controls the buzzers.">
</picture>

An ultrasonic sensor at each of the four spots measures how far away the nearest object is. A Raspberry Pi sends every reading over MQTT to a Django app. A spot counts as occupied when something is closer than 100 cm.

The way back works the same. When a car stays right in front of a sensor, a buzzer goes on. An admin can silence it or close the spot on the website, and the Raspberry Pi follows.

![The admin page with four spots: occupied, available, reserved, and disabled](docs/monitoring.png)

![The home page, where a driver starts a reservation](docs/home.png)

## Run the website

You need [Python](https://www.python.org/downloads/) 3.10 or newer. These are the commands for PowerShell:

```powershell
git clone https://github.com/TzyProgrammer/Parkwell.git
cd Parkwell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Open `.env` and fill in the two empty values. The first is a secret key, and this command makes one:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(50))"
```

The second is the password for the admin pages. Then prepare the database and start the website:

```powershell
python manage.py migrate
python manage.py loaddata spots
python manage.py runserver
```

The website is at `http://127.0.0.1:8000`, and the admin pages are at `http://127.0.0.1:8000/adminlogin/`.

## Connect the sensors

1. Run an MQTT broker, such as [Mosquitto](https://mosquitto.org), on the computer with the website. It uses port 1883.
2. Put the IP address of that computer in `main/raspi_backup/kalibrasi.py` and `main/views.py`.
3. On that computer, start the receiver: `python -m main.raspi_backup.mqtt_sub`
4. On the Raspberry Pi, start the sensors: `python kalibrasi.py`

The GPIO pins of the sensors and buzzers are at the top of `kalibrasi.py`. How to calibrate them is in `catatan.txt`, in Indonesian.

## Team

Parkwell was made by project team IF-18 at Politeknik Negeri Batam:

- Tzy Programmer
- Ardian Zahran
- Muhammad Haziq Afif Hidayat
- Arwindo

This repository starts from a clean copy. The original history is private, because it held test data.
