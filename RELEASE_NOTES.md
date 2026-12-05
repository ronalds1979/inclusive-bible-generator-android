# Release Notes — v1.2.0 (7)

Changes since **v1.1.0 (6)**.

---

## Google Play Console ("What's new" — ≤ 500 chars per language)

Copy and paste directly into Google Play Console → **Production** (or **Closed testing**) → **Create new release** → **Release notes**:

```xml
<en-US>
• Export Bible verses as MP4 videos with audio narration
• On-device translation for Gemini Nano image descriptions
• Improved Spanish voice-to-verse search & streamlined Verse UI
• 5 new background images & refreshed Jesus background
• Accessibility polish: scorecard jump-to-control, live search counts, Center button & quick resets
• Smoother 60fps dragging, faster contrast & TTS highlights
• Strengthened security, input bounds & image safety checks
</en-US>
<es-ES>
• Exporta versículos como videos MP4 con narración de audio
• Traducción en el dispositivo para descripciones con Gemini Nano
• Mejor búsqueda por voz en español y pantalla de Versículo simplificada
• 5 nuevos fondos e imagen renovada de Jesús
• Accesibilidad: accesos directos en la tarjeta de inclusión, conteos en vivo y botón Centrar
• Edición más fluida a 60fps y mejor rendimiento de contraste y TTS
• Seguridad reforzada y validación avanzada de imágenes
</es-ES>
<pt-BR>
• Exporte versículos como vídeos MP4 com narração em áudio
• Tradução no dispositivo para descrições do Gemini Nano
• Busca por voz em espanhol aprimorada e aba Versículo mais limpa
• 5 novas imagens de fundo e fundo de Jesus atualizado
• Acessibilidade: atalhos no painel de inclusão, contagens ao vivo e botão Centralizar
• Edição mais fluida a 60fps e otimizações de contraste e TTS
• Segurança reforçada e validações avançadas de imagens
</pt-BR>
```

---

## Detailed Release Notes (Full Changelog since v1.1.0 (6))

### 1. English (`en-US`)

**New Features & Media**
- **MP4 Video Export:** Added a native MP4 video muxer so you can export Bible verse graphics paired with audio narration as shareable videos.
- **On-Device Gemini Nano Translation:** Automatically translates on-device Gemini Nano image descriptions into your selected app language using ML Kit on-device translation.
- **Improved Voice-to-Verse Search & Verse UI:** Enhanced Spanish voice-to-verse matching and streamlined the Verse tab layout.
- **New & Refreshed Backgrounds:** Added 5 new curated background images (`River`, `Sea and boat`, `mountains`, `night and sea`, `path1`) and updated `jesus_1`.

**Accessibility & UX Polish**
- **Interactive Inclusivity Scorecard:** Tapping any Inclusivity Scorecard chip (including Alt-Text) now smoothly scrolls to and focuses the corresponding control.
- **Full-Screen Preview & Quick Resets:** Added a **Center** action button in the full-screen preview AppBar, a one-tap **Background Dim** reset button, a **Clear Custom Background** button, and a `48dp` clear button on the multiline Image Description field.
- **Screen-Reader & Feedback Enhancements:** Added live-region result count announcements in Search Book and Search Topic, min-character helper hints in Search Topic, and localized inline "Generating" / "Copied" button feedback.

**Performance & Security**
- **60fps Drag Smoothness:** Isolated color picker and preset chips from 60Hz drag rebuilds, cached band-level contrast/CVD math and sRGB LUT profiles, skipped inactive tab contrast builders, precompiled RegExps, and isolated TTS word highlighting via `ValueNotifier`.
- **Security Hardening & Privacy:** Upgraded dependencies, bounded image decode dimensions against pixel-bomb OOMs, enforced symlink lineage checks and raster header validation across native decoders and video muxing, hardened input/API bounds and Bidi/control-character sanitization, and updated the Privacy Policy to disclose Google ML Kit diagnostic metrics.

---

### 2. Español (`es-ES` / `es-419`)

