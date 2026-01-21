# Detección de Distracciones al Conducir un Vehículo
**Contributors:** Carlos Eduardo Serrano Castillo, Alexis Coronado Ortiz, Claudio Lara Ávila, Juan Alberto Fernández Rivera

## Introducción

La distracción del conductor es una de las causas principales de accidentes de tráfico a nivel mundial. Actividades como usar el teléfono, ajustar la radio o comer mientras se conduce desvían la atención de la carretera.

Este proyecto tiene como objetivo desarrollar una aplicación innovadora diseñada para identificar las distracciones del conductor y proporcionar alertas en tiempo real, mejorando así la seguridad vial y reduciendo el riesgo de accidentes.

## Environment Setup

To set up the development environment, create a virtual environment:

```sh
python3 -m venv env
```

Activate the virtual environment:

```sh
# Linux
source env/bin/activate
# Windows
env/Scripts/activate
```

## Installing Dependencies

Upgrade pip and install the required dependencies:

```sh
pip install --upgrade pip
pip install -r requirements.txt
```

If issues arise with `requirements.txt`, manually install dependencies:

```sh
pip install flask flask-sock opencv-python ultralytics
```

## Running the Flask Application

To start the Flask demo application, execute:

```sh
flask --app app/distracted-driving.py run
```
