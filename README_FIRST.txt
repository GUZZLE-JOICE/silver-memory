JARVIS V3.3.7 CLASSIC APP
=========================

WHAT THIS VERSION IS
--------------------
This build deliberately restores the classic JARVIS interface:
- the old INITIALIZE SYSTEM startup screen and initialization sequence
- the old dark teal/black HUD, radar/core and panels
- the old compact rectangular Settings overlay (760 x 650 maximum)
- the existing lower-right controls and classic layout

The code underneath the interface is updated, but the interface was not
redesigned into the V3/V3.1 full-page layout.

INTERFACE SOUND FX + MOTION
---------------------------
- Buttons, tabs, settings cards, mode switches, browser controls, Chat, Brain
  and LAB now share one subtle JARVIS sound system and one motion language.
- Settings > Voice has SOUND FX ON/OFF, TEST FX and a master volume slider.
  The preference is saved locally and is included in account profile sync.
- Chat send/receive, Brain learn/node events, LAB model events, confirmations,
  errors, opening/closing panels and mode changes use distinct short cues.
- Panels/cards ease in, clickable controls respond visually, workspaces fade
  in, and active HUD controls retain the classic restrained glow treatment.
- Windows/browser reduced-motion preference is respected for the added motion.

BRAIN / LEARN MODE
------------------
- BRAIN is a new top-level mode beside J.A.R.V.I.S. and CHAT. It keeps the
  classic interface and adds a rotatable, zoomable 3D knowledge-brain view.
- Click a knowledge node to see what JARVIS knows and its provenance. Built-in
  knowledge is labeled FACTORY and intentionally has no made-up learned date.
- Press LEARN MODE to open its animated timer drawer, then choose 1-120
  minutes. You can also say "Jarvis learn for 5 minutes" while using BRAIN.
  JARVIS uses at most 10 research tabs at once; leaving BRAIN stops the session
  and closes the research tabs it opened.
- Settings > Browsing controls where Brain research runs. Internal keeps the
  research panels inside JARVIS. External uses the paired Edge/Chrome extension,
  follows search-result links there, reads those JARVIS-created research tabs,
  and closes only those research tabs when the session ends.
- Research nodes store short paraphrased facts and source metadata, not full
  web-page text. Reddit/community sources are clearly marked as community
  context rather than universal fact.
- Newly learned nodes glow, the map grows as new knowledge is added, and the
  bottom-left summary button condenses the latest session into 1-3 sentences.
- Learned Brain knowledge is included in account profile sync when signed in.
- External Learn Mode now uses the exact same /extension/research bridge as a
  normal JARVIS external browse request. The first Brain research tab is made
  visible in Edge/Chrome; the rest of the batch can work in the background.
- In External mode the visible countdown does NOT begin just because pairing
  says connected. It remains OPENING EDGE until a JARVIS-created research tab
  follows a result and returns a readable page. If that never succeeds, Learn
  Mode shows FAILED instead of consuming the requested learning time.
- Brain now prefers topics whose knowledge labels and searches are not already
  in its knowledge graph/session. It moves to new subjects before revisiting
  anything it already knows and finishes if no unseen topic remains.
- Browser pairing is persisted by the extension and refreshed with a 30-second
  background heartbeat so closing the extension popup does not unpair it.
- If a normal research page presents a CAPTCHA/human-verification interstitial,
  JARVIS does not try to defeat it. It marks that source blocked and switches
  to a readable public source/API. The countdown starts only after at least one
  source was actually read; if every source fails, the Brain clearly says FAILED.

LAB / 3D MODELS
---------------
- LAB is a top-level mode beside J.A.R.V.I.S., CHAT and BRAIN.
- You can now say things like "Jarvis, design me a 70 mm door stop" or type a
  design request in LAB. JARVIS turns supported benign requests into printable
  combinations of simple solid geometry, and there is an offline shape fallback
  if the AI planner is unavailable.
- Import STL or OBJ, orbit/zoom the preview, then change scale, X/Y/Z rotation
  and X/Y/Z position. Those transforms are baked into the STL handoff.
- Create Cube, Sphere, Cylinder, Cone, Torus, Wedge, and Ring models directly.
- Editing/tools include Undo, Redo, Duplicate, Clear, Mirror X/Y/Z, Center XY,
  Place on Bed, auto-fit to the A1 Mini envelope, X/Y/Z +90-degree rotations,
  half/double scale and transform reset.
- Inspection/tools include isometric/top/front/right views, grid toggle,
  wireframe toggle, STL export, PNG snapshot, copyable model stats, and an
  A1 Mini fit check.
- LAB shows approximate dimensions, triangle count, volume, surface area,
  filament grams, print time, material cost and A1 Mini fit. PLA/PETG/ABS-ASA/
  TPU density choices, layer presets and infill are included in the estimate.
- More than 35 LAB functions are wired to real controls or JARVIS commands;
  prompt design and many common edit/view/print tools can be voice-controlled.
  Example commands: "add a sphere", "mirror X", "fit this to A1 Mini",
  "top view", "export STL", "set infill to 20", and "print review".