**Nuevas Funciones y Medios**
- **Exportación de Video MP4:** Nuevo muxer nativo de video MP4 para exportar gráficos de versículos con narración de audio listos para compartir.
- **Traducción en el Dispositivo con Gemini Nano:** Traduce automáticamente las descripciones de imagen generadas por Gemini Nano al idioma de la app mediante ML Kit en el dispositivo.
- **Búsqueda por Voz y Pantalla de Versículo:** Mejoras en la búsqueda por voz de versículos en español y diseño más limpio en la pestaña Versículo.
- **Fondos Nuevos y Renovados:** Se añadieron 5 nuevas imágenes de fondo y se actualizó `jesus_1`.

**Accesibilidad y Experiencia de Usuario**
- **Tarjeta de Inclusión Interactiva:** Al tocar cualquier indicador de la tarjeta de inclusión (incluido Texto Alternativo), la app desplaza y enfoca directamente el control correspondiente.
- **Vista Previa y Restablecimiento Rápido:** Nuevo botón **Centrar** en la vista previa a pantalla completa, restablecimiento de un toque para **Oscurecer Fondo**, botón para quitar fondo personalizado y botón de limpiar de `48dp` en Descripción de Imagen.
- **Lectores de Pantalla y Retroalimentación:** Anuncios en vivo del número de resultados al buscar libros o temas, pista de caracteres mínimos en Buscar Tema y estados en línea de "Generando" / "Copiado".

**Rendimiento y Seguridad**
- **Edición a 60fps:** Aislamiento del selector de color y chips durante arrastres de 60Hz, caché de contraste/CVD y tablas sRGB, omisión de cálculos en pestañas inactivas, expresiones regulares precompiladas y resaltado TTS con `ValueNotifier`.
- **Seguridad y Privacidad:** Actualización de dependencias, límites de decodificación de imágenes contra OOM, verificación de enlaces simbólicos y encabezados raster en decodificadores nativos y muxer de video, sanitización Bidi/caracteres de control y actualización de la Política de Privacidad para métricas de diagnóstico de Google ML Kit.

---

### 3. Português (Brasil) (`pt-BR`)

**Novos Recursos e Mídia**
- **Exportação de Vídeo MP4:** Novo muxer nativo de vídeo MP4 para exportar artes de versículos com narração em áudio prontas para compartilhar.
- **Tradução no Dispositivo com Gemini Nano:** Traduz automaticamente as descrições de imagem do Gemini Nano para o idioma do app usando ML Kit no dispositivo.
- **Busca por Voz e Aba Versículo:** Melhorias na busca por voz de versículos em espanhol e layout mais limpo na aba Versículo.
- **Novos Fundos:** Adicionadas 5 novas imagens de fundo e atualização da imagem `jesus_1`.

**Acessibilidade e Experiência de Uso**
- **Painel de Inclusão Interativo:** Tocar em qualquer chip do painel de inclusão (incluindo Texto Alternativo) rola e foca diretamente o controle correspondente.
- **Prévia em Tela Cheia e Redefinições Rápidas:** Novo botão **Centralizar** na barra de prévia em tela cheia, redefinição em um toque para **Escurecer Fundo**, botão para limpar fundo personalizado e botão de limpar de `48dp` na Descrição da Imagem.
- **Leitores de Tela e Retorno Visual:** Anúncios ao vivo da contagem de resultados na busca de livros e temas, dica de caracteres mínimos na Busca por Tema e retorno visual "Gerando" / "Copiado".

**Desempenho e Segurança**
- **Fluidez a 60fps:** Isolamento do seletor de cores e chips durante arrastes a 60Hz, cache de cálculos de contraste/CVD e LUT sRGB, suspensão de cálculos em abas inativas, RegExps pré-compiladas e destaque TTS com `ValueNotifier`.
- **Segurança e Privacidade:** Atualização de dependências, limites de decodificação de imagem contra OOM, verificação de links simbólicos e cabeçalhos raster em decodificadores nativos e muxer de vídeo, sanitização Bidi/caracteres de controle e atualização da Política de Privacidade para métricas de diagnóstico do Google ML Kit.
