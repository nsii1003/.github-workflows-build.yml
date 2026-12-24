name: Klepsidro Launcher
on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.9' }
      - name: Write the launcher source
        run: |
          set -e
          mkdir -p "src/app"
          cat > src/app/build.gradle <<'DRIFT_EOF'
          plugins { id 'com.android.application' }
          android {
              namespace 'app.drift'
              compileSdk 35
              defaultConfig { applicationId 'app.drift'; minSdk 19; targetSdk 34; versionCode 1; versionName '1.0' }
              compileOptions { sourceCompatibility JavaVersion.VERSION_17; targetCompatibility JavaVersion.VERSION_17 }
          }
          DRIFT_EOF
          mkdir -p "src/app/src/main"
          cat > src/app/src/main/AndroidManifest.xml <<'DRIFT_EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <queries><intent>
                  <action android:name="android.intent.action.MAIN" />
                  <category android:name="android.intent.category.LAUNCHER" />
              </intent></queries>
              <application android:label="Drift" android:theme="@style/Drift">
                  <activity android:name=".Home" android:exported="true" android:launchMode="singleTask"
                      android:stateNotNeeded="true" android:windowSoftInputMode="adjustResize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.HOME" />
                          <category android:name="android.intent.category.DEFAULT" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          DRIFT_EOF
          mkdir -p "src/app/src/main/java/app/drift"
          cat > src/app/src/main/java/app/drift/Home.java <<'DRIFT_EOF'
          package app.drift;

          import android.app.Activity;
          import android.app.ActivityOptions;
          import android.content.ComponentName;
          import android.content.Intent;
          import android.content.SharedPreferences;
          import android.content.pm.PackageManager;
          import android.content.pm.ResolveInfo;
          import android.graphics.Color;
          import android.graphics.RectF;
          import android.graphics.drawable.Drawable;
          import android.os.Bundle;
          import android.text.Editable;
          import android.text.TextWatcher;
          import android.view.MotionEvent;
          import android.view.View;
          import android.view.ViewGroup;
          import android.view.animation.OvershootInterpolator;
          import android.view.inputmethod.InputMethodManager;
          import android.widget.*;
          import java.util.*;

          public class Home extends Activity {
              static class App {
                  final String name; final ComponentName cn;
                  App(String n, ComponentName c) { name = n; cn = c; }
              }

              private final List<App> all = new ArrayList<>(), shown = new ArrayList<>();
              private LinearLayout favorites, drawer;
              private EditText search;
              private ListView list;
              private BaseAdapter adapter;
              private SharedPreferences prefs;
              private boolean open, launched;
              private Klepsidro klepsidro;
              private float downX, downY;

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  prefs = getSharedPreferences("drift", MODE_PRIVATE);
                  FrameLayout root = new FrameLayout(this);
                  root.setFitsSystemWindows(true);

                  LinearLayout home = column();
                  TextClock clock = new TextClock(this);
                  clock.setFormat12Hour("h:mm");
                  clock.setFormat24Hour("HH:mm");
                  clock.setTextSize(64);
                  clock.setTextColor(Color.WHITE);
                  TextClock date = new TextClock(this);
                  date.setFormat12Hour("EEEE, d MMMM");
                  date.setFormat24Hour("EEEE, d MMMM");
                  date.setTextColor(Color.GRAY);
                  favorites = column();
                  favorites.setPadding(0, dp(48), 0, 0);
                  TextView hint = text("swipe up for apps \u00b7 hold an app to pin", 13, Color.DKGRAY);
                  home.addView(clock);
                  home.addView(date);
                  home.addView(favorites);
                  home.addView(hint);

                  drawer = column();
                  drawer.setBackgroundColor(Color.BLACK);
                  drawer.setClickable(true);
                  drawer.setVisibility(View.INVISIBLE);
                  search = new EditText(this);
                  search.setHint("Search");
                  search.setSingleLine();
                  search.addTextChangedListener(new TextWatcher() {
                      public void beforeTextChanged(CharSequence s, int a, int c, int d) {}
                      public void onTextChanged(CharSequence s, int a, int c, int d) { filter(); }
                      public void afterTextChanged(Editable e) {}
                  });
                  list = new ListView(this);
                  list.setDivider(null);
                  adapter = new BaseAdapter() {
                      public int getCount() { return shown.size(); }
                      public Object getItem(int i) { return shown.get(i); }
                      public long getItemId(int i) { return i; }
                      public View getView(int i, View old, ViewGroup p) {
                          TextView t = old != null ? (TextView) old : text("", 22, Color.WHITE);
                          t.setText(shown.get(i).name);
                          return t;
                      }
                  };
                  list.setAdapter(adapter);
                  list.setOnItemClickListener((p, v, i, id) -> launch(shown.get(i), v));
                  list.setOnItemLongClickListener((p, v, i, id) -> { togglePin(shown.get(i)); return true; });
                  drawer.addView(search, new LinearLayout.LayoutParams(-1, -2));
                  drawer.addView(list, new LinearLayout.LayoutParams(-1, 0, 1));

                  root.addView(home, new FrameLayout.LayoutParams(-1, -1));
                  root.addView(drawer, new FrameLayout.LayoutParams(-1, -1));
                  klepsidro = new Klepsidro(this);
                  root.addView(klepsidro, new FrameLayout.LayoutParams(-1, -1));
                  setContentView(root);
              }

              @Override protected void onResume() {
                  super.onResume();
                  if (launched) {
                      launched = false;
                      show(false);
                      klepsidro.close();
                  }
                  new Thread(() -> {
                      PackageManager pm = getPackageManager();
                      Intent q = new Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER);
                      List<App> found = new ArrayList<>();
                      for (ResolveInfo r : pm.queryIntentActivities(q, 0)) {
                          found.add(new App(r.loadLabel(pm).toString(),
                                  new ComponentName(r.activityInfo.packageName, r.activityInfo.name)));
                      }
                      Collections.sort(found, (x, y) -> x.name.compareToIgnoreCase(y.name));
                      runOnUiThread(() -> {
                          all.clear();
                          all.addAll(found);
                          filter();
                          drawFavorites();
                      });
                  }).start();
              }

              @Override protected void onNewIntent(Intent i) { super.onNewIntent(i); show(false); }

              @Override public void onBackPressed() { show(false); }

              @Override public boolean dispatchTouchEvent(MotionEvent e) {
                  if (e.getAction() == MotionEvent.ACTION_DOWN) {
                      downX = e.getX();
                      downY = e.getY();
                  } else if (e.getAction() == MotionEvent.ACTION_UP) {
                      float dx = e.getX() - downX, dy = e.getY() - downY;
                      if (Math.abs(dy) > dp(72) && Math.abs(dy) > Math.abs(dx)) {
                          boolean up = dy < 0;
                          if ((!open && up) || (open && !up && !list.canScrollVertically(-1))) {
                              show(up);
                              e.setAction(MotionEvent.ACTION_CANCEL);
                          }
                      }
                  }
                  return super.dispatchTouchEvent(e);
              }

              private void show(boolean value) {
                  if (open == value) return;
                  open = value;
                  float off = getResources().getDisplayMetrics().heightPixels * 0.35f;
                  drawer.animate().cancel();
                  if (value) {
                      drawer.setVisibility(View.VISIBLE);
                      drawer.setTranslationY(off);
                      drawer.setAlpha(0f);
                      drawer.animate().translationY(0).alpha(1).setDuration(320)
                              .setInterpolator(new OvershootInterpolator(0.8f))
                              .withLayer().withEndAction(null).start();
                  } else {
                      ((InputMethodManager) getSystemService(INPUT_METHOD_SERVICE))
                              .hideSoftInputFromWindow(search.getWindowToken(), 0);
                      drawer.animate().translationY(off).alpha(0).setDuration(180).withLayer()
                              .withEndAction(() -> {
                                  drawer.setVisibility(View.INVISIBLE);
                                  search.setText("");
                                  list.setSelection(0);
                              }).start();
                  }
              }

              private void filter() {
                  String q = search.getText().toString().toLowerCase(Locale.getDefault());
                  shown.clear();
                  for (App a : all) if (a.name.toLowerCase(Locale.getDefault()).contains(q)) shown.add(a);
                  adapter.notifyDataSetChanged();
              }

              private Set<String> pins() {
                  return new HashSet<>(prefs.getStringSet("pins", new HashSet<>()));
              }

              private void togglePin(App a) {
                  Set<String> p = pins();
                  String key = a.cn.flattenToString();
                  if (!p.remove(key)) {
                      if (p.size() >= 6) { Toast.makeText(this, "6 pins max", Toast.LENGTH_SHORT).show(); return; }
                      p.add(key);
                  }
                  prefs.edit().putStringSet("pins", p).apply();
                  drawFavorites();
                  Toast.makeText(this, p.contains(key) ? "Pinned" : "Unpinned", Toast.LENGTH_SHORT).show();
              }

              private void drawFavorites() {
                  favorites.removeAllViews();
                  Set<String> p = pins();
                  for (App a : all) {
                      if (!p.contains(a.cn.flattenToString())) continue;
                      TextView t = text(a.name, 26, Color.WHITE);
                      t.setOnClickListener(v -> launch(a, v));
                      t.setOnLongClickListener(v -> { togglePin(a); return true; });
                      t.setOnTouchListener((v, e) -> {
                          boolean down = e.getAction() == MotionEvent.ACTION_DOWN;
                          if (down || e.getAction() == MotionEvent.ACTION_UP || e.getAction() == MotionEvent.ACTION_CANCEL) {
                              v.animate().scaleX(down ? 0.92f : 1f).scaleY(down ? 0.92f : 1f).setDuration(150)
                                      .setInterpolator(new OvershootInterpolator(2f)).start();
                          }
                          return false;
                      });
                      favorites.addView(t);
                  }
              }

              private void launch(App a, View from) {
                  Intent i = new Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
                          .setComponent(a.cn)
                          .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_RESET_TASK_IF_NEEDED);
                  Bundle none = ActivityOptions.makeCustomAnimation(this, 0, 0).toBundle();
                  int[] at = new int[2], origin = new int[2];
                  from.getLocationInWindow(at);
                  ((View) klepsidro.getParent()).getLocationInWindow(origin);
                  float left = at[0] - origin[0], top = at[1] - origin[1];
                  RectF rect = new RectF(left, top, left + from.getWidth(), top + from.getHeight());
                  try {
                      Drawable icon = getPackageManager().getActivityIcon(a.cn);
                      klepsidro.open(rect, icon, () -> {
                          try {
                              launched = true;
                              startActivity(i, none);
                          } catch (Exception e) {
                              fail(a);
                          }
                      });
                  } catch (Exception e) {
                      fail(a);
                  }
              }

              private void fail(App a) {
                  launched = false;
                  klepsidro.setVisibility(View.INVISIBLE);
                  Toast.makeText(this, "Can't open " + a.name, Toast.LENGTH_SHORT).show();
              }

              private LinearLayout column() {
                  LinearLayout l = new LinearLayout(this);
                  l.setOrientation(LinearLayout.VERTICAL);
                  l.setPadding(dp(28), dp(32), dp(28), dp(16));
                  return l;
              }

              private TextView text(String s, int size, int color) {
                  TextView t = new TextView(this);
                  t.setText(s);
                  t.setTextSize(size);
                  t.setTextColor(color);
                  t.setPadding(0, dp(12), 0, dp(12));
                  return t;
              }

              private int dp(int v) { return Math.round(v * getResources().getDisplayMetrics().density); }
          }
          DRIFT_EOF
          mkdir -p "src/app/src/main/java/app/drift"
          cat > src/app/src/main/java/app/drift/Klepsidro.java <<'DRIFT_EOF'
          package app.drift;

          import android.content.Context;
          import android.graphics.Canvas;
          import android.graphics.Paint;
          import android.graphics.RectF;
          import android.graphics.drawable.Drawable;
          import android.os.SystemClock;
          import android.view.View;

          /** Card that grows from a label to full screen (open) and back (close). */
          class Klepsidro extends View {
              // Each row: stiffness, damping ratio, start %, end %. Order: X, Y, WIDTH, HEIGHT, CORNER.
              private static final double[][] OPEN = {
                      {40, 1.3, 0, 100}, {153.34, 1.0, 0, 100}, {42.63, 1.3, 0, 71},
                      {73.57, 1.3, 0, 100}, {89.85, 1.3, 0, 100}};
              private static final double[][] CLOSE = {
                      {261.94, 1.3, 0, 100}, {260.20, 1.3, 0, 100}, {425.23, 1.3, 0, 100},
                      {201.19, 1.3, 0, 100}, {220, 1.3, 0, 90}};

              private final Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);
              private final RectF small = new RectF(), card = new RectF();
              private Drawable icon;
              private Runnable done;
              private boolean opening;
              private long started;

              Klepsidro(Context c) {
                  super(c);
                  paint.setColor(0xFF1C1C1E);
                  setClickable(true); // block taps while animating
                  setVisibility(INVISIBLE);
              }

              void open(RectF from, Drawable d, Runnable after) {
                  small.set(from);
                  icon = d;
                  play(true, after);
              }

              void close() {
                  if (icon != null) play(false, null);
              }

              private void play(boolean isOpen, Runnable after) {
                  opening = isOpen;
                  done = after;
                  started = SystemClock.uptimeMillis();
                  setVisibility(VISIBLE);
                  invalidate();
              }

              private static double spring(double k, double z, double t) {
                  double w = Math.sqrt(k);
                  if (z <= 1.0001) return 1 - Math.exp(-w * t) * (1 + w * t);
                  double r = Math.sqrt(z * z - 1);
                  double a = -w * (z - r), b = -w * (z + r);
                  return 1 - (b * Math.exp(a * t) - a * Math.exp(b * t)) / (b - a);
              }

              private float progress(double[] c, double t, double seconds) {
                  double from = c[2] / 100 * seconds, length = (c[3] - c[2]) / 100 * seconds;
                  double local = Math.max(0, Math.min(length, t - from));
                  // Scaled so that every channel arrives exactly at its end time.
                  return (float) (spring(c[0], c[1], local) / spring(c[0], c[1], length));
              }

              private static float mix(float a, float b, float p) { return a + (b - a) * p; }

              @Override protected void onDraw(Canvas canvas) {
                  double seconds = opening ? 0.35 : 0.66;
                  double t = Math.min(seconds, (SystemClock.uptimeMillis() - started) / 1000.0);
                  double[][] c = opening ? OPEN : CLOSE;
                  float[] p = new float[5];
                  for (int i = 0; i < 5; i++) p[i] = progress(c[i], t, seconds);
                  if (!opening) for (int i = 0; i < 5; i++) p[i] = 1 - p[i]; // 1 = full screen

                  float x = mix(small.centerX(), getWidth() / 2f, p[0]);
                  float y = mix(small.centerY(), getHeight() / 2f, p[1]);
                  float w = mix(small.width(), getWidth(), p[2]);
                  float h = mix(small.height(), getHeight(), p[3]);
                  card.set(x - w / 2, y - h / 2, x + w / 2, y + h / 2);
                  float dp = getResources().getDisplayMetrics().density;
                  float radius = mix(Math.min(small.width(), small.height()) / 2, 0.29f * 100 * dp, p[4]);
                  paint.setAlpha(opening ? 255 : (int) (255 * Math.min(1, p[3] * 4)));
                  canvas.drawRoundRect(card, radius, radius, paint);

                  int size = (int) Math.min(64 * dp, Math.min(w, h) * 0.7f);
                  icon.setBounds((int) x - size / 2, (int) y - size / 2, (int) x + size / 2, (int) y + size / 2);
                  icon.setAlpha(paint.getAlpha());
                  icon.draw(canvas);

                  if (t < seconds) {
                      postInvalidateOnAnimation();
                  } else if (done != null) {
                      Runnable r = done;
                      done = null;
                      post(r);
                  } else if (!opening) {
                      setVisibility(INVISIBLE);
                  }
              }
          }
          DRIFT_EOF
          mkdir -p "src/app/src/main/res/values"
          cat > src/app/src/main/res/values/styles.xml <<'DRIFT_EOF'
          <resources>
              <style name="Drift" parent="android:Theme.Holo.NoActionBar">
                  <item name="android:windowBackground">@android:color/black</item>
              </style>
          </resources>
          DRIFT_EOF
          mkdir -p "src"
          cat > src/build.gradle <<'DRIFT_EOF'
          plugins { id 'com.android.application' version '8.7.3' apply false }
          DRIFT_EOF
          mkdir -p "src"
          cat > src/settings.gradle <<'DRIFT_EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "Drift"
          include ':app'
          DRIFT_EOF
      - run: gradle -p src assembleDebug
      - name: Publish the APK with a description
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
        run: |
          cp src/app/build/outputs/apk/debug/app-debug.apk Drift.apk
          cat > notes.md <<'NOTES'
          **Drift** is a small, black, text-only Android launcher.

          - Big clock and date
          - Up to 6 pinned apps (hold an app to pin or unpin)
          - Swipe up for the app list with search
          - Klepsidro open and close animation
          - No ads, no internet permission, no background services
          - Android 4.4 and newer
          NOTES
          gh release create "v1.0-${{ github.run_number }}" Drift.apk --title "Drift launcher" --notes-file notes.md
