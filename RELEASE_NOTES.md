# Release Notes — v1.3.3 (11)

Includes Android 15+ edge-to-edge support, AGP 9 / R8 optimized resource shrinking, plus accessibility, performance, and security improvements since **v1.3.2 (10)**.

---

## Google Play Console ("What's new" — ≤ 500 chars per language)

Copy and paste directly into Google Play Console → **Open testing** / **Production** → **Create new release** → **Release notes**:

```xml
<en-US>
• Improved edge-to-edge display across Android versions
• Better memory & performance via AGP 9 and R8 optimized resource shrinking
• Smoother Creator preview and keyboard animations
• Restored input focus when clearing text fields
• Strengthened security against symlinked directory traversal
</en-US>
<es-ES>
• Mejora de la pantalla de borde a borde en versiones de Android
• Mejor memoria y rendimiento con AGP 9 y reducción optimizada de recursos R8
• Vista previa del Creador y animaciones de teclado más fluidas
• Foco restaurado al limpiar campos de texto
• Mayor seguridad frente a rutas con enlaces simbólicos
</es-ES>
<pt-BR>
• Melhoria na exibição de ponta a ponta entre versões do Android
• Melhor uso de memória e desempenho com AGP 9 e otimização de recursos R8
• Prévia do Criador e animações de teclado mais fluidas
• Foco restaurado ao limpar campos de texto
• Segurança reforçada contra travessia de diretórios com links simbólicos
</pt-BR>
```

---

## What's new in v1.3.3 (11) (since v1.3.2 (10))

**Android Platform & Performance**
- Enabled backward-compatible edge-to-edge display (`enableEdgeToEdge()`) in `MainActivity` (`FlutterFragmentActivity`) for consistent rendering across Android 8–15+.
- Upgraded Android Gradle Plugin to `9.1.0` (Gradle `9.3.1`) with R8 optimized resource shrinking enabled for lower memory usage and better runtime performance.
- Memoized `VersePreviewCard` in the Creator workspace and scoped `MediaQuery` animation checks in `BibleReaderTab` to prevent unnecessary rebuilds during keyboard animations.

**Accessibility & UX**
- Restored `TextField` focus when clearing Reference, Verse, Image Description, and YouVersion API key fields.

**Security**
- Blocked symlinked directory traversal in `pruneTransientFiles` and `TtsService`.

---

## What's new in v1.3.2 (10) (since v1.3.1 (9))

**Accessibility**
- Bible Reader sheets now have semantic labels and headings, and the bottom nav no longer overflows at 2× text size.
- Audio previous/next buttons are disabled at the start and end of a chapter.
- Typography sheet sliders now announce their values correctly, and Dyslexia mode keeps its minimum size in sync.
- Book Search puts the cursor back in the search box, and screen readers skip decorative icons.

**Performance**
- The hidden Bible Reader tab no longer rebuilds needlessly, and Creator step tabs load only when opened.
- The image description no longer rebuilds the whole preview.

**Security**
- Stalled or oversized HTTP downloads are cancelled when they time out.
- Saved settings files are protected against symlinks and oversized files.
- TTS audio files are now strictly validated: file paths are checked, WAV headers stay within size limits, and spoken text is sanitized.

---

## Detailed Release Notes (Full Changelog since v1.2.0 (7))

### 1. English (`en-US`)

**New Features & Navigation**
- **Accessible Bible Reader Tab:** Read chapters directly inside the app with dedicated appearance controls and **Male/Female voice selection** for spoken audio playback.
- **2-Tab Navigation & 4-Step Share Flow:** Split the app into a cleaner **Bible / Share** bottom navigation bar with a 4-step Share sub-tab workflow.
- **Sermon Mode & Editorial Wordmark:** Added a quick **Sermon Mode** silence toggle and a stacked **Inclusive Bible** editorial header, moving About into Advanced Features.
- **Synced Video Captions & TTS Audio Sharing:** Added synced captions to exported MP4 verse videos and fixed TTS audio sharing.

