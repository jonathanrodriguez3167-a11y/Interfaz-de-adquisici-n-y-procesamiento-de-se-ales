# Interfaz-de-adquisici-n-y-procesamiento-de-se-ales
import serial
import time

# Configuración del puerto (Ajusta 'COM3' según tu PC o '/dev/ttyUSB0' en Linux)
arduino_port = "COM3" 
baud_rate = 9600

try:
    ser = serial.Serial(arduino_port, baud_rate, timeout=1)
    time.sleep(2) # Espera a que el Arduino se reinicie
    print(f"Conectado a {arduino_port}")

    while True:
        if ser.in_waiting > 0:
            # Leer línea, decodificar de bytes a string y limpiar espacios
            line = ser.readline().decode('utf-8').strip()
            
            if line:
                datos = line.split(",") # Separar por la coma
                pot = datos[0]
                temp = datos[1]
                
                print(f"DAQ Log -> Potenciómetro: {pot} | Temperatura: {temp} °C")
                
except KeyboardInterrupt:
    print("\nAdquisición de datos detenida por el usuario.")
finally:
    ser.close()
    
