# 1. instalar

```bash
flatpak install flathub com.dec05eba.gpu_screen_recorder
```

2. **Hacer permanente la corrección en Flatpak:** 30 seg.
Para no tener que escribir `--unset-env=LIBGL_ALWAYS_SOFTWARE` cada vez que abras `gpu-screen-recorder` desde el menú de aplicaciones o la terminal, guarda la preferencia en tu configuración de usuario de Flatpak:

```bash
flatpak override --user --unset-env=LIBGL_ALWAYS_SOFTWARE com.dec05eba.gpu_screen_recorder

```

*Verificación:* Ejecuta `flatpak override --user --show com.dec05eba.gpu_screen_recorder` y confirma que `LIBGL_ALWAYS_SOFTWARE` no siga forzada a `1`.


3. **Probar una grabación limpia sin variables extra:** 1 min.
Lanza una prueba corta con el comando simple y ciérrala con `Ctrl + C` tras unos segundos:

```bash
flatpak run --command=gpu-screen-recorder com.dec05eba.gpu_screen_recorder -w portal -f 30 -o "$HOME/Videos/prueba2.mp4"

```

*Verificación:* El registro debe mostrar `stream ... new state: "streaming"` y `update fps` alrededor de `30` sin el error `using llvmpipe`.