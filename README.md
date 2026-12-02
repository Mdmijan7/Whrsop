name: Build David APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.4
      - name: Create all project files
        run: |
          mkdir -p app/src/main/java/com/minibrowser/app app/src/main/assets
          cat > settings.gradle <<'EOF_DAVID'
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories {
                  google()
                  mavenCentral()
              }
          }
          rootProject.name = "David"
          include ':app'
          EOF_DAVID
          cat > build.gradle <<'EOF_DAVID'
          plugins {
              id 'com.android.application' version '8.1.4' apply false
              id 'org.jetbrains.kotlin.android' version '1.9.10' apply false
          }
          EOF_DAVID
          cat > gradle.properties <<'EOF_DAVID'
          org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
          android.useAndroidX=true
          kotlin.code.style=official
          EOF_DAVID
          cat > app/build.gradle <<'EOF_DAVID'
          plugins {
              id 'com.android.application'
              id 'org.jetbrains.kotlin.android'
          }

          android {
              namespace 'com.minibrowser.app'
              compileSdk 34

              defaultConfig {
                  applicationId "com.minibrowser.app"
                  minSdk 24
                  targetSdk 33
                  versionCode 2
                  versionName "1.1"
              }

              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
              kotlinOptions {
                  jvmTarget = '17'
              }
          }

          dependencies {
              implementation 'androidx.webkit:webkit:1.8.0'
          }
          EOF_DAVID
          cat > app/src/main/AndroidManifest.xml <<'EOF_DAVID'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <uses-permission android:name="android.permission.INTERNET" />
              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

              <application
                  android:label="David"
                  android:theme="@android:style/Theme.Material.Light.NoActionBar"
                  android:usesCleartextTraffic="true">

                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>

                  <service
                      android:name=".FloatService"
                      android:exported="false" />
              </application>
          </manifest>
          EOF_DAVID
          cat > app/src/main/assets/ad.html <<'EOF_DAVID'
          <!DOCTYPE html>
          <html>
          <head>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width, initial-scale=1">
          <style>
            html, body { margin: 0; padding: 0; height: 100%; background: #ffffff; }
            .ad {
              display: flex; align-items: center; justify-content: center;
              height: 100%; background: #eef3fb; color: #555;
              font-family: sans-serif; font-size: 15px; text-align: center;
            }
          </style>
          </head>
          <body>
          <div class="ad">Ad</div>
          </body>
          </html>
          EOF_DAVID
          cat > app/src/main/java/com/minibrowser/app/MainActivity.kt <<'EOF_DAVID'
          package com.minibrowser.app

          import android.Manifest
          import android.app.Activity
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.net.Uri
          import android.os.Build
          import android.os.Bundle
          import android.provider.Settings
          import android.view.Gravity
          import android.widget.Button
          import android.widget.LinearLayout
          import android.widget.TextView
          import android.widget.Toast
          import android.webkit.WebResourceRequest
          import android.webkit.WebView
          import android.webkit.WebViewClient

          class MainActivity : Activity() {

              // এডের জায়গার উচ্চতা (dp)
              private val AD_HEIGHT_DP = 250
              private lateinit var adWeb: WebView

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)

                  if (Build.VERSION.SDK_INT >= 33 &&
                      checkSelfPermission(Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED
                  ) {
                      requestPermissions(arrayOf(Manifest.permission.POST_NOTIFICATIONS), 1)
                  }

                  val pad = (24 * resources.displayMetrics.density).toInt()

                  val layout = LinearLayout(this)
                  layout.orientation = LinearLayout.VERTICAL
                  layout.gravity = Gravity.CENTER
                  layout.setPadding(pad, pad, pad, pad)

                  val info = TextView(this)
                  info.text = "David\n\nএই অ্যাপ চালু করলে স্ক্রিনের ওপর একটা ছোট ভাসমান ব্রাউজার আসবে।\n" +
                          "প্রথমবার \"অন্য অ্যাপের ওপরে দেখান\" পারমিশন দিতে হবে।"
                  info.textSize = 16f
                  info.gravity = Gravity.CENTER
                  layout.addView(info)

                  val start = Button(this)
                  start.text = "ভাসমান ব্রাউজার চালু করুন"
                  start.setOnClickListener {
                      if (!Settings.canDrawOverlays(this)) {
                          Toast.makeText(this, "পারমিশন চালু করে ফিরে এসে আবার বাটনে চাপুন", Toast.LENGTH_LONG).show()
                          startActivity(
                              Intent(
                                  Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                                  Uri.parse("package:$packageName")
                              )
                          )
                      } else {
                          val i = Intent(this, FloatService::class.java)
                          if (Build.VERSION.SDK_INT >= 26) startForegroundService(i) else startService(i)
                          finish()
                      }
                  }
                  layout.addView(start)

                  val stop = Button(this)
                  stop.text = "বন্ধ করুন"
                  stop.setOnClickListener {
                      stopService(Intent(this, FloatService::class.java))
                  }
                  layout.addView(stop)

                  // ---------- Ad (smartlink) ----------
                  adWeb = WebView(this)
                  adWeb.settings.javaScriptEnabled = true
                  adWeb.settings.domStorageEnabled = true
                  adWeb.webViewClient = object : WebViewClient() {
                      override fun shouldOverrideUrlLoading(view: WebView?, request: WebResourceRequest?): Boolean {
                          if (request == null) return false
                          val u = request.url
                          if (request.hasGesture() && request.isForMainFrame && (u.scheme == "http" || u.scheme == "https")) {
                              try {
                                  startActivity(Intent(Intent.ACTION_VIEW, u))
                              } catch (e: Exception) {
                              }
                              return true
                          }
                          return false
                      }
                  }
                  adWeb.loadUrl("https://auctionr.org/4/a15f19fd4550a2d773a7e02660bd9f13")

                  val adHeight = (AD_HEIGHT_DP * resources.displayMetrics.density).toInt()
                  val outer = LinearLayout(this)
                  outer.orientation = LinearLayout.VERTICAL
                  outer.addView(layout, LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, 0, 1f))
                  outer.addView(adWeb, LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, adHeight))
                  setContentView(outer)
              }

              override fun onDestroy() {
                  super.onDestroy()
                  try {
                      adWeb.destroy()
                  } catch (e: Exception) {
                  }
              }
          }
          EOF_DAVID
          cat > app/src/main/java/com/minibrowser/app/FloatService.kt <<'EOF_DAVID'
          package com.minibrowser.app

          import android.annotation.SuppressLint
          import android.app.Notification
          import android.app.NotificationChannel
          import android.app.NotificationManager
          import android.app.Service
          import android.content.Context
          import android.content.Intent
          import android.content.pm.ActivityInfo
          import android.graphics.Canvas
          import android.graphics.Color
          import android.graphics.Paint
          import android.graphics.Path
          import android.graphics.PixelFormat
          import android.graphics.Typeface
          import android.graphics.drawable.GradientDrawable
          import android.os.Build
          import android.os.IBinder
          import android.os.SystemClock
          import android.text.InputType
          import android.text.TextUtils
          import android.view.Gravity
          import android.view.MotionEvent
          import android.view.View
          import android.view.ViewGroup
          import android.view.WindowManager
          import android.view.inputmethod.EditorInfo
          import android.view.inputmethod.InputMethodManager
          import android.webkit.WebChromeClient
          import android.webkit.WebResourceRequest
          import android.webkit.WebView
          import android.webkit.WebViewClient
          import android.widget.Button
          import android.widget.EditText
          import android.widget.FrameLayout
          import android.widget.LinearLayout
          import android.widget.ScrollView
          import android.widget.TextView
          import android.widget.Toast
          import androidx.webkit.ProxyConfig
          import androidx.webkit.ProxyController
          import androidx.webkit.WebViewFeature
          import org.json.JSONArray
          import org.json.JSONObject
          import kotlin.math.abs

          class FloatService : Service() {

              private val MATCH = ViewGroup.LayoutParams.MATCH_PARENT
              private val F_BASE = WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL or
                      WindowManager.LayoutParams.FLAG_HARDWARE_ACCELERATED
              private val F_NOFOCUS = F_BASE or WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE
              private val DESKTOP_UA = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 " +
                      "(KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"

              // ===== উপরের এড (এখানে আপনার এডের HTML) =====
              private val AD_HTML = """
          <html><head><meta name="viewport" content="width=device-width, initial-scale=1">
          <style>html,body{margin:0;padding:0;background:#ffffff}</style></head><body>
          <a href="https://asiafilm.org/4/6f1f9401153140fa21b8c9e92f5d1831" target="_blank">
            <div style="background:#222;color:#fff;padding:14px;text-align:center;border-radius:8px">
              Sponsored – এখানে ক্লিক করুন
            </div>
          </a>
          </body></html>
          """

              private lateinit var wm: WindowManager
              private lateinit var root: FrameLayout
              private lateinit var inner: LinearLayout
              private lateinit var content: FrameLayout
              private lateinit var web: WebView
              private lateinit var adStrip: WebView
              private lateinit var urlBar: EditText
              private lateinit var cursor: CursorView
              private lateinit var pad: FrameLayout
              private lateinit var panel: LinearLayout
              private lateinit var handle: HandleView
              private lateinit var exitFs: TextView
              private lateinit var bubble: TextView
              private lateinit var kbBtn: TextView
              private lateinit var mouseBtn: TextView
              private lateinit var pcBtn: TextView
              private lateinit var vpnBtn: TextView
              private lateinit var params: WindowManager.LayoutParams
              private lateinit var bParams: WindowManager.LayoutParams

              private var ready = false
              private var rootShown = false
              private var bubbleShown = false
              private var kbOn = false
              private var mouseOn = false
              private var desktop = false
              private var vpnOn = false

              // fullscreen video state
              private var customView: View? = null
              private var customCb: WebChromeClient.CustomViewCallback? = null
              private var fullOn = false
              private var savedW = 0
              private var savedH = 0
              private var savedX = 0
              private var savedY = 0

              // mini mouse state
              private var cx = 0f
              private var cy = 0f
              private var lx = 0f
              private var ly = 0f
              private var lax = 0f
              private var lay = 0f
              private var moveSum = 0f
              private var downT = 0L

              private val prefs by lazy { getSharedPreferences("david", Context.MODE_PRIVATE) }

              override fun onBind(intent: Intent?): IBinder? = null

              override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
                  startAsForeground()
                  if (!ready) {
                      ready = true
                      buildUi()
                  }
                  return START_STICKY
              }

              private fun startAsForeground() {
                  val channelId = "mini_browser"
                  if (Build.VERSION.SDK_INT >= 26) {
                      val nm = getSystemService(NotificationManager::class.java)
                      nm.createNotificationChannel(
                          NotificationChannel(channelId, "David", NotificationManager.IMPORTANCE_LOW)
                      )
                  }
                  val builder = if (Build.VERSION.SDK_INT >= 26) Notification.Builder(this, channelId)
                  else Notification.Builder(this)
                  val n = builder
                      .setSmallIcon(android.R.drawable.ic_menu_view)
                      .setContentTitle("David চলছে")
                      .build()
                  startForeground(1, n)
              }

              private fun dp(v: Int): Int = (v * resources.displayMetrics.density).toInt()

              private fun btn(label: String, widthDp: Int, color: Int, onClick: () -> Unit): TextView {
                  val t = TextView(this)
                  t.text = label
                  t.setTextColor(color)
                  t.textSize = 16f
                  t.gravity = Gravity.CENTER
                  t.layoutParams = LinearLayout.LayoutParams(dp(widthDp), MATCH)
                  t.setOnClickListener { onClick() }
                  return t
              }

              private fun toolBtn(label: String, onClick: () -> Unit): TextView {
                  val t = TextView(this)
                  t.text = label
                  t.setTextColor(Color.parseColor("#333333"))
                  t.textSize = 13f
                  t.typeface = Typeface.DEFAULT_BOLD
                  t.gravity = Gravity.CENTER
                  t.layoutParams = LinearLayout.LayoutParams(0, MATCH, 1f)
                  t.setOnClickListener { onClick() }
                  return t
              }

              @SuppressLint("ClickableViewAccessibility", "SetJavaScriptEnabled")
              private fun buildUi() {
                  wm = getSystemService(Context.WINDOW_SERVICE) as WindowManager
                  val sw = resources.displayMetrics.widthPixels
                  val sh = resources.displayMetrics.heightPixels
                  val type = if (Build.VERSION.SDK_INT >= 26) WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY
                  else WindowManager.LayoutParams.TYPE_PHONE

                  params = WindowManager.LayoutParams(
                      (sw * 0.92).toInt(), (sh * 0.72).toInt(), type, F_NOFOCUS, PixelFormat.TRANSLUCENT
                  )
                  params.gravity = Gravity.TOP or Gravity.START
                  params.x = (sw * 0.04).toInt()
                  params.y = dp(60)

                  // ---------- root window ----------
                  root = FrameLayout(this)
                  val bg = GradientDrawable()
                  bg.setColor(Color.WHITE)
                  bg.cornerRadius = dp(12).toFloat()
                  bg.setStroke(dp(2), Color.parseColor("#1565C0"))
                  root.background = bg
                  root.clipToOutline = true

                  inner = LinearLayout(this)
                  inner.orientation = LinearLayout.VERTICAL
                  root.addView(inner, FrameLayout.LayoutParams(MATCH, MATCH))

                  // ---------- top ad strip ----------
                  adStrip = WebView(this)
                  adStrip.settings.javaScriptEnabled = true
                  adStrip.settings.domStorageEnabled = true
                  adStrip.webViewClient = object : WebViewClient() {
                      override fun shouldOverrideUrlLoading(view: WebView?, request: WebResourceRequest?): Boolean {
                          if (request == null) return false
                          val u = request.url
                          if (u.scheme == "http" || u.scheme == "https") {
                              web.loadUrl(u.toString())
                              return true
                          }
                          return false
                      }
                  }
                  adStrip.loadDataWithBaseURL("https://asiafilm.org/", AD_HTML, "text/html", "utf-8", null)
                  inner.addView(adStrip, LinearLayout.LayoutParams(MATCH, dp(56)))

                  // ---------- title bar (drag to move) ----------
                  val title = LinearLayout(this)
                  title.orientation = LinearLayout.HORIZONTAL
                  title.setBackgroundColor(Color.parseColor("#1565C0"))

                  val label = TextView(this)
                  label.text = "David"
                  label.setTextColor(Color.WHITE)
                  label.textSize = 14f
                  label.typeface = Typeface.DEFAULT_BOLD
                  label.gravity = Gravity.CENTER_VERTICAL
                  label.setPadding(dp(10), 0, 0, 0)
                  title.addView(label, LinearLayout.LayoutParams(0, MATCH, 1f))

                  mouseBtn = btn("🖱️", 40, Color.WHITE) { setMouse(!mouseOn) }
                  kbBtn = btn("⌨️", 40, Color.WHITE) { setFocusable(!kbOn) }
                  title.addView(mouseBtn)
                  title.addView(kbBtn)
                  title.addView(btn("—", 40, Color.WHITE) { minimize() })
                  title.addView(btn("✕", 40, Color.WHITE) { stopSelf() })
                  inner.addView(title, LinearLayout.LayoutParams(MATCH, dp(36)))

                  var sx = 0
                  var sy = 0
                  var tx = 0f
                  var ty = 0f
                  title.setOnTouchListener { _, e ->
                      when (e.actionMasked) {
                          MotionEvent.ACTION_DOWN -> {
                              sx = params.x; sy = params.y; tx = e.rawX; ty = e.rawY
                          }
                          MotionEvent.ACTION_MOVE -> {
                              params.x = sx + (e.rawX - tx).toInt()
                              params.y = sy + (e.rawY - ty).toInt()
                              wm.updateViewLayout(root, params)
                          }
                      }
                      true
                  }

                  // ---------- toolbar ----------
                  val bar = LinearLayout(this)
                  bar.orientation = LinearLayout.HORIZONTAL
                  bar.setBackgroundColor(Color.parseColor("#F1F3F4"))
                  val dark = Color.parseColor("#333333")
                  bar.addView(btn("◀", 34, dark) { if (web.canGoBack()) web.goBack() })
                  bar.addView(btn("▶", 34, dark) { if (web.canGoForward()) web.goForward() })
                  bar.addView(btn("↻", 34, dark) { web.reload() })
                  pcBtn = btn("PC", 38, dark) { togglePc() }
                  pcBtn.textSize = 12f
                  pcBtn.typeface = Typeface.DEFAULT_BOLD
                  bar.addView(pcBtn)

                  urlBar = EditText(this)
                  urlBar.setSingleLine(true)
                  urlBar.textSize = 13f
                  urlBar.setTextColor(Color.BLACK)
                  urlBar.setHintTextColor(Color.GRAY)
                  urlBar.hint = "খুঁজুন বা ঠিকানা লিখুন"
                  urlBar.imeOptions = EditorInfo.IME_ACTION_GO
                  urlBar.inputType = InputType.TYPE_CLASS_TEXT or InputType.TYPE_TEXT_VARIATION_URI
                  urlBar.setSelectAllOnFocus(true)
                  urlBar.setPadding(dp(10), 0, dp(10), 0)
                  val ub = GradientDrawable()
                  ub.setColor(Color.WHITE)
                  ub.cornerRadius = dp(16).toFloat()
                  ub.setStroke(1, Color.LTGRAY)
                  urlBar.background = ub
                  val ulp = LinearLayout.LayoutParams(0, MATCH, 1f)
                  ulp.setMargins(dp(4), dp(5), dp(4), dp(5))
                  bar.addView(urlBar, ulp)
                  inner.addView(bar, LinearLayout.LayoutParams(MATCH, dp(40)))

                  urlBar.setOnEditorActionListener { v, _, _ ->
                      loadText(v.text.toString())
                      setFocusable(false)
                      true
                  }
                  typable(urlBar)

                  // ---------- tools row (history / vpn) ----------
                  val tools = LinearLayout(this)
                  tools.orientation = LinearLayout.HORIZONTAL
                  tools.setBackgroundColor(Color.parseColor("#E8EAED"))
                  tools.addView(toolBtn("🕘 ইতিহাস") { showHistory() })
                  vpnBtn = toolBtn("🛡 VPN: বন্ধ") { showVpn() }
                  tools.addView(vpnBtn)
                  inner.addView(tools, LinearLayout.LayoutParams(MATCH, dp(34)))

                  // ---------- browser + panel + cursor ----------
                  content = FrameLayout(this)
                  web = WebView(this)
                  val s = web.settings
                  s.javaScriptEnabled = true
                  s.domStorageEnabled = true
                  s.useWideViewPort = true
                  s.loadWithOverviewMode = true
                  s.setSupportZoom(true)
                  s.builtInZoomControls = true
                  s.displayZoomControls = false
                  s.mediaPlaybackRequiresUserGesture = false
                  web.webViewClient = object : WebViewClient() {
                      override fun onPageFinished(view: WebView?, url: String?) {
                          if (!urlBar.hasFocus() && url != null) urlBar.setText(url)
                          addHistory(view?.title, url)
                      }
                  }
                  web.webChromeClient = object : WebChromeClient() {
                      override fun onShowCustomView(view: View?, callback: CustomViewCallback?) {
                          if (view == null || customView != null) {
                              callback?.onCustomViewHidden()
                              return
                          }
                          customView = view
                          customCb = callback
                          enterFull(view)
                      }

                      override fun onHideCustomView() {
                          exitFull()
                      }
                  }
                  content.addView(web, FrameLayout.LayoutParams(MATCH, MATCH))

                  panel = LinearLayout(this)
                  panel.orientation = LinearLayout.VERTICAL
                  panel.setBackgroundColor(Color.WHITE)
                  panel.visibility = View.GONE
                  panel.isClickable = true
                  content.addView(panel, FrameLayout.LayoutParams(MATCH, MATCH))

                  cursor = CursorView(this)
                  cursor.visibility = View.GONE
                  content.addView(cursor, FrameLayout.LayoutParams(dp(22), dp(30)))
                  inner.addView(content, LinearLayout.LayoutParams(MATCH, 0, 1f))

                  // ---------- touchpad ----------
                  pad = FrameLayout(this)
                  pad.setBackgroundColor(Color.parseColor("#DDE3EA"))
                  pad.visibility = View.GONE
                  val hint = TextView(this)
                  hint.text = "টাচপ্যাড\nআঙুল সরান = মাউস নড়বে • ট্যাপ = ক্লিক • দুই আঙুল = স্ক্রল"
                  hint.textSize = 11f
                  hint.setTextColor(Color.GRAY)
                  hint.gravity = Gravity.CENTER
                  pad.addView(hint, FrameLayout.LayoutParams(MATCH, MATCH))
                  inner.addView(pad, LinearLayout.LayoutParams(MATCH, dp(100)))
                  setupPad()

                  // ---------- resize handle (bottom-right corner) ----------
                  handle = HandleView(this)
                  root.addView(handle, FrameLayout.LayoutParams(dp(36), dp(36), Gravity.BOTTOM or Gravity.END))
                  var rw = 0
                  var rh = 0
                  var rx = 0f
                  var ry = 0f
                  handle.setOnTouchListener { _, e ->
                      when (e.actionMasked) {
                          MotionEvent.ACTION_DOWN -> {
                              rw = params.width; rh = params.height; rx = e.rawX; ry = e.rawY
                          }
                          MotionEvent.ACTION_MOVE -> {
                              params.width = (rw + (e.rawX - rx)).toInt().coerceIn(dp(240), sw)
                              params.height = (rh + (e.rawY - ry)).toInt().coerceIn(dp(240), sh)
                              wm.updateViewLayout(root, params)
                          }
                      }
                      true
                  }

                  // ---------- fullscreen exit button ----------
                  exitFs = TextView(this)
                  exitFs.text = "✕"
                  exitFs.textSize = 18f
                  exitFs.setTextColor(Color.WHITE)
                  exitFs.gravity = Gravity.CENTER
                  val eb = GradientDrawable()
                  eb.shape = GradientDrawable.OVAL
                  eb.setColor(Color.parseColor("#99000000"))
                  exitFs.background = eb
                  exitFs.setOnClickListener { exitFull() }

                  wm.addView(root, params)
                  rootShown = true

                  // ---------- minimized bubble ----------
                  bubble = TextView(this)
                  bubble.text = "🌐"
                  bubble.textSize = 24f
                  bubble.gravity = Gravity.CENTER
                  val bb = GradientDrawable()
                  bb.shape = GradientDrawable.OVAL
                  bb.setColor(Color.parseColor("#1565C0"))
                  bubble.background = bb
                  bParams = WindowManager.LayoutParams(dp(52), dp(52), type, F_NOFOCUS, PixelFormat.TRANSLUCENT)
                  bParams.gravity = Gravity.TOP or Gravity.START
                  bParams.x = dp(10)
                  bParams.y = dp(150)

                  var bsx = 0
                  var bsy = 0
                  var btx = 0f
                  var bty = 0f
                  var bMoved = false
                  bubble.setOnTouchListener { _, e ->
                      when (e.actionMasked) {
                          MotionEvent.ACTION_DOWN -> {
                              bsx = bParams.x; bsy = bParams.y; btx = e.rawX; bty = e.rawY; bMoved = false
                          }
                          MotionEvent.ACTION_MOVE -> {
                              val dx = e.rawX - btx
                              val dy = e.rawY - bty
                              if (abs(dx) + abs(dy) > dp(8)) bMoved = true
                              if (bMoved) {
                                  bParams.x = bsx + dx.toInt()
                                  bParams.y = bsy + dy.toInt()
                                  wm.updateViewLayout(bubble, bParams)
                              }
                          }
                          MotionEvent.ACTION_UP -> {
                              if (!bMoved) restore()
                          }
                      }
                      true
                  }

                  if (prefs.getBoolean("vpn_on", false)) applyProxy()
                  web.loadUrl("https://www.google.com")
              }

              // ---------- typing helper (window needs focus for keyboard) ----------
              @SuppressLint("ClickableViewAccessibility")
              private fun typable(et: EditText) {
                  et.setOnTouchListener { v, e ->
                      if (e.action == MotionEvent.ACTION_DOWN && !kbOn) {
                          setFocusable(true)
                          v.postDelayed({
                              v.requestFocus()
                              val imm = getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
                              imm.showSoftInput(v, InputMethodManager.SHOW_IMPLICIT)
                          }, 250)
                      }
                      false
                  }
              }

              // ---------- browsing ----------
              private fun loadText(text: String) {
                  val t = text.trim()
                  if (t.isEmpty()) return
                  val url = when {
                      t.startsWith("http://") || t.startsWith("https://") -> t
                      t.contains(".") && !t.contains(" ") -> "https://$t"
                      else -> "https://www.google.com/search?q=" + java.net.URLEncoder.encode(t, "UTF-8")
                  }
                  web.loadUrl(url)
              }

              // ---------- window flags ----------
              private fun applyFlags() {
                  var f = if (kbOn) F_BASE else F_NOFOCUS
                  if (fullOn) {
                      f = f or WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN or
                              WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS
                  }
                  params.flags = f
                  if (rootShown) wm.updateViewLayout(root, params)
              }

              // ---------- keyboard (window focus) ----------
              private fun setFocusable(on: Boolean) {
                  kbOn = on
                  applyFlags()
                  kbBtn.setBackgroundColor(if (on) Color.parseColor("#0D47A1") else Color.TRANSPARENT)
                  if (!on) {
                      val imm = getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
                      imm.hideSoftInputFromWindow(root.windowToken, 0)
                      urlBar.clearFocus()
                      web.clearFocus()
                  }
              }

              // ---------- fullscreen video ----------
              @Suppress("DEPRECATION")
              private fun enterFull(view: View) {
                  savedW = params.width
                  savedH = params.height
                  savedX = params.x
                  savedY = params.y
                  inner.visibility = View.GONE
                  handle.visibility = View.GONE
                  root.clipToOutline = false
                  view.setBackgroundColor(Color.BLACK)
                  root.addView(view, FrameLayout.LayoutParams(MATCH, MATCH))
                  val elp = FrameLayout.LayoutParams(dp(40), dp(40), Gravity.TOP or Gravity.END)
                  elp.setMargins(0, dp(16), dp(16), 0)
                  root.addView(exitFs, elp)
                  params.width = WindowManager.LayoutParams.MATCH_PARENT
                  params.height = WindowManager.LayoutParams.MATCH_PARENT
                  params.x = 0
                  params.y = 0
                  params.screenOrientation = ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE
                  if (Build.VERSION.SDK_INT >= 28) {
                      params.layoutInDisplayCutoutMode =
                          WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
                  }
                  root.systemUiVisibility = View.SYSTEM_UI_FLAG_FULLSCREEN or
                          View.SYSTEM_UI_FLAG_HIDE_NAVIGATION or
                          View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY or
                          View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN or
                          View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
                  fullOn = true
                  applyFlags()
              }

              @Suppress("DEPRECATION")
              private fun exitFull() {
                  val v = customView ?: return
                  root.removeView(v)
                  root.removeView(exitFs)
                  try { customCb?.onCustomViewHidden() } catch (e: Exception) { }
                  customView = null
                  customCb = null
                  inner.visibility = View.VISIBLE
                  handle.visibility = View.VISIBLE
                  root.clipToOutline = true
                  params.width = savedW
                  params.height = savedH
                  params.x = savedX
                  params.y = savedY
                  params.screenOrientation = ActivityInfo.SCREEN_ORIENTATION_UNSPECIFIED
                  root.systemUiVisibility = View.SYSTEM_UI_FLAG_VISIBLE
                  fullOn = false
                  applyFlags()
              }

              // ---------- minimize / restore ----------
              private fun minimize() {
                  if (customView != null) exitFull()
                  setFocusable(false)
                  if (rootShown) {
                      wm.removeView(root)
                      rootShown = false
                  }
                  if (!bubbleShown) {
                      wm.addView(bubble, bParams)
                      bubbleShown = true
                  }
              }

              private fun restore() {
                  if (bubbleShown) {
                      wm.removeView(bubble)
                      bubbleShown = false
                  }
                  if (!rootShown) {
                      wm.addView(root, params)
                      rootShown = true
                  }
              }

              // ---------- desktop site ----------
              private fun togglePc() {
                  desktop = !desktop
                  web.settings.userAgentString = if (desktop) DESKTOP_UA else null
                  pcBtn.setTextColor(if (desktop) Color.parseColor("#1565C0") else Color.parseColor("#333333"))
                  pcBtn.setBackgroundColor(if (desktop) Color.parseColor("#C5D9F5") else Color.TRANSPARENT)
                  web.reload()
              }

              // ---------- history ----------
              private fun addHistory(title: String?, url: String?) {
                  if (url == null || !url.startsWith("http")) return
                  val arr = try {
                      JSONArray(prefs.getString("hist", "[]"))
                  } catch (e: Exception) {
                      JSONArray()
                  }
                  if (arr.length() > 0 && arr.getJSONObject(arr.length() - 1).optString("u") == url) return
                  val o = JSONObject()
                  o.put("t", title ?: "")
                  o.put("u", url)
                  arr.put(o)
                  val out = JSONArray()
                  val start = maxOf(0, arr.length() - 100)
                  for (i in start until arr.length()) out.put(arr.get(i))
                  prefs.edit().putString("hist", out.toString()).apply()
              }

              private fun hidePanel() {
                  panel.visibility = View.GONE
                  setFocusable(false)
              }

              private fun panelHeader(titleText: String): LinearLayout {
                  val h = LinearLayout(this)
                  h.orientation = LinearLayout.HORIZONTAL
                  h.setBackgroundColor(Color.parseColor("#E8EAED"))
                  val t = TextView(this)
                  t.text = titleText
                  t.textSize = 14f
                  t.setTextColor(Color.BLACK)
                  t.typeface = Typeface.DEFAULT_BOLD
                  t.gravity = Gravity.CENTER_VERTICAL
                  t.setPadding(dp(10), 0, 0, 0)
                  h.addView(t, LinearLayout.LayoutParams(0, MATCH, 1f))
                  h.addView(btn("✕", 44, Color.BLACK) { hidePanel() })
                  return h
              }

              private fun showHistory() {
                  panel.removeAllViews()
                  panel.visibility = View.VISIBLE
                  val head = panelHeader("ইতিহাস")
                  head.addView(btn("🗑", 44, Color.BLACK) {
                      prefs.edit().remove("hist").apply()
                      showHistory()
                  }, 1)
                  panel.addView(head, LinearLayout.LayoutParams(MATCH, dp(36)))

                  val scroll = ScrollView(this)
                  val list = LinearLayout(this)
                  list.orientation = LinearLayout.VERTICAL
                  scroll.addView(list, FrameLayout.LayoutParams(MATCH, ViewGroup.LayoutParams.WRAP_CONTENT))
                  panel.addView(scroll, LinearLayout.LayoutParams(MATCH, 0, 1f))

                  val arr = try {
                      JSONArray(prefs.getString("hist", "[]"))
                  } catch (e: Exception) {
                      JSONArray()
                  }
                  if (arr.length() == 0) {
                      val empty = TextView(this)
                      empty.text = "এখনো কোনো ইতিহাস নেই"
                      empty.textSize = 13f
                      empty.setTextColor(Color.GRAY)
                      empty.gravity = Gravity.CENTER
                      empty.setPadding(0, dp(24), 0, 0)
                      list.addView(empty, LinearLayout.LayoutParams(MATCH, ViewGroup.LayoutParams.WRAP_CONTENT))
                  }
                  for (i in arr.length() - 1 downTo 0) {
                      val o = arr.getJSONObject(i)
                      val t = o.optString("t")
                      val u = o.optString("u")
                      val tv = TextView(this)
                      tv.text = (if (t.isNotEmpty()) t + "\n" else "") + u
                      tv.textSize = 12f
                      tv.setTextColor(Color.BLACK)
                      tv.maxLines = 2
                      tv.ellipsize = TextUtils.TruncateAt.END
                      tv.setPadding(dp(12), dp(8), dp(12), dp(8))
                      tv.setOnClickListener {
                          hidePanel()
                          web.loadUrl(u)
                      }
                      list.addView(tv, LinearLayout.LayoutParams(MATCH, ViewGroup.LayoutParams.WRAP_CONTENT))
                  }
              }

              // ---------- proxy / vpn (browser only) ----------
              private fun showVpn() {
                  panel.removeAllViews()
                  panel.visibility = View.VISIBLE
                  panel.addView(panelHeader("VPN / প্রক্সি"), LinearLayout.LayoutParams(MATCH, dp(36)))

                  val box = LinearLayout(this)
                  box.orientation = LinearLayout.VERTICAL
                  box.setPadding(dp(12), dp(10), dp(12), dp(10))

                  val status = TextView(this)
                  status.textSize = 14f
                  status.setTextColor(Color.BLACK)
                  status.typeface = Typeface.DEFAULT_BOLD
                  status.text = if (vpnOn) "চালু আছে: " + prefs.getString("vpn_host", "") else "বন্ধ আছে"
                  box.addView(status)

                  val et = EditText(this)
                  et.setSingleLine(true)
                  et.textSize = 13f
                  et.setTextColor(Color.BLACK)
                  et.setHintTextColor(Color.GRAY)
                  et.hint = "সার্ভার:পোর্ট (যেমন 1.2.3.4:8080)"
                  et.inputType = InputType.TYPE_CLASS_TEXT or InputType.TYPE_TEXT_VARIATION_URI
                  et.setText(prefs.getString("vpn_host", ""))
                  typable(et)
                  box.addView(et, LinearLayout.LayoutParams(MATCH, ViewGroup.LayoutParams.WRAP_CONTENT))

                  val row = LinearLayout(this)
                  row.orientation = LinearLayout.HORIZONTAL
                  val on = Button(this)
                  on.text = "চালু করুন"
                  on.setOnClickListener {
                      val v = et.text.toString().trim()
                      if (!v.contains(":")) {
                          Toast.makeText(this, "সার্ভার:পোর্ট লিখুন", Toast.LENGTH_SHORT).show()
                      } else {
                          prefs.edit().putString("vpn_host", v).putBoolean("vpn_on", true).apply()
                          applyProxy()
                          hidePanel()
                      }
                  }
                  val off = Button(this)
                  off.text = "বন্ধ করুন"
                  off.setOnClickListener {
                      prefs.edit().putBoolean("vpn_on", false).apply()
                      applyProxy()
                      hidePanel()
                  }
                  row.addView(on, LinearLayout.LayoutParams(0, ViewGroup.LayoutParams.WRAP_CONTENT, 1f))
                  row.addView(off, LinearLayout.LayoutParams(0, ViewGroup.LayoutParams.WRAP_CONTENT, 1f))
                  box.addView(row)

                  val note = TextView(this)
                  note.textSize = 11f
                  note.setTextColor(Color.GRAY)
                  note.text = "এটা পুরো ফোনের VPN না। শুধু এই ব্রাউজারের ট্রাফিক আপনার দেওয়া প্রক্সি সার্ভারের ভেতর দিয়ে যাবে। " +
                          "নিজের বা বিশ্বস্ত সার্ভার ছাড়া ফ্রি প্রক্সি ব্যবহার করবেন না, ওরা আপনার ডাটা দেখতে পারে।"
                  note.setPadding(0, dp(8), 0, 0)
                  box.addView(note)

                  val sc = ScrollView(this)
                  sc.addView(box, FrameLayout.LayoutParams(MATCH, ViewGroup.LayoutParams.WRAP_CONTENT))
                  panel.addView(sc, LinearLayout.LayoutParams(MATCH, 0, 1f))
              }

              private fun applyProxy() {
                  vpnOn = prefs.getBoolean("vpn_on", false)
                  val host = prefs.getString("vpn_host", "") ?: ""
                  vpnBtn.text = if (vpnOn) "🛡 VPN: চালু" else "🛡 VPN: বন্ধ"
                  if (!WebViewFeature.isFeatureSupported(WebViewFeature.PROXY_OVERRIDE)) {
                      if (vpnOn) {
                          Toast.makeText(this, "এই ফোনের ওয়েবভিউ প্রক্সি সাপোর্ট করে না", Toast.LENGTH_LONG).show()
                      }
                      return
                  }
                  val ctl = ProxyController.getInstance()
                  val exec = java.util.concurrent.Executor { it.run() }
                  val done = Runnable { web.post { web.reload() } }
                  if (vpnOn && host.isNotEmpty()) {
                      ctl.setProxyOverride(ProxyConfig.Builder().addProxyRule(host).build(), exec, done)
                  } else {
                      ctl.clearProxyOverride(exec, done)
                  }
              }

              // ---------- mini mouse ----------
              private fun setMouse(on: Boolean) {
                  mouseOn = on
                  pad.visibility = if (on) View.VISIBLE else View.GONE
                  cursor.visibility = if (on) View.VISIBLE else View.GONE
                  mouseBtn.setBackgroundColor(if (on) Color.parseColor("#0D47A1") else Color.TRANSPARENT)
                  if (on) {
                      cx = web.width / 2f
                      cy = web.height / 3f
                      moveCursor()
                  }
              }

              private fun moveCursor() {
                  cursor.translationX = cx
                  cursor.translationY = cy
              }

              private fun click() {
                  val t = SystemClock.uptimeMillis()
                  val down = MotionEvent.obtain(t, t, MotionEvent.ACTION_DOWN, cx, cy, 0)
                  web.dispatchTouchEvent(down)
                  down.recycle()
                  web.postDelayed({
                      val t2 = SystemClock.uptimeMillis()
                      val up = MotionEvent.obtain(t, t2, MotionEvent.ACTION_UP, cx, cy, 0)
                      web.dispatchTouchEvent(up)
                      up.recycle()
                  }, 50)
              }

              @SuppressLint("ClickableViewAccessibility")
              private fun setupPad() {
                  pad.setOnTouchListener { _, e ->
                      when (e.actionMasked) {
                          MotionEvent.ACTION_DOWN -> {
                              lx = e.x; ly = e.y; moveSum = 0f; downT = e.eventTime
                          }
                          MotionEvent.ACTION_POINTER_DOWN -> {
                              moveSum += 1000f
                              lax = (e.getX(0) + e.getX(1)) / 2f
                              lay = (e.getY(0) + e.getY(1)) / 2f
                          }
                          MotionEvent.ACTION_MOVE -> {
                              if (e.pointerCount >= 2) {
                                  val ax = (e.getX(0) + e.getX(1)) / 2f
                                  val ay = (e.getY(0) + e.getY(1)) / 2f
                                  web.scrollBy((lax - ax).toInt(), (lay - ay).toInt())
                                  lax = ax
                                  lay = ay
                              } else {
                                  val dx = e.x - lx
                                  val dy = e.y - ly
                                  lx = e.x
                                  ly = e.y
                                  moveSum += abs(dx) + abs(dy)
                                  cx = (cx + dx * 1.8f).coerceIn(0f, web.width.toFloat())
                                  cy = (cy + dy * 1.8f).coerceIn(0f, web.height.toFloat())
                                  moveCursor()
                              }
                          }
                          MotionEvent.ACTION_POINTER_UP -> {
                              val i = if (e.actionIndex == 0) 1 else 0
                              lx = e.getX(i)
                              ly = e.getY(i)
                          }
                          MotionEvent.ACTION_UP -> {
                              if (moveSum < dp(8) && e.eventTime - downT < 350) click()
                          }
                      }
                      true
                  }
              }

              override fun onDestroy() {
                  super.onDestroy()
                  try { if (customView != null) exitFull() } catch (e: Exception) { }
                  try { if (rootShown) wm.removeView(root) } catch (e: Exception) { }
                  try { if (bubbleShown) wm.removeView(bubble) } catch (e: Exception) { }
                  try { adStrip.destroy() } catch (e: Exception) { }
                  try { content.removeAllViews(); web.destroy() } catch (e: Exception) { }
              }
          }

          class CursorView(ctx: Context) : View(ctx) {
              private val fill = Paint(Paint.ANTI_ALIAS_FLAG).apply {
                  color = Color.BLACK
                  style = Paint.Style.FILL
              }
              private val edge = Paint(Paint.ANTI_ALIAS_FLAG).apply {
                  color = Color.WHITE
                  style = Paint.Style.STROKE
                  strokeWidth = 3f
              }
              private val path = Path()

              override fun onDraw(canvas: Canvas) {
                  val w = width.toFloat()
                  val h = height.toFloat()
                  path.reset()
                  path.moveTo(0f, 0f)
                  path.lineTo(0f, h * 0.85f)
                  path.lineTo(w * 0.3f, h * 0.65f)
                  path.lineTo(w * 0.5f, h)
                  path.lineTo(w * 0.65f, h * 0.9f)
                  path.lineTo(w * 0.45f, h * 0.58f)
                  path.lineTo(w * 0.8f, h * 0.58f)
                  path.close()
                  canvas.drawPath(path, fill)
                  canvas.drawPath(path, edge)
              }
          }

          class HandleView(ctx: Context) : View(ctx) {
              private val p = Paint(Paint.ANTI_ALIAS_FLAG).apply {
                  color = Color.parseColor("#CC1565C0")
                  style = Paint.Style.FILL
              }
              private val path = Path()

              override fun onDraw(canvas: Canvas) {
                  val w = width.toFloat()
                  val h = height.toFloat()
                  path.reset()
                  path.moveTo(w, 0f)
                  path.lineTo(w, h)
                  path.lineTo(0f, h)
                  path.close()
                  canvas.drawPath(path, p)
              }
          }
          EOF_DAVID
      - name: Build
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: David-APK
          path: app/build/outputs/apk/debug/app-debug.apk
