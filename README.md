rm -f deskOS
mkdir -p .github/workflows app/src/main/java/com/deskos app/src/main/res/values

cat > settings.gradle.kts <<'EOF'
pluginManagement {
    repositories { google(); mavenCentral(); gradlePluginPortal() }
}
dependencyResolutionManagement {
    repositories { google(); mavenCentral() }
}
rootProject.name = "DeskOS"
include(":app")
EOF

cat > build.gradle.kts <<'EOF'
plugins {
    id("com.android.application") version "8.2.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.22" apply false
}
EOF

printf 'org.gradle.jvmargs=-Xmx2048m\nandroid.useAndroidX=true\nkotlin.code.style=official\n' > gradle.properties
printf 'build/\n.gradle/\n*.apk\nlocal.properties\n' > .gitignore

cat > app/build.gradle.kts <<'EOF'
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.deskos"
    compileSdk = 34
    defaultConfig {
        applicationId = "com.deskos"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "0.1"
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
}
EOF

cat > app/src/main/AndroidManifest.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <queries>
        <intent>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent>
    </queries>

    <application
        android:allowBackup="false"
        android:label="DeskOS"
        android:theme="@style/Theme.DeskOS">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTask"
            android:stateNotNeeded="true"
            android:windowSoftInputMode="adjustResize"
            android:configChanges="orientation|screenSize|keyboardHidden|screenLayout|smallestScreenSize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.HOME" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
EOF

cat > app/src/main/res/values/themes.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.DeskOS" parent="android:Theme.Material.Wallpaper.NoTitleBar" />
</resources>
EOF

cat > .github/workflows/build.yml <<'EOF'
name: Build APK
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
          gradle-version: "8.5"
      - run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: DeskOS-apk
          path: app/build/outputs/apk/debug/app-debug.apk
EOF

cat > app/src/main/java/com/deskos/MainActivity.kt <<'EOF'
package com.deskos

import android.app.Activity
import android.content.Intent
import android.graphics.Color
import android.graphics.drawable.Drawable
import android.graphics.drawable.GradientDrawable
import android.os.Bundle
import android.text.Editable
import android.text.TextWatcher
import android.view.Gravity
import android.view.View
import android.view.ViewGroup
import android.widget.*

data class AppItem(val label: String, val pkg: String, val icon: Drawable)

class MainActivity : Activity() {

    private var apps: List<AppItem> = emptyList()
    private lateinit var desktopAdapter: TileAdapter
    private lateinit var menuAdapter: TileAdapter
    private lateinit var startMenu: LinearLayout
    private lateinit var search: EditText
    private val prefs by lazy { getSharedPreferences("deskos", MODE_PRIVATE) }

    private fun px(v: Int) = (v * resources.displayMetrics.density).toInt()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.statusBarColor = Color.TRANSPARENT
        desktopAdapter = TileAdapter(emptyList())
        menuAdapter = TileAdapter(emptyList())

        val desktop = GridView(this).apply {
            numColumns = GridView.AUTO_FIT
            columnWidth = px(84)
            stretchMode = GridView.STRETCH_COLUMN_WIDTH
            clipToPadding = false
            setPadding(px(8), px(24), px(8), px(64))
            adapter = desktopAdapter
            setOnItemClickListener { _, _, p, _ -> open(desktopAdapter.items[p]) }
            setOnItemLongClickListener { _, _, p, _ -> togglePin(desktopAdapter.items[p]); true }
            setOnClickListener { startMenu.visibility = View.GONE }
        }

