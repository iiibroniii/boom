<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>rb27 modded</title>

    <base href="https://cdn.jsdelivr.net/gh/selenite-cc/selenite-old@9c743188888af0986c8c7b293dbac8f9e421a4ee/retrobowl/" />
    <link rel="icon" type="image/x-icon" href="retrobowl.ico" />

    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta http-equiv="pragma" content="no-cache" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0"
    />

    <style>
      /* Original GameMaker page layout, left untouched on purpose:
         the game works out where you click from the canvas position,
         so resizing or centering the canvas with CSS can break its buttons. */
      body {
        background: #000; color: #ccc;
        margin: 0; padding: 0; border: 0;
      }
      canvas {
        image-rendering: optimizeSpeed;
        -webkit-interpolation-mode: nearest-neighbor;
        -ms-touch-action: none;
        margin: 0; padding: 0; border: 0;
      }
      :-webkit-full-screen #canvas { width: 100%; height: 100%; }
      div.gm4html5_div_class { margin: 0; padding: 0; border: 0; }
      :-webkit-full-screen { width: 100%; height: 100%; }

      div.gm4html5_login {
        padding: 20px; position: absolute; border: solid 2px #000;
        background-color: #404040; color: #0f0; border-radius: 15px;
        box-shadow: #101010 20px 20px 40px;
      }
      div.gm4html5_cancel_button { float: right; }
      div.gm4html5_login_button  { float: left; }
      div.gm4html5_login_header  { text-align: center; }

      /* ================= MOD MENU ================= */
      #modToggle {
        position: fixed; left: 8px; bottom: 8px; z-index: 99999;
        display: flex; align-items: center; gap: 6px;
        background: linear-gradient(180deg, rgba(40,44,60,.9), rgba(22,24,34,.9));
        color: #e8ecff; border: 1px solid rgba(255,255,255,.14);
        border-radius: 999px; padding: 5px 12px 5px 9px;
        font: 700 11px/1 system-ui, sans-serif; letter-spacing: .8px;
        cursor: pointer; opacity: .5;
        box-shadow: 0 2px 8px rgba(0,0,0,.5);
        transition: opacity .15s, transform .1s, box-shadow .15s;
      }
      #modToggle::before {
        content: ""; width: 7px; height: 7px; border-radius: 50%;
        background: #4ade80; box-shadow: 0 0 6px #4ade80;
      }
      #modToggle:hover { opacity: 1; box-shadow: 0 3px 12px rgba(0,0,0,.65); }
      #modToggle:active { transform: scale(.95); }
      #modMenu {
        position: fixed; left: 8px; bottom: 44px; z-index: 99999;
        width: 340px; max-height: calc(100vh - 60px); overflow-y: auto;
        background: rgba(18,18,26,.97); color: #e6e6e6;
        border: 1px solid #444; border-radius: 10px;
        font: 13px/1.4 system-ui, sans-serif; display: none;
        box-shadow: 0 10px 30px rgba(0,0,0,.6);
      }
      #modMenu.open { display: block; }
      #modMenu header { padding: 10px 12px; font-weight: 700; letter-spacing: .5px; border-bottom: 1px solid #333; display: flex; justify-content: space-between; }
      #modMenu header span { font-weight: 400; color: #888; font-size: 11px; }
      #modMenu section { padding: 10px 12px; border-bottom: 1px solid #2a2a36; }
      #modMenu section:last-child { border-bottom: 0; }
      #modMenu h4 { margin: 0 0 8px; font-size: 11px; text-transform: uppercase; color: #8aa; letter-spacing: 1px; }
      #modMenu button, #modMenu input[type=number], #modMenu .filebtn {
        color: #eef0ff; border: 1px solid rgba(255,255,255,.12);
        border-radius: 8px; padding: 6px 11px; font: inherit; box-sizing: border-box;
      }
      #modMenu input[type=number] {
        background: rgba(0,0,0,.35); border-color: rgba(255,255,255,.16);
        transition: border-color .15s, box-shadow .15s;
      }
      #modMenu input[type=number]:focus {
        outline: none; border-color: #6d8cff; box-shadow: 0 0 0 3px rgba(109,140,255,.25);
      }
      #modMenu button, #modMenu .filebtn {
        background: linear-gradient(180deg, #343950, #262a3d);
        cursor: pointer; font-weight: 600; line-height: 1.2;
        box-shadow: 0 1px 0 rgba(255,255,255,.06) inset, 0 1px 3px rgba(0,0,0,.4);
        transition: background .15s, transform .08s, box-shadow .15s, border-color .15s;
      }
      #modMenu button:hover, #modMenu .filebtn:hover {
        background: linear-gradient(180deg, #41476a, #2f3450);
        border-color: rgba(255,255,255,.25);
      }
      #modMenu button:active, #modMenu .filebtn:active { transform: translateY(1px) scale(.98); box-shadow: none; }
      #modMenu button:focus-visible, #modMenu .filebtn:focus-within { outline: 2px solid #6d8cff; outline-offset: 2px; }
      #modMenu button.primary {
        background: linear-gradient(180deg, #2fa862, #1f7f47);
        border-color: #3ccf7a; font-weight: 700; width: 100%; padding: 9px 12px;
      }
      #modMenu button.primary:hover { background: linear-gradient(180deg, #38bd71, #249653); }
      #modMenu .row { display: flex; gap: 6px; margin-top: 6px; align-items: center; flex-wrap: wrap; }
      #modMenu .row > input[type=number] { flex: 1; min-width: 0; }
      #modMenu small { color: #888; display: block; margin-top: 6px; }
      .status { color: #fc6; margin-bottom: 6px; font-size: 12px; }
      .player { border: 1px solid #333; border-radius: 6px; padding: 6px 8px; margin-top: 6px; }
      .player .nm { font-weight: 700; display: flex; justify-content: space-between; }
      .player .nm span { color: #888; font-weight: 400; font-size: 11px; }
      .player .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4px 8px; margin-top: 4px; }
      .player label { display: flex; justify-content: space-between; align-items: center; gap: 6px; font-size: 12px; }
      .player input[type=number] { width: 62px; padding: 2px 4px !important; }

      /* toggles + sliders */
      #modMenu .tgl { display: flex; justify-content: space-between; align-items: center; gap: 10px; padding: 7px 0; cursor: pointer; }
      #modMenu .tgl > span { font-weight: 600; font-size: 13px; }
      #modMenu .tgl small { display: block; margin: 2px 0 0; font-weight: 400; font-size: 11px; line-height: 1.3; }
      #modMenu .tgl input[type=checkbox] {
        -webkit-appearance: none; appearance: none; flex: none; position: relative; cursor: pointer;
        width: 40px; height: 22px; border-radius: 999px; background: #3a3f55; border: 1px solid rgba(255,255,255,.15);
        transition: background .15s; margin: 0;
      }
      #modMenu .tgl input[type=checkbox]::after {
        content: ""; position: absolute; top: 2px; left: 2px; width: 16px; height: 16px;
        border-radius: 50%; background: #fff; transition: transform .15s;
      }
      #modMenu .tgl input[type=checkbox]:checked { background: #2fa862; }
      #modMenu .tgl input[type=checkbox]:checked::after { transform: translateX(18px); }
      #modMenu .tgl input[type=checkbox]:disabled { opacity: .35; cursor: not-allowed; }
      #modMenu .tgl input[type=checkbox]:focus-visible { outline: 2px solid #6d8cff; outline-offset: 2px; }
      #modMenu .sl { display: flex; align-items: center; gap: 8px; margin-top: 7px; font-size: 12px; }
      #modMenu .sl .l { width: 74px; flex: none; }
      #modMenu .sl input[type=range] { flex: 1; min-width: 0; accent-color: #6d8cff; }
      #modMenu .sl .v { width: 40px; flex: none; text-align: right; color: #9cb4ff; font-family: monospace; }

      #modError {
        position: fixed; left: 50%; top: 50%; transform: translate(-50%,-50%);
        z-index: 100000; max-width: 80vw; background: #2a0f0f; color: #fbb;
        border: 1px solid #a44; border-radius: 8px; padding: 14px 18px;
        font: 13px/1.5 monospace; display: none; white-space: pre-wrap;
      }
    </style>

    <script src="/js/all.js" onerror="void 0"></script>
  </head>

  <body>
    <div class="gm4html5_div_class" id="gm4html5_div_id">
      <img src="html5game/splash.png" id="GM4HTML5_loadingscreen" alt="GameMaker:HTML5 loading screen" style="display: none" />
      <canvas id="canvas" width="960" height="540">
        <p>Your browser doesn't support HTML5 canvas.</p>
      </canvas>
    </div>

    <div id="modError"></div>
    <button id="modToggle" title="Toggle mod menu (` or F2)">MODS</button>

    <div id="modMenu">
      <header>RB27 MODDED <span>press ` or F2</span></header>

      <section>
        <h4>Gameplay</h4>
        <div class="status" id="gStatus">Game is still loading...</div>
        <label class="tgl">
          <span>Catch every pass<small>Receivers grab anything near them. Defenders can't tip or intercept.</small></span>
          <input type="checkbox" id="gCatch" disabled />
        </label>
        <label class="tgl">
          <span>Stiff arm everyone<small>Your ball carrier stiff-arms every defender who touches him.</small></span>
          <input type="checkbox" id="gStiff" disabled />
        </label>
        <label class="tgl">
          <span>Untackable<small>Defenders can't bring down your ball carrier. Sacks still count.</small></span>
          <input type="checkbox" id="gUntack" disabled />
        </label>
        <label class="tgl">
          <span>I'm too fast<small>Everyone except the player with the ball moves slower.</small></span>
          <input type="checkbox" id="gSlow" disabled />
        </label>
        <div class="sl"><span class="l">Others' speed</span><input type="range" id="gSlowF" min="10" max="100" step="5" value="50" /><span class="v" id="gSlowFV">50%</span></div>
      </section>

      <section>
        <h4>Screen</h4>
        <div class="sl"><span class="l">Brightness</span><input type="range" id="vBri" min="50" max="150" value="100" /><span class="v" id="vBriV">100%</span></div>
        <div class="sl"><span class="l">Contrast</span><input type="range" id="vCon" min="50" max="150" value="100" /><span class="v" id="vConV">100%</span></div>
        <div class="sl"><span class="l">Color</span><input type="range" id="vSat" min="0" max="200" value="100" /><span class="v" id="vSatV">100%</span></div>
        <label class="tgl">
          <span>Smooth pixels<small>Blurs the pixel art slightly instead of sharp edges.</small></span>
          <input type="checkbox" id="vSmooth" />
        </label>
        <div class="row"><button id="vReset">Reset screen</button></div>
      </section>

      <section>
        <h4>Save editor</h4>
        <div class="status" id="sStatus">Open this menu after the game has saved at least once.</div>
        <div class="row">
          <button id="sFind">Find my save</button>
          <label class="filebtn">Load save file<input type="file" id="sFile" style="display:none" /></label>
          <button id="sDownload">Download</button>
        </div>

        <div id="sEditor" style="display:none">
          <div class="row">
            <span style="font-size:12px;width:80px">Coaching credits</span>
            <input type="number" id="sCoins" />
            <button id="sCoinsMax">999999</button>
          </div>

          <div class="row">
            <span style="font-size:12px">Set every player's speed / strength / skill / stamina to</span>
            <input type="number" id="sAllVal" value="10" min="1" max="10" style="max-width:60px" />
            <button id="sAllBtn">Set all</button>
          </div>

          <div id="sPlayers"></div>

          <div class="row">
            <button id="sApply" class="primary">Apply &amp; reload game</button>
          </div>
          <small>Applying writes the edited save back and reloads the page right away, so the game can't overwrite it. If the game doesn't show the changes, use <b>Download</b> and tell me what happened.</small>
        </div>
      </section>

      <section>
        <div class="row"><button id="mFull">Fullscreen</button></div>
      </section>
    </div>

    <!-- ================= GAMEPLAY PATCHES ================= -->
    <script>
      // PATCHES-START
      window.MOD = { catchAll: false, stiffAll: false, untackable: false, slowOn: false, slowF: 0.5, available: undefined, detail: "" };
      try {
        var _saved = JSON.parse(localStorage.getItem("rb27_mod") || "{}");
        MOD.catchAll = !!_saved.catchAll;
        MOD.stiffAll = !!_saved.stiffAll;
        MOD.untackable = !!_saved.untackable;
        MOD.slowOn = !!_saved.slowOn;
        if (typeof _saved.slowF === "number" && _saved.slowF >= 0.1 && _saved.slowF <= 1) MOD.slowF = _saved.slowF;
      } catch (e) {}

      // Each patch rewrites one spot in the game's own code. The game script is pinned to one
      // exact version, so the text is stable. A feature is only switched on if ALL of its
      // patches match exactly once; otherwise that feature stays off and the game is untouched.
      var MODON = "(window.MOD && window.MOD.catchAll)";
      var MODPATCHES = [
        // receivers: widen how far from the ball they can make a catch (defenders unchanged)
        { id: "catch range", feat: "catchAll",
          re: /(function _tv1\(_dm, _em\) \{\s*\{\s*if \(yyfgreater\(_dm\._S71, )20(\)\) \{)/,
          to: "$1((window.MOD && window.MOD.catchAll && _dm._K71) ? 40 : 20)$2" },
        // receivers: skip the "catch radius fail" check
        { id: "catch radius", feat: "catchAll",
          re: /if \(yyfgreater\(_dm\._S71, yyftime\(20, _Mm\(_Jv1\)\)\)\) \{(\s*\{\s*_Nm\(_dm, _em, "catch radius fail"\))/,
          to: "if (!" + MODON + " && yyfgreater(_dm._S71, yyftime(20, _Mm(_Jv1)))) {$1" },
        // receivers: defenders can't tip the ball away (low ball / pressure)
        { id: "catch tip", feat: "catchAll",
          re: /\(yyGetBool\(yyflessequal\(_Av1, 0\)\)\) \|\| \(yyGetBool\(!yyGetBool\(_Gv1\(_dm, _em\)\)\)\)/,
          to: "(yyGetBool(yyflessequal(_Av1, 0))) || " + MODON + " || (yyGetBool(!yyGetBool(_Gv1(_dm, _em))))" },
        // defenders: can't intercept
        { id: "no interception", feat: "catchAll",
          re: /if \(yyfgreater\(_dm\._S71, yyftime\(20, _Mm\(_Jv1\)\)\)\) \{(\s*)return false/,
          to: "if (" + MODON + " || yyfgreater(_dm._S71, yyftime(20, _Mm(_Jv1)))) {$1return false" },
        // ball carrier: stiff arm on every contact
        { id: "stiff arm", feat: "stiffAll",
          re: /\(yyGetBool\(yyfgreater\(_dm\._Gx1, 0\)\)\)\) \{(\s*\{\s*_AA\(_dm, _em, _Wm\(_dm, _em, "match_StiffArm"\)\))/,
          to: "(yyGetBool((window.MOD && window.MOD.stiffAll) || yyfgreater(_dm._Gx1, 0)))) {$1" },
        // untackable: the one place a tackle is completed. Skipped while a defender is holding
        // the ball carrier (never the QB, so sacks and the play clock still work normally)
        { id: "tackle", feat: "untackable",
          re: /;if \(\(yyGetBool\(\(yyGetBool\(yyfequal\(_Jm\(_dm, _em, _dm\._vv1\)\._4r, 1\)\)\) && \(yyGetBool\(!yyGetBool\(_Ko\(_dm, _em, true\)\)\)\)\)\) \|\|/,
          to: ";if (!(window.MOD && window.MOD.untackable && _Jm(_dm, _em, _F71)._J71 == _dm._vv1 && _Jm(_dm, _em, _dm._vv1)._4r != 1)) if ((yyGetBool((yyGetBool(yyfequal(_Jm(_dm, _em, _dm._vv1)._4r, 1))) && (yyGetBool(!yyGetBool(_Ko(_dm, _em, true)))))) ||" },
        // "I'm too fast": scale every player's movement except the ball carrier's
        { id: "slow factor", feat: "slowOn",
          re: /var _uk2 = 0\.75;/,
          to: "var _uk2 = 0.75; var _mf = (window.MOD && window.MOD.slowOn && _Jm(_dm, _em, _F71)._J71 != _dm.id) ? window.MOD.slowF : 1;" },
        { id: "slow x", feat: "slowOn",
          re: /yyftime\(yyftime\(_Mm\(_q81\(_dm\._I71\)\), _Mm\(_dm\._G71\)\), _Mm\(_dm\._Ex1\)\)/,
          to: "yyftime(yyftime(_Mm(_q81(_dm._I71)), _Mm(_dm._G71)), (_Mm(_dm._Ex1) * _mf))" },
        { id: "slow y", feat: "slowOn",
          re: /yyftime\(yyftime\(yyftime\(_Mm\(_r81\(_Mm\(-_Mm\(_dm\._I71\)\)\)\), _Mm\(_dm\._G71\)\), _Mm\(_dm\._Ex1\)\), _Mm\(_uk2\)\)/,
          to: "yyftime(yyftime(yyftime(_Mm(_r81(_Mm(-_Mm(_dm._I71)))), _Mm(_dm._G71)), (_Mm(_dm._Ex1) * _mf)), _Mm(_uk2))" }
      ];
      function applyPatches(code) {
        var counts = {}, feats = {}, detail = [];
        MODPATCHES.forEach(function (p) {
          var m = code.match(new RegExp(p.re.source, "g"));
          counts[p.id] = m ? m.length : 0;
          if (counts[p.id] !== 1) { feats[p.feat] = false; detail.push(p.id + " matched " + counts[p.id] + "x"); }
          else if (feats[p.feat] === undefined) feats[p.feat] = true;
        });
        MODPATCHES.forEach(function (p) {
          if (feats[p.feat]) code = code.replace(p.re, p.to);
        });
        return { code: code, available: { catchAll: !!feats.catchAll, stiffAll: !!feats.stiffAll, untackable: !!feats.untackable, slowOn: !!feats.slowOn }, detail: detail.join("; ") };
      }
      // PATCHES-END
    </script>

    <!-- Game loader: fetches the game, applies the patches, runs it; shows errors on screen -->
    <script>
      (function () {
        var errs = [];
        window.addEventListener("error", function (e) {
          errs.push((e.message || "error") + (e.filename ? " @ " + e.filename + ":" + e.lineno : ""));
        });
        var box = document.getElementById("modError");
        function showErr(msg) {
          box.style.display = "block";
          box.textContent = msg + (errs.length ? "\n\nErrors:\n- " + errs.slice(-5).join("\n- ") : "");
        }
        var scriptDone = false, started = false, pageDone = document.readyState === "complete";
        function start() {
          if (!scriptDone || !pageDone || started) return;
          started = true;
          if (typeof GameMaker_Init === "function") {
            try { GameMaker_Init(); } catch (e) { showErr("GameMaker_Init crashed: " + e); }
          } else {
            showErr("RetroBowl.js loaded but GameMaker_Init is not defined.");
          }
        }
        window.addEventListener("load", function () { pageDone = true; start(); });

        var SRC = "html5game/RetroBowl.js?WAEAC=1633155445";
        function loadPlain(why) {
          MOD.available = { catchAll: false, stiffAll: false, untackable: false, slowOn: false };
          if (why) MOD.detail = why;
          var s = document.createElement("script");
          s.src = SRC;
          s.onload = function () { scriptDone = true; start(); };
          s.onerror = function () { showErr("Could not load game file:\n" + s.src); };
          document.body.appendChild(s);
        }
        function loadPatched() {
          fetch(SRC)
            .then(function (r) { if (!r.ok) throw new Error("HTTP " + r.status); return r.text(); })
            .then(function (code) {
              var res = applyPatches(code);
              MOD.available = res.available; MOD.detail = res.detail;
              var s = document.createElement("script");
              s.textContent = res.code;
              document.body.appendChild(s);
              if (typeof GameMaker_Init !== "function") { loadPlain("patched game failed to start, loaded the normal one"); return; }
              scriptDone = true; start();
            })
            .catch(function (e) { loadPlain("couldn't fetch the game to patch it (" + e + ")"); });
        }
        // The game files live on a public CDN. If one host is blocked or down (school/work
        // networks, content blockers), try the same files from other hosts before giving up.
        var PIN = "selenite-cc/selenite-old";
        var REV = "9c743188888af0986c8c7b293dbac8f9e421a4ee";
        var HOSTS = window.MOD_HOSTS || [
          "https://cdn.jsdelivr.net/gh/" + PIN + "@" + REV + "/retrobowl/",
          "https://raw.githubusercontent.com/" + PIN + "/" + REV + "/retrobowl/",
          "https://rawcdn.githack.com/" + PIN + "/" + REV + "/retrobowl/"
        ];
        function probe(host, ok, fail) {
          var done = false, ctl = (typeof AbortController === "function") ? new AbortController() : null;
          var t = setTimeout(function () { if (!done) { done = true; if (ctl) ctl.abort(); fail(); } }, 8000);
          fetch(host + "retrobowl.ico", { cache: "no-store", signal: ctl ? ctl.signal : undefined })
            .then(function (r) { if (done) return; done = true; clearTimeout(t); r.ok ? ok() : fail(); })
            .catch(function () { if (done) return; done = true; clearTimeout(t); fail(); });
        }
        function pickHost(i, cb) {
          if (i >= HOSTS.length) { MOD.hostFail = true; return cb(); }
          probe(HOSTS[i], function () {
            var b = document.getElementsByTagName("base")[0];
            if (b) b.setAttribute("href", HOSTS[i]);
            MOD.host = HOSTS[i]; cb();
          }, function () { pickHost(i + 1, cb); });
        }
        if (typeof fetch === "function") pickHost(0, function () {
          if (MOD.hostFail) {
            showErr("Couldn't reach any of the servers that hold the game files:\n- " + HOSTS.join("\n- ") +
                    "\n\nThis usually means the network (school/work Wi-Fi) or a content blocker is blocking them. Try mobile data, another network, or turn off the blocker.");
            return;
          }
          loadPatched();
        });
        else loadPlain("this browser can't patch the game");
      })();
    </script>

    <script src="/html/settings/js/index.js" onerror="void 0"></script>

    <!-- ================= SAVE CODEC (no DOM use) ================= -->
    <script>
      // CODEC-START
      // A Retro Bowl save is an ini-style text file. Each player/team/etc. is one line,
      // key_N="HEXSTRING", where the hex is a small binary record:
      //   int32 version, int32 fieldCount, then per field:
      //   int32 1, int32 keyLen, key, int32 valueType, value
      //   type 0 = float64, type 1 = int32 len + string, type 13 = 8 raw bytes, type 5 = nothing
      function hexToBytes(h) {
        var b = new Uint8Array(h.length / 2);
        for (var i = 0; i < b.length; i++) b[i] = parseInt(h.substr(i * 2, 2), 16);
        return b;
      }
      function bytesToHex(b) {
        var s = "";
        for (var i = 0; i < b.length; i++) s += (b[i] < 16 ? "0" : "") + b[i].toString(16).toUpperCase();
        return s;
      }
      function parseRecord(hex) {
        var b = hexToBytes(hex), dv = new DataView(b.buffer), p = 0;
        function i32() { var v = dv.getInt32(p, true); p += 4; return v; }
        function str() {
          var n = i32(), s = "";
          for (var i = 0; i < n; i++) s += String.fromCharCode(b[p + i]);
          p += n; return s;
        }
        var ver = i32(), n = i32(), fields = [];
        for (var i = 0; i < n; i++) {
          if (i32() !== 1) throw new Error("bad key marker");
          var k = str(), t = i32(), v;
          if (t === 0) { v = dv.getFloat64(p, true); p += 8; }
          else if (t === 1) { v = str(); }
          else if (t === 13) { v = Array.prototype.slice.call(b, p, p + 8); p += 8; }
          else if (t === 5) { v = null; }
          else throw new Error("unknown value type " + t);
          fields.push({ k: k, t: t, v: v });
        }
        if (p !== b.length) throw new Error("trailing bytes");
        return { ver: ver, fields: fields };
      }
      function encodeRecord(rec) {
        var out = [];
        function i32(v) { var a = new Uint8Array(4); new DataView(a.buffer).setInt32(0, v, true); for (var i = 0; i < 4; i++) out.push(a[i]); }
        function f64(v) { var a = new Uint8Array(8); new DataView(a.buffer).setFloat64(0, v, true); for (var i = 0; i < 8; i++) out.push(a[i]); }
        function str(s) { i32(s.length); for (var i = 0; i < s.length; i++) out.push(s.charCodeAt(i) & 255); }
        i32(rec.ver); i32(rec.fields.length);
        rec.fields.forEach(function (f) {
          i32(1); str(f.k); i32(f.t);
          if (f.t === 0) f64(f.v);
          else if (f.t === 1) str(f.v);
          else if (f.t === 13) f.v.forEach(function (x) { out.push(x); });
        });
        return bytesToHex(out);
      }
      function getField(rec, k) {
        for (var i = 0; i < rec.fields.length; i++) if (rec.fields[i].k === k) return rec.fields[i];
        return null;
      }
      // returns {lines, index: {key: lineNumber}}
      function parseSave(text) {
        var lines = text.split(/\r?\n/), index = {};
        lines.forEach(function (ln, i) {
          var m = /^([A-Za-z0-9_]+)="/.exec(ln);
          if (m) index[m[1]] = i;
        });
        return { lines: lines, index: index, eol: /\r\n/.test(text) ? "\r\n" : "\n" };
      }
      function getValue(save, key) {
        var i = save.index[key];
        if (i === undefined) return null;
        var m = /^[A-Za-z0-9_]+="(.*)"\s*$/.exec(save.lines[i]);
        return m ? m[1] : null;
      }
      function setValue(save, key, val) {
        var i = save.index[key];
        if (i === undefined) throw new Error("missing key " + key);
        save.lines[i] = key + '="' + val + '"';
      }
      // CODEC-END
    </script>

    <!-- ================= MOD LOGIC ================= -->
    <script>
      (function () {
        var $ = function (id) { return document.getElementById(id); };
        var menu = $("modMenu");

        function toggle() {
          menu.classList.toggle("open");
          if (menu.classList.contains("open") && !state) findSave();
        }
        $("modToggle").addEventListener("click", toggle);
        // don't let the button keep keyboard focus, or Space/Enter in the game would re-trigger it
        $("modToggle").addEventListener("mousedown", function (e) { e.preventDefault(); });
        window.addEventListener("keydown", function (e) {
          if (e.key === "`" || e.key === "F2") { e.preventDefault(); toggle(); }
        });
        ["keydown", "keyup", "keypress"].forEach(function (t) {
          menu.addEventListener(t, function (e) { e.stopPropagation(); });
        });
        $("mFull").addEventListener("click", function () {
          var el = document.documentElement;
          if (document.fullscreenElement) document.exitFullscreen();
          else if (el.requestFullscreen) el.requestFullscreen();
          else if (el.webkitRequestFullscreen) el.webkitRequestFullscreen();
        });

        // ---------------- gameplay + screen settings (remembered between visits) ----------------
        var canvas = $("canvas");
        var prefs = { bri: 100, con: 100, sat: 100, smooth: false };
        try {
          var sv = JSON.parse(localStorage.getItem("rb27_mod") || "{}");
          ["bri", "con", "sat"].forEach(function (k) { if (typeof sv[k] === "number") prefs[k] = sv[k]; });
          prefs.smooth = !!sv.smooth;
        } catch (e) {}

        function savePrefs() {
          try {
            localStorage.setItem("rb27_mod", JSON.stringify({
              catchAll: MOD.catchAll, stiffAll: MOD.stiffAll, untackable: MOD.untackable, slowOn: MOD.slowOn, slowF: MOD.slowF,
              bri: prefs.bri, con: prefs.con, sat: prefs.sat, smooth: prefs.smooth
            }));
          } catch (e) {}
        }

        function refreshGameplay() {
          var a = MOD.available, st = $("gStatus");
          $("gCatch").disabled = !(a && a.catchAll);
          $("gStiff").disabled = !(a && a.stiffAll);
          $("gUntack").disabled = !(a && a.untackable);
          $("gSlow").disabled = !(a && a.slowOn);
          $("gSlowF").disabled = !(a && a.slowOn);
          $("gUntack").checked = !!(a && a.untackable && MOD.untackable);
          $("gSlow").checked = !!(a && a.slowOn && MOD.slowOn);
          $("gCatch").checked = !!(a && a.catchAll && MOD.catchAll);
          $("gStiff").checked = !!(a && a.stiffAll && MOD.stiffAll);
          if (a === undefined) st.textContent = "Game is still loading...";
          else if (a.catchAll && a.stiffAll && a.untackable && a.slowOn) st.textContent = "Ready. Changes take effect right away.";
          else st.textContent = "Not available in this copy of the game" + (MOD.detail ? " (" + MOD.detail + ")" : "") + ".";
        }
        $("gCatch").addEventListener("change", function (e) { MOD.catchAll = e.target.checked; savePrefs(); });
        $("gStiff").addEventListener("change", function (e) { MOD.stiffAll = e.target.checked; savePrefs(); });
        $("gUntack").addEventListener("change", function (e) { MOD.untackable = e.target.checked; savePrefs(); });
        $("gSlow").addEventListener("change", function (e) { MOD.slowOn = e.target.checked; savePrefs(); });
        $("gSlowF").addEventListener("input", function (e) {
          MOD.slowF = parseInt(e.target.value, 10) / 100;
          $("gSlowFV").textContent = e.target.value + "%"; savePrefs();
        });
        $("gSlowF").value = Math.round(MOD.slowF * 100); $("gSlowFV").textContent = Math.round(MOD.slowF * 100) + "%";
        setInterval(refreshGameplay, 1000);
        refreshGameplay();

        function applyScreen() {
          $("vBriV").textContent = prefs.bri + "%";
          $("vConV").textContent = prefs.con + "%";
          $("vSatV").textContent = prefs.sat + "%";
          var plain = prefs.bri === 100 && prefs.con === 100 && prefs.sat === 100;
          canvas.style.filter = plain ? "" : "brightness(" + prefs.bri + "%) contrast(" + prefs.con + "%) saturate(" + prefs.sat + "%)";
          canvas.style.imageRendering = prefs.smooth ? "auto" : "";
        }
        function syncScreenControls() {
          $("vBri").value = prefs.bri; $("vCon").value = prefs.con; $("vSat").value = prefs.sat;
          $("vSmooth").checked = prefs.smooth;
        }
        [["vBri", "bri"], ["vCon", "con"], ["vSat", "sat"]].forEach(function (p) {
          $(p[0]).addEventListener("input", function (e) { prefs[p[1]] = parseInt(e.target.value, 10); applyScreen(); savePrefs(); });
        });
        $("vSmooth").addEventListener("change", function (e) { prefs.smooth = e.target.checked; applyScreen(); savePrefs(); });
        $("vReset").addEventListener("click", function () {
          prefs.bri = prefs.con = prefs.sat = 100; prefs.smooth = false;
          syncScreenControls(); applyScreen(); savePrefs();
        });
        syncScreenControls(); applyScreen();

        // ---------------- save editor ----------------
        var STATS = ["speed", "strength", "skill", "stamina"];
        var EXTRA = [["attitude", "attitude"], ["condition", "condition"]];
        var state = null; // { source, key, save, players:[{lineKey, rec}] }

        function say(t) { $("sStatus").textContent = t; }

        function load(text, source, key) {
          var save = parseSave(text);
          if (save.index["roster"] === undefined) { say("That doesn't look like a Retro Bowl save (no roster)."); return false; }
          var count = parseInt(getValue(save, "roster"), 10) || 0, players = [];
          try {
            for (var i = 0; i < count; i++) {
              var lk = "roster_" + i, hex = getValue(save, lk);
              if (!hex) continue;
              players.push({ lineKey: lk, rec: parseRecord(hex) });
            }
          } catch (e) { say("Couldn't read the roster: " + e.message); return false; }
          state = { source: source, key: key, save: save, players: players };
          render();
          return true;
        }

        function findSave() {
          var found = null;
          try {
            for (var i = 0; i < localStorage.length; i++) {
              var k = localStorage.key(i), v = localStorage.getItem(k);
              if (v && v.indexOf("[savegame]") >= 0 && v.indexOf("roster_0=") >= 0) { found = { k: k, v: v }; break; }
            }
          } catch (e) {}
          if (!found) {
            state = null; $("sEditor").style.display = "none";
            say("No save found in this browser yet. Play until the game saves once, or use 'Load save file'.");
            return;
          }
          if (load(found.v, "browser", found.k)) say("Loaded your save from this browser (" + state.players.length + " players).");
        }

        function num(rec, k) { var f = getField(rec, k); return f ? f.v : 0; }
        function setNum(rec, k, v) { var f = getField(rec, k); if (f && f.t === 0) f.v = v; }

        function setStat(rec, k, v) {
          setNum(rec, k, v);
          var mx = getField(rec, "max_" + k);
          if (mx && mx.t === 0 && mx.v < v) mx.v = v; // keep the cap at or above the stat
        }

        function render() {
          $("sEditor").style.display = "block";
          $("sCoins").value = getValue(state.save, "coach_credit");
          var box = $("sPlayers"); box.innerHTML = "";
          state.players.forEach(function (pl) {
            var rec = pl.rec, d = document.createElement("div");
            d.className = "player";
            var nm = getField(rec, "fname").v + " " + getField(rec, "lname").v;
            var html = '<div class="nm">' + nm.replace(/</g, "&lt;") + '<span>pos ' + num(rec, "position") + ' &middot; age ' + num(rec, "age") + '</span></div><div class="grid">';
            STATS.forEach(function (k) { html += '<label>' + k + '<input type="number" data-k="' + k + '" data-s="1"></label>'; });
            EXTRA.forEach(function (e) { html += '<label>' + e[1] + '<input type="number" data-k="' + e[0] + '"></label>'; });
            d.innerHTML = html + "</div>";
            d.querySelectorAll("input").forEach(function (inp) {
              inp.value = num(rec, inp.dataset.k);
              inp.addEventListener("change", function () {
                var v = parseFloat(inp.value);
                if (isNaN(v)) return;
                if (inp.dataset.s) setStat(rec, inp.dataset.k, v); else setNum(rec, inp.dataset.k, v);
              });
            });
            box.appendChild(d);
          });
        }

        function buildText() {
          var save = state.save;
          var c = parseFloat($("sCoins").value);
          if (!isNaN(c)) setValue(save, "coach_credit", String(Math.round(c)));
          state.players.forEach(function (pl) { setValue(save, pl.lineKey, encodeRecord(pl.rec)); });
          return save.lines.join(save.eol);
        }

        $("sFind").addEventListener("click", findSave);
        $("sFile").addEventListener("change", function (e) {
          var f = e.target.files[0]; if (!f) return;
          var r = new FileReader();
          r.onload = function () { if (load(String(r.result), "file", null)) say("Loaded " + f.name + " (" + state.players.length + " players)."); };
          r.readAsText(f, "latin1"); e.target.value = "";
        });
        $("sCoinsMax").addEventListener("click", function () { $("sCoins").value = 999999; });
        $("sAllBtn").addEventListener("click", function () {
          var v = parseFloat($("sAllVal").value);
          if (isNaN(v) || !state) return;
          state.players.forEach(function (pl) { STATS.forEach(function (k) { setStat(pl.rec, k, v); }); });
          render(); say("All " + state.players.length + " players set to " + v + ". Press Apply to save it.");
        });
        $("sDownload").addEventListener("click", function () {
          if (!state) { say("Nothing loaded yet."); return; }
          var a = document.createElement("a");
          a.href = URL.createObjectURL(new Blob([buildText()], { type: "text/plain" }));
          a.download = "retrobowl-save-modded.txt"; a.click();
          setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
        });
        $("sApply").addEventListener("click", function () {
          if (!state) { say("Nothing loaded yet."); return; }
          var text = buildText();
          if (state.source !== "browser") { say("This save came from a file, so it can't be applied here. Press Download instead."); return; }
          try { localStorage.setItem(state.key, text); } catch (e) { say("Couldn't write the save: " + e.message); return; }
          location.reload();
        });
      })();
    </script>
  </body>
</html>