- LAB shows approximate pre-slice dimensions, filament grams and print time.
  Bambu Studio is still the exact source of truth after it slices the model.
- PRINT opens a review first. SLICE IN BAMBU STUDIO sends the transformed STL
  to the installed Bambu Studio app. Verify the A1 Mini, plate and filament in
  its normal print review, then use Print Plate there. This build does not
  bypass Bambu Studio's final printer/plate confirmation.
- BRAIN and LAB include subtle UI motion and short interface sound cues.

IMPORTANT SAFETY/STARTUP CHANGE
-------------------------------
The JARVIS app does NOT add itself to Windows Startup and does NOT replace
Windows Explorer or the Windows shell. The startup restored here is the
on-screen JARVIS initialization sequence only.

ADMINISTRATOR MODE + CAMERA
---------------------------
- The GitHub-built JARVIS.exe now requests Windows administrator elevation each
  time it starts. Windows shows a UAC dialog and you can approve or reject it.
- This elevation can make desktop automation more reliable, but it deliberately
  does not disable Windows security/privacy controls or web verification.
- Camera access is a separate Windows privacy permission. Settings > Camera has
  a WINDOWS CAMERA PRIVACY button that opens the exact Windows permission page;
  allow camera access there, then press Restart camera inside JARVIS.

WHAT "APP" MEANS IN THIS VERSION
--------------------------------
JARVIS now runs in its own native Windows window using Edge WebView2. It does
not open the main interface as an Edge browser tab/window. GitHub then wraps
that app in a real Windows Installer (.msi), which installs JARVIS under
Program Files and creates a Start-menu entry plus an Installed Apps/uninstall
entry. The installer has its normal UAC prompt, and this V3.3.7 app also asks
for elevation each time J.A.R.V.I.S. itself is launched.

BUILD AND INSTALL IT — NO VISUAL STUDIO OR LOCAL PYTHON
-------------------------------------------------------
1. Make a NEW empty GitHub repository.
2. Upload EVERYTHING inside this folder. Keep the folders exactly as provided,
   including .github/workflows, browser_extension, installer, and tests.
3. Commit all of it to the main branch.
4. Open the Actions tab.
5. Open "Build JARVIS V3.3 Installed Windows App".
6. Click "Run workflow", choose main, then click the green Run workflow button.
7. Wait for the build to turn green.
8. Open the finished run and download JARVIS_V3_3_CLASSIC_APP.msi.
9. Double-click the MSI and install it.
10. Open J.A.R.V.I.S. from the Windows Start menu like a normal installed app.

The PC that RUNS the installed app does not need Visual Studio or Python.
Ollama is only required on the host PC providing the local model. Other people
can use the AI-only sharing link/code without installing Ollama on their PC.

Windows 11 already includes the Evergreen WebView2 Runtime. Most Windows 10
systems also already have it. If an older Windows 10 PC reports that WebView2
is missing, install Microsoft's Evergreen WebView2 Runtime once.

SETTINGS / WORKSPACE LAYOUT FIX
-------------------------------
Settings always keeps the compact 760 x 650 rectangle. Colors and Fonts do NOT
widen it. Only those two pages show a separate up/down arrow rail 12 px outside
the Settings rectangle; leaving those pages hides the rail. The scroll viewport
still uses the same native overflow-y:auto behavior as the other Settings pages.
Whole color/font cards are clickable and hover never applies a selection.

Chat uses the Settings button already built into its sidebar, so the duplicate
floating HUD gear is hidden while Chat is open. The JARVIS sidebar/banner now
starts at the very top of the window. LAB's model/print panels are moved below
the floating Settings gear so the gear is not covered.

ACCOUNT + OPTIONAL AZURE VOICE
------------------------------
- Settings now has an Account page, so login/create-account/sync/logout can be
  done without switching to Chat.
- Login is merge-first: existing local chats, memory and saved appearance/
  browsing choices are merged before the combined copy is synced.
- Personal learned information asks for account login only when signed out.
- The account service is hosted by the owner's JARVIS server on port 5005.
  Passwords are PBKDF2 hashed and sessions use random bearer tokens.
- Settings > Voice has an Azure section at the bottom. Azure is optional.
  Without it JARVIS keeps the built-in system voice.
- Azure keys are never saved in HTML, localStorage, GitHub source, or profile
  JSON. They are encrypted by Windows DPAPI in the JARVIS account database and
  the client can only see whether Azure voice is configured.
- Default Azure voice: en-US-RyanMultilingualNeural with British-English SSML.
  Andrew Multilingual and Brian Multilingual are selectable alternatives.
- If Azure synthesis fails, JARVIS automatically uses its built-in voice.

FILES / SETTINGS
----------------
The installed app contains the UI and support files. User-changing settings are stored in
the user's Windows profile so they survive app updates. The factory config in
this source package contains no personal API keys or passwords.