**UX, Accessibility & Performance**
- **Streamlined Style Controls:** Simplified style presets to 3 curated options, font types to 4, tucked Aspect Ratio and Style controls into collapsible categories, and removed the 1.25× TTS speed option.
- **Screen-Reader Polish:** Added live-region empty state, loading/result count announcements, minimum-length guidance, and clear actions with focus restoration across the Bible Reader book picker, Bible Reader search sheet, and Search Topic dialog.
- **Faster Startup & Chapter Loading:** Lazy-mounted the Creator workspace until the Share tab is visited, scoped Style tab rebuilds to changed option slices, parallelized the offline Bible cache probe with chapter loading, and cached sorted verse keys.
- **Security Hardening:** Enforced ancestor symlink lineage checks across Dart file validators, bounded oversized HTTP stream cancellation with a timeout, and hardened `OfflineBibleCache` against symlinks, oversized files, and Bidi/control text.

---

### 2. Español (`es-ES` / `es-419`)

**Nuevas Funciones y Navegación**
- **Pestaña Lector Bíblico Accesible:** Lee capítulos directamente en la app con controles de apariencia y selección de **voz Masculina/Femenina** para la lectura en audio.
- **Navegación en 2 Pestañas y Flujo de 4 Pasos:** Nueva barra inferior **Biblia / Compartir** con subpestañas organizadas en 4 pasos para compartir.
- **Modo Sermón y Encabezado Editorial:** Nuevo interruptor rápido de **Modo Sermón** para silenciar el audio y encabezado editorial apilado de **Inclusive Bible**, moviendo Acerca de a Funciones Avanzadas.
- **Subtítulos Sincronizados y Audio TTS:** Se añadieron subtítulos sincronizados a los videos MP4 exportados y se corrigió la función de compartir audio TTS.

**Experiencia, Accesibilidad y Rendimiento**
- **Controles de Estilo Simplificados:** 3 presets de estilo, 4 tipos de fuente, categorías plegables para Relación de Aspecto y Estilo, y eliminación de la velocidad TTS 1.25×.
- **Lectores de Pantalla:** Estado vacío en región viva, anuncio del número de resultados y botón de limpiar en el selector de libros del Lector Bíblico y en Buscar Tema (con restauración de foco).
- **Mayor Velocidad y Seguridad:** Carga diferida del espacio Creador hasta abrir Compartir, reconstrucciones acotadas en la pestaña Estilo, verificación de enlaces simbólicos en validadores Dart y cancelación segura con tiempo límite de flujos HTTP sobredimensionados.

---

### 3. Português (Brasil) (`pt-BR`)

**Novos Recursos e Navegação**
- **Aba Leitor Bíblico Acessível:** Leia capítulos diretamente no app com controles de aparência e seleção de **voz Masculina/Feminina** para a leitura em áudio.
- **Navegação em 2 Abas e Fluxo em 4 Etapas:** Barra inferior mais limpa (**Bíblia / Compartilhar**) com subabas organizadas em 4 passos para compartilhar.
- **Modo Sermão e Cabeçalho Editorial:** Novo botão rápido de **Modo Sermão** para silenciar o áudio e cabeçalho editorial **Inclusive Bible**, movendo Sobre para Recursos Avançados.
- **Legendas Sincronizadas e Áudio TTS:** Legendas sincronizadas nos vídeos MP4 exportados e correção do compartilhamento de áudio TTS.

**Experiência, Acessibilidade e Desempenho**
- **Controles de Estilo Simplificados:** 3 predefinições de estilo, 4 tipos de fonte, categorias recolhíveis para Proporção e Estilo, e remoção da velocidade TTS 1.25×.
- **Leitores de Tela:** Estado vazio em região ao vivo, anúncio da contagem de resultados e botão de limpar no seletor de livros do Leitor Bíblico e em Buscar Tema (com restauração de foco).
- **Mais Velocidade e Segurança:** Carregamento sob demanda do espaço Criador ao abrir Compartilhar, reconstruções isoladas na aba Estilo, validação de links simbólicos nos validadores Dart e cancelamento com tempo limite de fluxos HTTP excessivos.
