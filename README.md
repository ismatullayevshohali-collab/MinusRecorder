pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "MinusRecorder"
include(":app")
plugins {
    id("com.android.application") version "8.7.3" apply false
}
org.gradle.jvmargs=-Xmx2g
android.useAndroidX=false
plugins {
    id("com.android.application")
}

android {
    namespace = "uz.minus.recorder"
    compileSdk = 35

    defaultConfig {
        applicationId = "uz.minus.recorder"
        minSdk = 29
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
}
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.RECORD_AUDIO" />

    <application
        android:allowBackup="true"
        android:label="Minus Recorder"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
package uz.minus.recorder;

import android.Manifest;
import android.app.Activity;
import android.content.ContentValues;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.graphics.Color;
import android.media.MediaPlayer;
import android.media.MediaRecorder;
import android.net.Uri;
import android.os.Bundle;
import android.os.Environment;
import android.provider.MediaStore;
import android.view.Gravity;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;

import java.io.File;
import java.io.FileInputStream;
import java.io.InputStream;
import java.io.OutputStream;

public class MainActivity extends Activity {

    private static final int REQ_PICK = 1;
    private static final int REQ_MIC = 2;

    private Uri minusUri;
    private File voiceFile;
    private MediaRecorder recorder;
    private MediaPlayer minusPlayer;
    private MediaPlayer voicePlayer;
    private boolean recording = false;
    private boolean playing = false;

    private TextView status;
    private Button btnPick, btnRec, btnPlay;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        int pad = dp(24);
        LinearLayout root = new LinearLayout(this);
        root.setOrientation(LinearLayout.VERTICAL);
        root.setGravity(Gravity.CENTER_HORIZONTAL);
        root.setPadding(pad, pad * 2, pad, pad);
        root.setBackgroundColor(Color.WHITE);

        TextView title = new TextView(this);
        title.setText("Minus Recorder");
        title.setTextSize(26);
        title.setTextColor(Color.BLACK);
        root.addView(title);

        status = new TextView(this);
        status.setTextSize(16);
        status.setTextColor(Color.DKGRAY);
        status.setPadding(0, dp(16), 0, dp(24));
        status.setText("1) Minusni tanlang\n2) Quloqchin taqing\n3) Yozishni boshlang");
        root.addView(status);

        btnPick = makeButton("1. Minus (audio) tanlash");
        btnRec = makeButton("2. Yozishni boshlash");
        btnPlay = makeButton("3. Natijani tinglash (minus + ovoz)");
        btnRec.setEnabled(false);
        btnPlay.setEnabled(false);
        root.addView(btnPick);
        root.addView(btnRec);
        root.addView(btnPlay);

        setContentView(root);

        btnPick.setOnClickListener(v -> pickMinus());
        btnRec.setOnClickListener(v -> {
            if (recording) stopRecording();
            else startRecordingChecked();
        });
        btnPlay.setOnClickListener(v -> {
            if (playing) stopPlayback();
            else startPlayback();
        });
    }

    private Button makeButton(String text) {
        Button b = new Button(this);
        b.setText(text);
        b.setAllCaps(false);
        LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                LinearLayout.LayoutParams.WRAP_CONTENT);
        lp.setMargins(0, dp(8), 0, dp(8));
        b.setLayoutParams(lp);
        return b;
    }

    private int dp(int v) {
        return Math.round(v * getResources().getDisplayMetrics().density);
    }

    // ---------- Minus tanlash ----------

    private void pickMinus() {
        Intent i = new Intent(Intent.ACTION_OPEN_DOCUMENT);
        i.addCategory(Intent.CATEGORY_OPENABLE);
        i.setType("audio/*");
        startActivityForResult(i, REQ_PICK);
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == REQ_PICK && resultCode == RESULT_OK && data != null) {
            minusUri = data.getData();
            btnRec.setEnabled(true);
            status.setText("Minus tanlandi.\nQuloqchin taqing (aks holda minus mikrofonga qoʻshilib ketadi), "
                    + "keyin yozishni boshlang.");
        }
    }

    // ---------- Yozish ----------

    private void startRecordingChecked() {
        if (checkSelfPermission(Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(new String[]{Manifest.permission.RECORD_AUDIO}, REQ_MIC);
            return;
        }
        startRecording();
    }

    @Override
    public void onRequestPermissionsResult(int code, String[] perms, int[] results) {
        super.onRequestPermissionsResult(code, perms, results);
        if (code == REQ_MIC && results.length > 0 && results[0] == PackageManager.PERMISSION_GRANTED) {
            startRecording();
        } else if (code == REQ_MIC) {
            status.setText("Mikrofonga ruxsat berilmadi. Sozlamalardan ruxsat bering.");
        }
    }

    @SuppressWarnings("deprecation")
    private void startRecording() {
        if (minusUri == null) return;
        try {
            voiceFile = new File(getCacheDir(), "voice_" + System.currentTimeMillis() + ".m4a");

            recorder = new MediaRecorder();
            recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
            recorder.setOutputFormat(MediaRecorder.OutputFormat.MPEG_4);
            recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AAC);
            recorder.setAudioEncodingBitRate(128000);
            recorder.setAudioSamplingRate(44100);
            recorder.setOutputFile(voiceFile.getAbsolutePath());
            recorder.prepare();

            minusPlayer = new MediaPlayer();
            minusPlayer.setDataSource(this, minusUri);
            minusPlayer.prepare();
            minusPlayer.setOnCompletionListener(mp -> {
                if (recording) stopRecording();
            });

            recorder.start();
            minusPlayer.start();

            recording = true;
            btnRec.setText("Yozishni toʻxtatish");
            btnPick.setEnabled(false);
            btnPlay.setEnabled(false);
            status.setText("Yozilmoqda... minus ijro etilmoqda.");
        } catch (Exception e) {
            status.setText("Xatolik: " + e.getMessage());
            releaseRecording();
        }
    }

    private void stopRecording() {
        try {
            if (recorder != null) recorder.stop();
        } catch (RuntimeException ignored) {
            // juda qisqa yozuv boʻlsa stop() xato berishi mumkin
        }
        releaseRecording();

        recording = false;
        btnRec.setText("2. Yozishni boshlash");
        btnPick.setEnabled(true);

        if (voiceFile != null && voiceFile.exists() && voiceFile.length() > 0) {
            btnPlay.setEnabled(true);
            saveToMusicFolder();
        } else {
            status.setText("Yozuv saqlanmadi. Qaytadan urinib koʻring.");
        }
    }

    private void releaseRecording() {
        if (recorder != null) {
            recorder.release();
            recorder = null;
        }
        if (minusPlayer != null) {
            try { minusPlayer.stop(); } catch (IllegalStateException ignored) { }
            minusPlayer.release();
            minusPlayer = null;
        }
    }

    // Ovoz yozuvini Music/MinusRecorder papkasiga saqlash
    private void saveToMusicFolder() {
        try {
            String name = "ovoz_" + System.currentTimeMillis() + ".m4a";
            ContentValues cv = new ContentValues();
            cv.put(MediaStore.Audio.Media.DISPLAY_NAME, name);
            cv.put(MediaStore.Audio.Media.MIME_TYPE, "audio/mp4");
            cv.put(MediaStore.Audio.Media.RELATIVE_PATH, Environment.DIRECTORY_MUSIC + "/MinusRecorder");
            Uri out = getContentResolver().insert(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, cv);
            if (out == null) throw new Exception("MediaStore xatosi");
            try (InputStream in = new FileInputStream(voiceFile);
                 OutputStream os = getContentResolver().openOutputStream(out)) {
                byte[] buf = new byte[8192];
                int n;
                while ((n = in.read(buf)) > 0) os.write(buf, 0, n);
            }
            status.setText("Saqlandi: Music/MinusRecorder/" + name
                    + "\nNatijani tinglash tugmasi minus va ovozni birga ijro etadi.");
        } catch (Exception e) {
            status.setText("Yozuv bor, lekin papkaga saqlashda xato: " + e.getMessage());
        }
    }

    // ---------- Tinglash (minus + ovoz birga) ----------

    private void startPlayback() {
        try {
            minusPlayer = new MediaPlayer();
            minusPlayer.setDataSource(this, minusUri);
            minusPlayer.prepare();

            voicePlayer = new MediaPlayer();
            voicePlayer.setDataSource(voiceFile.getAbsolutePath());
            voicePlayer.prepare();
            voicePlayer.setOnCompletionListener(mp -> stopPlayback());

            minusPlayer.start();
            voicePlayer.start();

            playing = true;
            btnPlay.setText("Toʻxtatish");
            btnRec.setEnabled(false);
            status.setText("Ijro etilmoqda...");
        } catch (Exception e) {
            status.setText("Ijro xatosi: " + e.getMessage());
            stopPlayback();
        }
    }

    private void stopPlayback() {
        if (minusPlayer != null) {
            try { minusPlayer.stop(); } catch (IllegalStateException ignored) { }
            minusPlayer.release();
            minusPlayer = null;
        }
        if (voicePlayer != null) {
            try { voicePlayer.stop(); } catch (IllegalStateException ignored) { }
            voicePlayer.release();
            voicePlayer = null;
        }
        playing = false;
        btnPlay.setText("3. Natijani tinglash (minus + ovoz)");
        btnRec.setEnabled(true);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        releaseRecording();
        stopPlayback();
    }
}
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
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.10.2
      - name: Build debug APK
        run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: MinusRecorder-apk
          path: app/build/outputs/apk/debug/app-debug.apk
