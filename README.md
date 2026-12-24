# Khanh-name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Tao project
        run: |
          mkdir -p app/src/main/java/com/khandz/fixlag
          cat > settings.gradle <<'EOF'
          rootProject.name = 'khandz-fix-lag'
          include ':app'
          EOF
          cat > build.gradle <<'EOF'
          buildscript {
              repositories { google(); mavenCentral() }
              dependencies { classpath 'com.android.tools.build:gradle:8.5.2' }
          }
          allprojects { repositories { google(); mavenCentral() } }
          EOF
          cat > app/build.gradle <<'EOF'
          apply plugin: 'com.android.application'
          android {
              namespace 'com.khandz.fixlag'
              compileSdk 34
              defaultConfig {
                  applicationId 'com.khandz.fixlag'
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
              }
              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
          }
          dependencies {
              implementation 'dev.rikka.shizuku:api:13.1.5'
              implementation 'dev.rikka.shizuku:provider:13.1.5'
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="moe.shizuku.manager.permission.API_V23" />
              <application android:label="khandz fix lag" android:theme="@android:style/Theme.Material.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
                  <provider
                      android:name="rikka.shizuku.ShizukuProvider"
                      android:authorities="${applicationId}.shizuku"
                      android:multiprocess="false"
                      android:enabled="true"
                      android:exported="true"
                      android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
              </application>
          </manifest>
          EOF
          cat > app/src/main/java/com/khandz/fixlag/MainActivity.java <<'EOF'

          package com.khandz.fixlag;
          import android.app.Activity;
          import android.content.pm.PackageManager;
          import android.graphics.Color;
          import android.os.Bundle;
          import android.view.ViewGroup;
          import android.widget.*;
          import rikka.shizuku.Shizuku;
          import java.io.BufferedReader;
          import java.io.InputStreamReader;

          public class MainActivity extends Activity implements Shizuku.OnRequestPermissionResultListener {
              TextView status, log;
              String[] bgApps = {"com.【entity-facebook¦canonical_name=Facebook】.katana","com.zhiliaoapp.musically","com.zing.zalo",
                  "com.【entity-facebook¦canonical_name=Facebook】.orca","com.google.android.youtube","com.android.chrome",
                  "com.【entity-instagram¦canonical_name=Instagram】.android","com.【entity-shopee¦canonical_name=Shopee】.vn"};

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  Shizuku.addRequestPermissionResultListener(this);
                  ScrollView scroll = new ScrollView(this);
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setPadding(40,40,40,40);
                  root.setBackgroundColor(Color.rgb(11,17,24));
                  scroll.addView(root);

                  TextView title = text("khandz fix lag\nOppo A16k + Shizuku", 30, Color.WHITE);
                  status = text("", 17, Color.rgb(138,255,90));
                  root.addView(title); root.addView(status);
                  root.addView(button("🔗 KẾT NỐI SHIZUKU", v -> connect()));
                  root.addView(button("⚡ FIX LAG NGAY", v -> fixLag()));
                  root.addView(button("✕ Đóng app chạy nền", v -> closeBg()));
                  root.addView(button("Tắt animation 0x", v -> anim("0")));
                  root.addView(button("Bật lại animation 0.5x", v -> anim("0.5")));
                  root.addView(button("Giới hạn 4 app nền", v -> run("cmd activity set-process-limit 4")));
                  log = text("", 14, Color.rgb(180,200,220));
                  root.addView(log);
                  setContentView(scroll);
                  refresh();
              }
              TextView text(String s,int size,int color){
                  TextView t=new TextView(this); t.setText(s); t.setTextSize(size); t.setTextColor(color);
                  t.setPadding(0,14,0,14); return t;
              }
              Button button(String s, android.view.View.OnClickListener c){
                  Button btn=new Button(this); btn.setText(s); btn.setTextSize(18); btn.setOnClickListener(c);
                  LinearLayout.LayoutParams p=new LinearLayout.LayoutParams(
                      ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT);
                  p.setMargins(0,10,0,10); btn.setLayoutParams(p); return btn;
              }
              void refresh(){
                  boolean alive = Shizuku.pingBinder();
                  boolean granted = alive && Shizuku.checkSelfPermission()==PackageManager.PERMISSION_GRANTED;
                  status.setText(!alive ? "Shizuku: CHƯA CHẠY\nMở app Shizuku, bật qua gỡ lỗi không dây trước"
                      : granted ? "Shizuku: ĐÃ KẾT NỐI ✓" : "Shizuku: đang chạy, bấm KẾT NỐI để cấp quyền");
              }
              void connect(){
                  if(!Shizuku.pingBinder()){ toast("Shizuku chưa chạy, mở Shizuku bật trước đã"); refresh(); return; }
                  if(Shizuku.checkSelfPermission()==PackageManager.PERMISSION_GRANTED){ toast("Đã kết nối rồi ✓"); refresh(); }
                  else Shizuku.requestPermission(0);
              }
              @Override public void onRequestPermissionResult(int code,int result){
                  toast(result==PackageManager.PERMISSION_GRANTED ? "Kết nối Shizuku thành công ✓" : "Bạn chưa cấp quyền Shizuku");
                  refresh();
              }
              boolean ready(){
                  if(!Shizuku.pingBinder() || Shizuku.checkSelfPermission()!=PackageManager.PERMISSION_GRANTED){
                      toast("Chưa kết nối Shizuku"); connect(); return false;
                  } return true;
              }
              void fixLag(){
                  if(!ready()) return;
                  StringBuilder cmd=new StringBuilder();
                  cmd.append("settings put global window_animation_scale 0;");
                  cmd.append("settings put global transition_animation_scale 0;");
                  cmd.append("settings put global animator_duration_scale 0;");
                  cmd.append("cmd activity set-process-limit 4;");
                  for(String p:bgApps) cmd.append("am force-stop ").append(p).append(";");
                  cmd.append("am kill-all; echo XONG");
                  run(cmd.toString());
              }
              void closeBg(){
                  if(!ready()) return;
                  StringBuilder cmd=new StringBuilder();
                  for(String p:bgApps) cmd.append("am force-stop ").append(p).append(";");
                  cmd.append("echo Da dong app nen");
                  run(cmd.toString());
              }
              void anim(String v){
                  if(!ready()) return;
                  run("settings put global window_animation_scale "+v+
                      ";settings put global transition_animation_scale "+v+
                      ";settings put global animator_duration_scale "+v+";echo Animation="+v);
              }
              void run(String cmd){
                  log.setText("Đang chạy lệnh qua Shizuku...");
                  new Thread(() -> {
                      String out;
                      try {
                          Process p = Shizuku.newProcess(new String[]{"sh","-c",cmd}, null, null);
                          BufferedReader r=new BufferedReader(new InputStreamReader(p.getInputStream()));
                          StringBuilder sb=new StringBuilder(); String line;
                          while((line=r.readLine())!=null) sb.append(line).append("\n");
                          p.waitFor(); out = sb.length()>0 ? sb.toString() : "Xong ✓";
                      } catch(Exception e){ out = "Lỗi: "+e.getMessage(); }
                      String result=out;
                      runOnUiThread(() -> { log.setText(result); refresh(); });
                  }).start();
              }
              void toast(String s){ Toast.makeText(this,s,Toast.LENGTH_LONG).show(); }
              @Override protected void onResume(){ super.onResume(); refresh(); }
              @Override protected void onDestroy(){ Shizuku.removeRequestPermissionResultListener(this); super.onDestroy(); }
          }
          EOF
      - run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: khandz-fix-lag-apk
          path: app/build/outputs/apk/debug/app-debug.apk
