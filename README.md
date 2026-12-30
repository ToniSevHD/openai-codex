# 🎮 SG Arcade · SocialGamers

**[Jugar en el navegador](https://socialgamers.es/sg-arcade/)** · [Visitar SocialGamers](https://socialgamers.es/)

Soy Toni Miranda y aquí iré compartiendo los juegos en HTML5 que desarrollo para **SocialGamers**, junto con prototipos, pruebas de mecánicas y otros proyectos web.

¿Prefieres levantar un reino o intentar que sobrevivan 60 personas bajo tierra? En SG Arcade puedes probar ambas cosas. En este repositorio también podrás seguir cómo cambia cada juego de una versión a otra.

## 🕹️ Juegos en desarrollo

Estos son algunos de los proyectos que iré subiendo. La selección disponible en la web puede variar respecto a los archivos del repositorio.

| Juego | Tu objetivo |
| --- | --- |
| **SG Kingdom Siege** | Elige dónde fundar tu reino, organiza a los aldeanos y prepara las murallas antes de que caiga la noche. |
| **SG Bunker 72** | Amplía un refugio subterráneo, reparte el trabajo y mantén con vida a sus habitantes. |
| **SG Storage** | Puja por trasteros y vende lo que encuentres para recuperar tu inversión. |
| **SG Skyline** | Construye una torre planta a planta y decide qué instalaciones ocuparán cada espacio. |
| **SG Fishing** | Prueba distintos lugares de pesca y mejora tu equipo con lo que ganes. |
| **SG Treasure Diver** | Busca tesoros bajo el agua y calcula cuándo volver a la superficie antes de quedarte sin aire. |
| **SG Heist** | Prepara un atraco, evita las alarmas y lleva el botín hasta la guarida. |

## 💻 Cómo jugar en tu equipo

1. Descarga el archivo `.html` del juego que quieras probar. Si viene en un `.zip`, extrae todo el contenido y conserva las carpetas.
2. Abre el archivo `.html` con tu navegador. Si hay un `index.html`, empieza por ahí.
3. Si el navegador bloquea algún recurso local, prueba a servir el juego por HTTP.

<details>
<summary>Cómo iniciar un servidor local con Python 3</summary>

Abre una terminal en la carpeta del juego y ejecuta el comando correspondiente.

**Windows**

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

**Linux o macOS**

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Entra en [localhost:8000](http://localhost:8000/) y selecciona el archivo del juego si aparece un listado. Para detener el servidor, pulsa **Ctrl + C** en la terminal.

</details>

## 🐛 Errores y sugerencias

Si encuentras un fallo, abre una incidencia en **Issues** con el nombre del juego y la versión en el título. Incluye el navegador, el dispositivo, los pasos para reproducirlo y qué esperabas que ocurriera. Una captura también ayuda.

Por ejemplo, un buen título sería «SG Kingdom Siege · v0.9.79 · Las tropas solo aparecen al recargar la partida».

¿Tienes una idea para mejorar un juego? Cuéntame en qué momento de la partida la echarías de menos y cómo te gustaría que funcionara.

---

Gracias por jugar y por ayudarme a mejorar cada versión. ¡Nos vemos en [SG Arcade](https://socialgamers.es/sg-arcade/)!
