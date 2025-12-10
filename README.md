# Machine-Prompt
Prompt engine
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>MVPS Machine • Prompt Engine</title>
  <style>
    :root {
      --bg-main: #050612;
      --bg-panel: #101321;
      --bg-panel-soft: #151829;
      --accent: #33c2ff;
      --accent-soft: #1a7bbf;
      --accent-danger: #ff4d6a;
      --border-subtle: #262a3d;
      --text-main: #f4f5ff;
      --text-soft: #9aa3c3;
      --text-muted: #6a7087;
      --radius-md: 10px;
      --radius-lg: 14px;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
        sans-serif;
    }

    body {
      margin: 0;
      background: radial-gradient(circle at top left, #171b33, #050612 55%);
      color: var(--text-main);
    }

    .app-shell {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 24px;
      border-bottom: 1px solid #1a1e30;
      background: linear-gradient(90deg, #050612, #101531);
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.6);
    }

    .logo-wrap {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .logo-orb {
      width: 32px;
      height: 32px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 30%, #ffffff, #33c2ff 45%, #050612 80%);
      box-shadow: 0 0 14px rgba(51, 194, 255, 0.7);
      position: relative;
      overflow: hidden;
    }

    .logo-orb::after {
      content: "";
      position: absolute;
      inset: 22%;
      border-radius: 999px;
      border: 2px solid rgba(255, 255, 255, 0.25);
    }

    .logo-text-primary {
      font-weight: 650;
      letter-spacing: 0.16em;
      font-size: 13px;
      text-transform: uppercase;
    }

    .logo-text-secondary {
      font-size: 11px;
      color: var(--text-soft);
      text-transform: uppercase;
      letter-spacing: 0.16em;
    }

    .header-slogan {
      font-size: 11px;
      color: var(--text-muted);
    }

    main {
      flex: 1;
      display: grid;
      grid-template-columns: 34% 33% 33%;
      gap: 12px;
      padding: 12px 14px 16px;
    }

    .panel {
      background: radial-gradient(circle at top left, #181c30, #090b18 60%);
      border-radius: var(--radius-lg);
      border: 1px solid #171b29;
      padding: 14px 16px 14px;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.5);
      display: flex;
      flex-direction: column;
    }

    .panel h2 {
      margin: 0 0 10px;
      font-size: 14px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--text-soft);
    }

    .subgrid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px 10px;
      margin-bottom: 8px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .field label {
      font-size: 11px;
      color: var(--text-soft);
    }

    select {
      background: #060816;
      color: var(--text-main);
      border-radius: 8px;
      border: 1px solid var(--border-subtle);
      padding: 6px 10px;
      font-size: 12px;
      outline: none;
    }

    select:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 1px rgba(51, 194, 255, 0.25);
    }

    textarea {
      width: 100%;
      min-height: 260px;
      resize: vertical;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      background: #050612;
      color: var(--text-main);
      padding: 10px 12px;
      font-size: 13px;
      line-height: 1.4;
      outline: none;
    }

    textarea:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 1px rgba(51, 194, 255, 0.25);
    }

    .textarea-label {
      font-size: 11px;
      color: var(--text-soft);
      margin-bottom: 4px;
    }

    .btn-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-top: 10px;
    }

    .btn {
      border-radius: 999px;
      padding: 7px 14px;
      font-size: 12px;
      border: 1px solid transparent;
      cursor: pointer;
      background: #15192a;
      color: var(--text-main);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: background 0.15s ease, transform 0.1s ease, box-shadow 0.1s ease;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent), var(--accent-soft));
      color: #020308;
      font-weight: 600;
      box-shadow: 0 0 12px rgba(51, 194, 255, 0.5);
    }

    .btn-danger {
      background: #2a1117;
      border-color: #ff5a7f;
      color: #ffd3de;
    }

    .btn-ghost {
      background: #141827;
      border-color: #222742;
      color: var(--text-soft);
    }

    .btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.45);
    }

    .btn:active {
      transform: translateY(0);
      box-shadow: none;
    }

    .hint {
      margin-top: 6px;
      font-size: 11px;
      color: var(--text-muted);
    }

    .footer-strip {
      font-size: 11px;
      color: var(--text-muted);
      border-top: 1px solid #15182b;
      padding: 6px 16px 8px;
      display: flex;
      justify-content: space-between;
      gap: 12px;
    }

    .chip-inline {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 8px;
      border-radius: 999px;
      border: 1px solid #31374f;
      font-size: 10px;
      color: var(--text-soft);
      background: #080a16;
    }

    @media (max-width: 1100px) {
      main {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
<div class="app-shell">
  <header>
    <div class="logo-wrap">
      <div class="logo-orb"></div>
      <div>
        <div class="logo-text-primary">MVPS MACHINE</div>
        <div class="logo-text-secondary">Prompt Engine • Meta / Grok / Unreal-style</div>
      </div>
    </div>
    <div class="header-slogan">
      Build world → lock identity → shape energy → release action → stabilize.
    </div>
  </header>

  <main>
    <!-- LEFT: BUILDING BLOCKS -->
    <section class="panel" id="panel-building">
      <h2>Building Blocks</h2>

      <div class="subgrid">
        <div class="field">
          <label for="archetypeSelect">Archetype</label>
          <select id="archetypeSelect">
            <!-- options filled by JS -->
          </select>
        </div>
        <div class="field">
          <label for="storyToneSelect">Story tone</label>
          <select id="storyToneSelect"></select>
        </div>

        <div class="field">
          <label for="primaryGenreSelect">Primary genre</label>
          <select id="primaryGenreSelect"></select>
        </div>
        <div class="field">
          <label for="visualFamilySelect">Visual family</label>
          <select id="visualFamilySelect"></select>
        </div>

        <div class="field">
          <label for="styleTagSelect">Style tag</label>
          <select id="styleTagSelect"></select>
        </div>
        <div class="field">
          <label for="fpsSelect">FPS / motion feel</label>
          <select id="fpsSelect"></select>
        </div>

        <div class="field">
          <label for="aspectRatioSelect">Aspect ratio</label>
          <select id="aspectRatioSelect"></select>
        </div>
        <div class="field">
          <label for="resolutionSelect">Resolution</label>
          <select id="resolutionSelect"></select>
        </div>

        <div class="field">
          <label for="cameraPresetSelect">Camera preset</label>
          <select id="cameraPresetSelect"></select>
        </div>
        <div class="field">
          <label for="cameraLadderSelect">Camera ladder</label>
          <select id="cameraLadderSelect"></select>
        </div>

        <div class="field">
          <label for="motionMacroSelect">Motion macro</label>
          <select id="motionMacroSelect"></select>
        </div>
        <div class="field">
          <label for="engineModeSelect">Engine mode</label>
          <select id="engineModeSelect">
            <option value="meta" selected>Meta-safe (default)</option>
            <option value="unreal">Unreal-style (cinematic)</option>
            <option value="experimental">Experimental (loose)</option>
          </select>
        </div>
      </div>

      <div class="btn-row">
        <button class="btn btn-primary" id="insertAllBtn">Insert selections into story</button>
        <button class="btn btn-ghost" id="insertEnergyBtn">Insert WORLD / ENERGY structure</button>
      </div>
      <div class="hint">
        Tip: The dropdowns never go directly into the compiled prompt. They only write into your
        <b>Story & Prompt</b> box so you stay in full control.
      </div>
    </section>

    <!-- CENTER: STORY -->
    <section class="panel" id="panel-story">
      <h2>Story & Prompt</h2>
      <div class="textarea-label">
        Describe the world, character, energy phases, and key actions in natural language.
        Insert blocks from the left when helpful.
      </div>
      <textarea id="storyTextarea" placeholder="[WORLD]\nDescribe the environment, time of day, mood...\n\n[IDENTITY]\nWho is on screen? Clothes, silhouette, key details...\n\n[ENERGY BUILD]\nSlow approach, tension, or preparation...\n\n[ACTION RELEASE]\nImpact, burst, change...\n\n[STABILIZATION]\nHow does the shot settle or end?"></textarea>

      <div class="btn-row">
        <button class="btn btn-primary" id="compileBtn">Compile meta-friendly prompt</button>
        <button class="btn btn-ghost" id="clearStoryBtn">Clear story only</button>
        <button class="btn btn-danger" id="clearAllBtn">Clear everything</button>
      </div>
      <div class="hint">
        Hint: Treat this as your script. All structure, macros, and camera cues should end up here
        before compiling.
      </div>
    </section>

    <!-- RIGHT: COMPILED PROMPT -->
    <section class="panel" id="panel-compiled">
      <h2>Compiled Prompt</h2>
      <div class="textarea-label">
        This is the final prompt to paste into Meta / Grok / Unreal-style engines. You can still
        tweak wording by hand.
      </div>
      <textarea id="compiledTextarea" placeholder="Your compiled prompt will appear here…" readonly></textarea>

      <div class="btn-row">
        <button class="btn btn-primary" id="copyCompiledBtn">Copy to clipboard</button>
      </div>
      <div class="hint">
        The compiler only reads from <b>Story & Prompt</b> plus a small engine / stability footer.
        It never pulls dropdown values directly.
      </div>
    </section>
  </main>

  <div class="footer-strip">
    <div>
      <span class="chip-inline">Flow locked:</span>
      Building Blocks → Story & Prompt → Compiled Prompt.
    </div>
    <div>
      <span class="chip-inline">Energy phases:</span> WORLD → IDENTITY → BUILD → RELEASE → STABILIZE.
    </div>
  </div>
</div>

<script>
  // ---------------- CONFIG: OPTIONS ----------------
  const config = {
    archetypes: [
      "— none —",
      "Action · hero landing",
      "Action · chase through streets",
      "Horror · creature emerges from darkness",
      "Horror · corridor approach",
      "Romance · meet in the rain",
      "Drama · quiet confrontation",
      "Sci-Fi · environment fly-through",
      "Fantasy · dragon takeoff & fly-by",
      "Sports · victory moment",
      "Travel · city reveal at golden hour"
    ],
    storyTones: [
      "— none —",
      "Dark and tense",
      "Hopeful and uplifting",
      "Melancholic and reflective",
      "Whimsical and playful",
      "Epic and grand",
      "Calm and meditative",
      "Mysterious / dreamlike"
    ],
    primaryGenres: [
      "— none —",
      "Action",
      "Adventure",
      "Horror",
      "Thriller",
      "Romance",
      "Drama",
      "Sci-Fi",
      "Fantasy",
      "Comedy",
      "Documentary",
      "Sports",
      "Educational"
    ],
    visualFamilies: [
      "— none —",
      "Cinematic",
      "Anime",
      "Cartoon comedy",
      "Horror",
      "Neon",
      "Fantasy painterly",
      "Photorealistic",
      "Minimalist",
      "3D render / Unreal-style",
      "Pixel art",
      "Watercolor",
      "Graffiti street art"
    ],
    styleTags: [
      "— none —",
      "★ Cinematic (Meta-friendly)",
      "★ Anime style (Meta-friendly)",
      "★ Clean photoreal (Meta-friendly)",
      "Neon cyberpunk",
      "Fantasy painterly",
      "Hyper-real 8K",
      "Watercolor",
      "Pixel art",
      "3D render / Unreal",
      "Graffiti street art",
      "Minimalist"
    ],
    fpsOptions: [
      "— none —",
      "24 fps – film look",
      "30 fps – crisp look",
      "48 fps – fluid detail",
      "60 fps – slow-motion ready"
    ],
    aspectRatios: [
      "— none —",
      "16:9 – landscape",
      "21:9 – ultra-wide",
      "9:16 – vertical / shorts",
      "1:1 – square",
      "2.39:1 – cinemascope"
    ],
    resolutions: [
      "— none —",
      "1080p – Full HD",
      "1440p – 2K / QHD",
      "2160p – 4K UHD",
      "8K (experimental / heavy)"
    ],
    cameraPresets: [
      "— none —",
      "Static · wide · eye-level",
      "Static · close-up · eye-level",
      "Tracking forward · eye-level",
      "Tracking sideways · eye-level",
      "Dolly-in · eye-level",
      "Dolly-out · eye-level",
      "Lift-up · overhead",
      "Drop-down · medium",
      "Orbit · clockwise",
      "Orbit · counter-clockwise",
      "Follow subject · keep center frame"
    ],
    cameraLadders: [
      "— none —",
      "Sideways → diagonal → vertical ladder",
      "Forward dash (wide → push-in)",
      "Zoom → orbit → hold",
      "Static → dolly-in → static",
      "Low-angle → eye-level → overhead",
      "Overhead → drop-down → eye-level"
    ],
    motionMacros: [
      "— none —",
      "Walks slowly · 3s",
      "Walks at normal pace · 3s",
      "Runs fast · 2s",
      "Dashes forward · 1.5s",
      "Jumps upward · 1s",
      "Heavy landing · 1s",
      "Takes off and flies · 2s",
      "Descends gently · 2s",
      "Punch combo · 2s",
      "Roundhouse kick · 1s",
      "Pause · stand still · 1s",
      "Hold pose · 2s",
      "Background subtle motion · 1s"
    ]
  };

  // ------------- UTIL: POPULATE SELECTS -------------
  function populateSelect(selectId, options) {
    const sel = document.getElementById(selectId);
    sel.innerHTML = "";
    options.forEach((opt) => {
      const o = document.createElement("option");
      o.value = opt;
      o.textContent = opt;
      sel.appendChild(o);
    });
  }

  populateSelect("archetypeSelect", config.archetypes);
  populateSelect("storyToneSelect", config.storyTones);
  populateSelect("primaryGenreSelect", config.primaryGenres);
  populateSelect("visualFamilySelect", config.visualFamilies);
  populateSelect("styleTagSelect", config.styleTags);
  populateSelect("fpsSelect", config.fpsOptions);
  populateSelect("aspectRatioSelect", config.aspectRatios);
  populateSelect("resolutionSelect", config.resolutions);
  populateSelect("cameraPresetSelect", config.cameraPresets);
  populateSelect("cameraLadderSelect", config.cameraLadders);
  populateSelect("motionMacroSelect", config.motionMacros);

  // ------------- INSERT INTO STORY -------------------
  function appendToStory(text) {
    const ta = document.getElementById("storyTextarea");
    const start = ta.selectionStart;
    const end = ta.selectionEnd;
    const before = ta.value.substring(0, start);
    const after = ta.value.substring(end);
    const insertion = (before && !before.endsWith("\n\n") ? "\n\n" : "") + text;
    ta.value = before + insertion + after;
    ta.focus();
    // move cursor to end of inserted block
    const pos = before.length + insertion.length;
    ta.selectionStart = ta.selectionEnd = pos;
  }

  document.getElementById("insertAllBtn").addEventListener("click", () => {
    const archetype = document.getElementById("archetypeSelect").value;
    const genre = document.getElementById("primaryGenreSelect").value;
    const visual = document.getElementById("visualFamilySelect").value;
    const tone = document.getElementById("storyToneSelect").value;
    const style = document.getElementById("styleTagSelect").value;
    const fps = document.getElementById("fpsSelect").value;
    const aspect = document.getElementById("aspectRatioSelect").value;
    const res = document.getElementById("resolutionSelect").value;
    const camPreset = document.getElementById("cameraPresetSelect").value;
    const camLadder = document.getElementById("cameraLadderSelect").value;
    const motion = document.getElementById("motionMacroSelect").value;

    let blocks = [];

    if (archetype && archetype !== "— none —") {
      blocks.push(`[ARCHETYPE]\n${archetype}.`);
    }

    let metaLines = [];
    if (genre && genre !== "— none —") metaLines.push(genre);
    if (tone && tone !== "— none —") metaLines.push(tone);
    if (visual && visual !== "— none —") metaLines.push(visual);
    if (style && style !== "— none —") metaLines.push(style);
    if (fps && fps !== "— none —") metaLines.push(fps);
    if (aspect && aspect !== "— none —") metaLines.push(aspect);
    if (res && res !== "— none —") metaLines.push(res);

    if (metaLines.length > 0) {
      blocks.push(`[META]\n${metaLines.join(" · ")}.`);
    }

    if (
      (camPreset && camPreset !== "— none —") ||
      (camLadder && camLadder !== "— none —")
    ) {
      let camParts = [];
      if (camPreset && camPreset !== "— none —") camParts.push(camPreset);
      if (camLadder && camLadder !== "— none —") camParts.push(camLadder);
      blocks.push(`[CAMERA]\n${camParts.join(" · ")}.`);
    }

    if (motion && motion !== "— none —") {
      blocks.push(`[ACTION MACRO]\n${motion}.`);
    }

    if (blocks.length === 0) return;
    appendToStory(blocks.join("\n\n"));
  });

  document.getElementById("insertEnergyBtn").addEventListener("click", () => {
    const template = `[WORLD LOCK]\nDescribe the environment, lighting, and mood. Keep it consistent for the whole clip.\n\n[IDENTITY HOLD]\nDescribe who or what stays stable in frame (hero, creature, object).\n\n[ENERGY BUILD]\nSlow movement, approach, or tension. 2–4 seconds.\n\n[ACTION RELEASE]\nOne clear action: impact, jump, hit, reveal, or transformation.\n\n[STABILIZATION]\nHow the shot settles: hold, drift, or slow pull-back.`;
    appendToStory(template);
  });

  // ------------- COMPILE (STORY → OUTPUT) ------------
  function compilePrompt() {
    const story = document.getElementById("storyTextarea").value.trim();
    const engineMode = document.getElementById("engineModeSelect").value;
    if (!story) {
      document.getElementById("compiledTextarea").value =
        "// Write something in the Story & Prompt box first.";
      return;
    }

    let footer = "";

    if (engineMode === "meta") {
      footer +=
        "\n\n[ENGINE]\nMeta-friendly, stable motion, balanced detail.\n";
    } else if (engineMode === "unreal") {
      footer +=
        "\n\n[ENGINE]\nUnreal-style 3D render bias, cinematic lighting, strong depth.\n";
    } else if (engineMode === "experimental") {
      footer +=
        "\n\n[ENGINE]\nExperimental mode: allow stylized artifacts and aggressive motion.\n";
    }

    footer +=
      "\n[STABILIZATION]\nStable motion. No rapid cuts. One continuous world.";

    const compiled = story + footer;
    document.getElementById("compiledTextarea").value = compiled;
  }

  document.getElementById("compileBtn").addEventListener("click", compilePrompt);

  // ------------- CLEAR & COPY -----------------------
  document.getElementById("clearStoryBtn").addEventListener("click", () => {
    document.getElementById("storyTextarea").value = "";
  });

  document.getElementById("clearAllBtn").addEventListener("click", () => {
    document.getElementById("storyTextarea").value = "";
    document.getElementById("compiledTextarea").value = "";
  });

  document
    .getElementById("copyCompiledBtn")
    .addEventListener("click", async () => {
      const txt = document.getElementById("compiledTextarea").value;
      try {
        await navigator.clipboard.writeText(txt);
        alert("Compiled prompt copied to clipboard.");
      } catch (e) {
        alert("Could not access clipboard, but the text is ready to copy.");
      }
    });
</script>
</body>
</html>
