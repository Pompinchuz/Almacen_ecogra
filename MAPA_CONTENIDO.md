# Mapa de contenido del almacén

Este documento indica qué imagen debe ir en cada carpeta, según la paciente y
la ecografía/atención registrada en `femisalud_dev`.

Regla de nombres:

- Carpeta de paciente: DNI de 8 dígitos.
- Carpeta de estudio: `AAAA-MM-DD-eco-<idregistro>` para ecografías, o
  `AAAA-MM-DD-<motivo>` para resultados médicos.
- Archivos: `01.jpg`, `02.jpg`, `03.jpg`, `video-01.mp4`.
- La fecha de la carpeta debe coincidir con `fecha_ecografia` en
  `m99_ecografia_obstetrica`. Si en la base figura otra fecha, renombra la
  carpeta o ajusta la URL en la base.

URL base:

```
https://raw.githubusercontent.com/Pompinchuz/Almacen_ecogra/main/
```

---

## 1. Ecografías obstétricas

| Carpeta | Paciente | DNI | Eco ID | Semanas | Archivo | Qué imagen debe ir |
|---|---|---|---|---|---|---|
| `ecografias/72864195/2026-11-20-eco-9303/` | CINTHIA DEL PILAR RODRIGUEZ VASQUEZ | 72864195 | 9303 | 10 | `01.jpg` + `video-01.mp4` | Ecografía de embrión temprano, 10-12 semanas |
| `ecografias/74128563/2026-11-20-eco-9301/` | MELISSA KATHERINE SANDOVAL RIOS | 74128563 | 9301 | 20 | `01.jpg` + `video-01.mp4` | Perfil fetal de 20 semanas |
| `ecografias/73859412/2026-11-20-eco-9401/` | YANINA MERCEDES CIEZA ALVARADO | 73859412 | 9401 | 24 | `01.jpg` + `video-01.mp4` | Perfil fetal de segundo trimestre |
| `ecografias/73591428/2026-11-20-eco-9302/` | JENNYFER ALEXANDRA VILLALOBOS CRUZ | 73591428 | 9302 | 28 | `01.jpg` + `video-01.mp4` | Ecografía 3D/4D de tercer trimestre |
| `ecografias/84121946/2026-09-25-eco-901/` | ANA LUCIA QUISPE RAMOS | 84121946 | 901 | 29 | `01.jpg` + `video-01.mp4` | Ecografía de 29 semanas + video |
| `ecografias/74523691/2026-11-20-eco-9402/` | FIORELLA CRISTINA PUICON VILLEGAS | 74523691 | 9402 | 32 | `01.jpg` + `video-01.mp4` | Ecografía de tercer trimestre |
| `ecografias/71649352/2026-11-20-eco-9304/` | ROSA ELENA BANCES CHUNGA | 71649352 | 9304 | 33 | `01.jpg` + `video-01.mp4` | Ecografía de 33 semanas |
| `ecografias/78451259/2026-11-06-eco-9501/` | ELIZABETH CAMPOS DOMINGUEZ | 78451259 | 9501 | 36 | `01.jpg` + `video-01.mp4` | Ecografía de 36 semanas |

URLs resultantes:

```
.../ecografias/72864195/2026-11-20-eco-9303/01.jpg
.../ecografias/74128563/2026-11-20-eco-9301/01.jpg
.../ecografias/73859412/2026-11-20-eco-9401/01.jpg
.../ecografias/73591428/2026-11-20-eco-9302/01.jpg
.../ecografias/84121946/2026-09-25-eco-901/01.jpg
.../ecografias/74523691/2026-11-20-eco-9402/01.jpg
.../ecografias/71649352/2026-11-20-eco-9304/01.jpg
.../ecografias/78451259/2026-11-06-eco-9501/01.jpg
```

---

## 2. Resultados médicos (pacientes no gestantes)

| Carpeta | Paciente | DNI | Motivo | Archivo | Qué imagen debe ir |
|---|---|---|---|---|---|
| `resultados_medicos/74286139/2026-10-09-hipertension/` | CARMEN ROSA LLONTOP SANCHEZ | 74286139 | Hipertensión | `01.jpg` | Control de presión arterial / laboratorio |
| `resultados_medicos/71452836/2026-11-20-hipertension/` | OLGA LIDIA RODAS CARRASCO | 71452836 | Hipertensión | `01.jpg` | Monitor de presión arterial / laboratorio |
| `resultados_medicos/72958314/2026-11-20-infeccion-urinaria/` | MARIA FERNANDA ACOSTA SALCEDO | 72958314 | Infección urinaria | `01.jpg` | Tira reactiva / urocultivo / laboratorio |
| `resultados_medicos/73928461/2026-11-20-infeccion-urinaria-anemia/` | NATALY ALEXANDRA CORDOVA PEREZ | 73928461 | Infección urinaria / anemia | `01.jpg` | Hemograma / laboratorio |
| `resultados_medicos/71736285/2026-11-20-dolor-pelvico/` | LUCIA ISABEL VARGAS TORRES | 71736285 | Dolor pélvico | `01.jpg` | Ecografía pélvica / informe ginecológico |

Estos archivos todavía no se muestran en el portal: el módulo de resultados
médicos para pacientes no gestantes aún no existe en el código. La carpeta
queda preparada para cuando se implemente.

---

## 3. Firmas de doctores

| Archivo | Médico | ID |
|---|---|---|
| `firmas_doctores/dr-rodolfo-pizarro.png` | DR. RODOLFO PIZARRO | 1 |
| `firmas_doctores/dra-joanssye-guevara.png` | DRA. JOANSSYE GUEVARA | 2 |

Los archivos `firma_doctor.png`, `firma_doctor2.png` y `firma_doctor3.png`
son versiones anteriores. La base debe apuntar a los nombres nuevos.

---

## 4. Imágenes genéricas

- `genericas/ecografia-semana10-12.jpg` — respaldo para demos o cuando una
  paciente no tenga imagen propia.

---

## 5. Cómo publicar este repo

```powershell
cd C:\almacen-mifemi\Almacen_ecogra
git add -A
git commit -m "Reorganiza imagenes por paciente y agrega ecografias de demo"
git push origin main
```

Las URLs `raw.githubusercontent.com` recién funcionarán después del push.

## 6. Cómo actualizar la base

El script `07_actualizar_rutas_ecografias.sql` (en el repo de la aplicación)
actualiza `m99_ecografia_obstetrica.ruta_imagen_ecografia` y las firmas de
los médicos para que apunten a este almacén.

Orden:

1. Subir este repo a GitHub (`main`).
2. Confirmar que las URLs `raw.githubusercontent.com` responden.
3. Ejecutar `07_actualizar_rutas_ecografias.sql` en `femisalud_dev`.
4. Ejecutar `08_agregar_ecografia_elizabeth.sql` para dar de alta la
   ecografía de Elizabeth.
5. Ejecutar `09_ecografia_videos.sql` para registrar los videos y que el
   portal pueda mostrarlos.
6. Verificar con las consultas del final de cada script.

El portal ya puede mostrar varias imágenes y reproducir `video-01.mp4` en la
galería de la paciente. Para agregar una imagen adicional (ej. `02.jpg`),
sube el archivo y registra una fila nueva en `m99_imagen_ecografia` usando el
modelo comentado al final de `09_ecografia_videos.sql`.
