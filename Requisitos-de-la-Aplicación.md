### Permisos
- 🌐 **Internet:** La aplicación requiere permisos para acceder a Internet (`android.permission.INTERNET`).
- 📷 **Cámara:** La aplicación utiliza la cámara del dispositivo. Requiere el permiso de cámara (`android.permission.CAMERA`).
- 💾 **Almacenamiento Externo:** La aplicación requiere permisos para escribir en el almacenamiento externo (`android.permission.WRITE_EXTERNAL_STORAGE`). Se especifica un máximo de SDK de 32 (`android:maxSdkVersion="32"`).
- 🔄 **Acelerómetro:** La aplicación utiliza el sensor de acelerómetro del dispositivo (`android.permission.ACCELEROMETER`).

### Configuración de la Aplicación
- 🔓 **Tráfico de Texto No Cifrado:** La aplicación permite el tráfico de texto no cifrado (`android:usesCleartextTraffic="true"`).
- 🔄 **Devolución de Llamada al Volver:** Habilita la devolución de llamada al volver (`android:enableOnBackInvokedCallback="true"`).
- 💾 **Copia de Seguridad:** Se permite la copia de seguridad de la aplicación (`android:allowBackup="true"`).
- 📄 **Reglas de Extracción de Datos:** Se especifican reglas de extracción de datos (`android:dataExtractionRules="@xml/data_extraction_rules"`).
- 💼 **Contenido de Respaldo Completo:** Se especifica contenido de respaldo completo (`android:fullBackupContent="@xml/backup_rules"`).
- 🎨 **Ícono de la Aplicación:** Se define el ícono de la aplicación (`android:icon="@mipmap/ic_launcher"`).
- 🏷️ **Nombre de la Aplicación:** Se especifica el nombre de la aplicación (`android:label="@string/app_name"`).
- 🔄 **Ícono Redondeado:** Se define un ícono redondeado para la aplicación (`android:roundIcon="@mipmap/ic_launcher_round"`).
- 💬 **Soporte de Derecha a Izquierda:** La aplicación admite el diseño de texto de derecha a izquierda (`android:supportsRtl="true"`).
- 🎨 **Tema de la Aplicación:** Se especifica el tema de la aplicación (`android:theme="@style/Theme.AppImagIA"`).
- 🎯 **API de Destino:** Se especifica la API de destino (`tools:targetApi="31"`).