        search = EditText(this).apply {
            hint = "Pesquisar apps"
            setHintTextColor(Color.GRAY)
            setTextColor(Color.WHITE)
            setSingleLine(true)
            addTextChangedListener(object : TextWatcher {
                override fun afterTextChanged(s: Editable?) { refresh() }
                override fun beforeTextChanged(s: CharSequence?, a: Int, b: Int, c: Int) {}
                override fun onTextChanged(s: CharSequence?, a: Int, b: Int, c: Int) {}
            })
        }
        val menuGrid = GridView(this).apply {
            numColumns = 4
            adapter = menuAdapter
            setOnItemClickListener { _, _, p, _ -> open(menuAdapter.items[p]) }
            setOnItemLongClickListener { _, _, p, _ -> togglePin(menuAdapter.items[p]); true }
        }
        startMenu = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            visibility = View.GONE
            setPadding(px(12), px(12), px(12), px(12))
            background = GradientDrawable().apply {
                cornerRadius = px(16).toFloat()
                setColor(Color.argb(235, 28, 32, 46))
            }
            addView(search, LinearLayout.LayoutParams(-1, -2))
            addView(menuGrid, LinearLayout.LayoutParams(-1, 0, 1f))
        }

        val startBtn = FrameLayout(this).apply {
            addView(logo(), FrameLayout.LayoutParams(-2, -2, Gravity.CENTER))
            setOnClickListener { toggleMenu() }
        }
        val clock = TextClock(this).apply {
            format24Hour = "HH:mm\ndd/MM/yyyy"
            format12Hour = "HH:mm\ndd/MM/yyyy"
            gravity = Gravity.CENTER
            textSize = 12f
            setTextColor(Color.WHITE)
        }
        val bar = LinearLayout(this).apply {
            gravity = Gravity.CENTER_VERTICAL
            setPadding(px(8), 0, px(14), 0)
            setBackgroundColor(Color.argb(225, 18, 22, 34))
            addView(startBtn, LinearLayout.LayoutParams(px(48), px(48)))
            addView(View(context), LinearLayout.LayoutParams(0, 1, 1f))
            addView(clock)
        }

        val menuHeight = minOf(px(460), resources.displayMetrics.heightPixels - px(130))
        val root = FrameLayout(this)
        root.addView(desktop, FrameLayout.LayoutParams(-1, -1))
        root.addView(
            startMenu,
            FrameLayout.LayoutParams(px(340), menuHeight, Gravity.BOTTOM or Gravity.START).apply {
                bottomMargin = px(56); leftMargin = px(8)
            }
        )
        root.addView(bar, FrameLayout.LayoutParams(-1, px(48), Gravity.BOTTOM))
        setContentView(root)
    }

    override fun onResume() {
        super.onResume()
        reload()
    }

    override fun onNewIntent(intent: Intent?) {
        super.onNewIntent(intent)
        startMenu.visibility = View.GONE
    }

    override fun onBackPressed() {
        startMenu.visibility = View.GONE
    }

    private fun logo(): View = GridLayout(this).apply {
        rowCount = 2
        columnCount = 2
        repeat(4) {
            addView(View(context).apply { setBackgroundColor(Color.rgb(90, 175, 255)) },
                GridLayout.LayoutParams().apply {
                    width = px(10); height = px(10)
                    setMargins(px(1), px(1), px(1), px(1))
                })
        }
    }

    private fun loadApps(): List<AppItem> {
        val i = Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
        return packageManager.queryIntentActivities(i, 0)
            .filter { it.activityInfo.packageName != packageName }
            .map { AppItem(it.loadLabel(packageManager).toString(), it.activityInfo.packageName, it.loadIcon(packageManager)) }
            .sortedBy { it.label.lowercase() }
    }

    private fun reload() {
        apps = loadApps()
        if (!prefs.contains("pins")) {
            prefs.edit().putStringSet("pins", apps.take(8).map { it.pkg }.toHashSet()).apply()
        }
        refresh()
    }

    private fun pins(): Set<String> = prefs.getStringSet("pins", null) ?: emptySet()

    private fun refresh() {
        val q = search.text.toString().trim().lowercase()
        val p = pins()
        desktopAdapter.items = apps.filter { it.pkg in p }
        menuAdapter.items = apps.filter { it.label.lowercase().contains(q) }
        desktopAdapter.notifyDataSetChanged()
        menuAdapter.notifyDataSetChanged()
    }

    private fun togglePin(a: AppItem) {
        val s = HashSet<String>(pins())
        val added = s.add(a.pkg)
        if (!added) s.remove(a.pkg)
        prefs.edit().putStringSet("pins", s).apply()
        refresh()
        Toast.makeText(
            this,
            if (added) "${a.label} fixado na área de trabalho" else "${a.label} removido",
            Toast.LENGTH_SHORT
        ).show()
    }

    private fun open(a: AppItem) {
        startMenu.visibility = View.GONE
        packageManager.getLaunchIntentForPackage(a.pkg)?.let { startActivity(it) }
    }

    private fun toggleMenu() {
        startMenu.visibility = if (startMenu.visibility == View.VISIBLE) View.GONE else View.VISIBLE
    }

    private inner class TileAdapter(var items: List<AppItem>) : BaseAdapter() {
        override fun getCount() = items.size
        override fun getItem(position: Int) = items[position]
        override fun getItemId(position: Int) = position.toLong()
        override fun getView(position: Int, convertView: View?, parent: ViewGroup?): View {
            val a = items[position]
            val tile = (convertView as? LinearLayout) ?: LinearLayout(this@MainActivity).apply {
                orientation = LinearLayout.VERTICAL
                gravity = Gravity.CENTER_HORIZONTAL
                setPadding(px(4), px(10), px(4), px(10))
                addView(ImageView(context), LinearLayout.LayoutParams(px(48), px(48)))
                addView(TextView(context).apply {
                    setTextColor(Color.WHITE)
                    textSize = 11f
                    maxLines = 2
                    gravity = Gravity.CENTER
                    setShadowLayer(4f, 0f, 1f, Color.BLACK)
                })
            }
            (tile.getChildAt(0) as ImageView).setImageDrawable(a.icon)
            (tile.getChildAt(1) as TextView).text = a.label
            return tile
        }
    }
}
EOF

git add -A && git commit -m "DeskOS etapa 1" && git push
echo "=== PRONTO ==="
