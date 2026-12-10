<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Play Store with microG on Andarium

This records a one-device experiment, not a supported or guaranteed setup. It
worked on the Android 17 LineageOS 24 Andarium guest with Magisk 31.1,
microG Services 0.3.18.252432 and Play Store 54.9.11-34: the Store opened,
recognized the existing Google account, and installed an app. Other versions or
devices may require different permissions or fail entirely.

## Before starting

- Take an Andarium snapshot and know how to restore it if Android will not boot.
- Install microG Services and the genuine Google Play Store. microG Companion
  and the Play Store both use `com.android.vending`, so they cannot coexist.
  Add the Google account through microG if it is not already present.
- Enable Andarium's **Root** setting while Android is stopped, then start
  Android. Enable Android USB debugging and **ADB over network** in Andarium.
  Approve the ADB key in Android.
- In Magisk 31.1, open **Superuser**, tap **+**, find **Shell** or **adb**,
  and grant access. This version does not show a root-request prompt.
- On the Mac, install Android platform tools and ensure `adb` and
  `zip` are available. For a guest on the same Mac, connect with:

  ```sh
  adb connect 127.0.0.1:5555
  adb -s 127.0.0.1:5555 shell "su -c id"
  ```

  Confirm the output contains `uid=0`. For another device, use its own
  authorized ADB serial instead of the loopback address in the commands below.
  Do not expose network ADB unnecessarily.

**Security:** this makes Play Store a privileged system app, grants it access
to device accounts and users, and permits app installation without Android's
usual confirmation. Other privileged permissions may be granted by the OS
independently of the listed platform allowlist. The battery exemption permits
more background activity. Only proceed if you accept those risks.

## Create and install the Magisk module

The following captures the *already installed* Store APK from the target
device. It is not a distributable module. Do not copy the resulting APK or ZIP
to another device; repeat the procedure with that device's own Store.

1. In a Mac terminal, set the target and create a private temporary directory:

   ```sh
   DEVICE=127.0.0.1:5555
   adb -s "$DEVICE" shell "su -c 'test ! -e /data/adb/modules/andarium_play_store_test && test ! -e /data/adb/modules_update/andarium_play_store_test && echo clear'"
   ```

   Continue only if it prints `clear`. Stop if the module already exists; do
   not overwrite another experiment. Also check that
   `/data/local/tmp/andarium_play_store_test.zip` does not already exist:

   ```sh
   adb -s "$DEVICE" shell 'test ! -e /data/local/tmp/andarium_play_store_test.zip && echo clear'
   ```

   Then:

   ```sh
   WORK=$(mktemp -d "${TMPDIR:-/tmp}/andarium-store.XXXXXX")
   mkdir -p "$WORK/system/priv-app/AndariumPlayStore" "$WORK/system/etc/permissions"
   adb -s "$DEVICE" shell pm path com.android.vending
   ```

   Continue only if exactly one `package:` line is returned and it points to
   `/data/app/.../base.apk`. Split APKs, a system-installed Store, or a
   different package layout need separate investigation.

2. Copy the installed APK into the module and check that the copy is nonempty:

   ```sh
   APK=$(adb -s "$DEVICE" shell pm path com.android.vending | tr -d '\r' | sed 's/^package://')
   adb -s "$DEVICE" exec-out "su -c 'cat \"$APK\"'" > "$WORK/system/priv-app/AndariumPlayStore/AndariumPlayStore.apk"
   test -s "$WORK/system/priv-app/AndariumPlayStore/AndariumPlayStore.apk" && echo "APK copied"
   adb -s "$DEVICE" shell "su -c 'sha256sum \"$APK\"'"
   shasum -a 256 "$WORK/system/priv-app/AndariumPlayStore/AndariumPlayStore.apk"
   ```

   Stop if copying fails, the APK is empty, or the two SHA-256 hashes differ.

3. Create the module metadata:

   ```sh
   cat > "$WORK/module.prop" <<'EOF'
   id=andarium_play_store_test
   name=Andarium Play Store privilege test
   version=1
   versionCode=1
   author=Local
   description=Reversible Play Store permission experiment
   EOF
   ```

4. Create the platform permission allowlist used in the successful test:

   ```sh
   cat > "$WORK/system/etc/permissions/privapp-permissions-andarium-play.xml" <<'EOF'
   <?xml version="1.0" encoding="utf-8"?>
   <permissions>
     <privapp-permissions package="com.android.vending">
       <deny-permission name="android.permission.ALLOCATE_AGGRESSIVE"/>
       <deny-permission name="android.permission.BACKUP"/>
       <deny-permission name="android.permission.BATTERY_STATS"/>
       <deny-permission name="android.permission.CHANGE_COMPONENT_ENABLED_STATE"/>
       <deny-permission name="android.permission.CHANGE_DEVICE_IDLE_TEMP_WHITELIST"/>
       <deny-permission name="android.permission.CHANGE_OVERLAY_PACKAGES"/>
       <deny-permission name="android.permission.CLEAR_APP_CACHE"/>
       <deny-permission name="android.permission.CONNECTIVITY_INTERNAL"/>
       <deny-permission name="android.permission.DELETE_PACKAGES"/>
       <deny-permission name="android.permission.DUMP"/>
       <deny-permission name="android.permission.FORCE_STOP_PACKAGES"/>
       <permission name="android.permission.GET_ACCOUNTS_PRIVILEGED"/>
       <deny-permission name="android.permission.GET_APP_OPS_STATS"/>
       <deny-permission name="android.permission.GET_ROLE_HOLDERS"/>
       <deny-permission name="android.permission.HIDE_STATUS_BAR_NOTIFICATION"/>
       <permission name="android.permission.INSTALL_PACKAGES"/>
       <permission name="android.permission.INTERACT_ACROSS_USERS"/>
       <deny-permission name="android.permission.LOADER_USAGE_STATS"/>
       <deny-permission name="android.permission.MANAGE_ROLLBACKS"/>
       <permission name="android.permission.MANAGE_USERS"/>
       <deny-permission name="android.permission.OVERRIDE_COMPAT_CHANGE_CONFIG_ON_RELEASE_BUILD"/>
       <deny-permission name="android.permission.PACKAGE_USAGE_STATS"/>
       <deny-permission name="android.permission.PACKAGE_VERIFICATION_AGENT"/>
       <deny-permission name="android.permission.READ_PRIVILEGED_PHONE_STATE"/>
       <deny-permission name="android.permission.READ_RUNTIME_PROFILES"/>
       <deny-permission name="android.permission.READ_SYSTEM_GRAMMATICAL_GENDER"/>
       <deny-permission name="android.permission.REAL_GET_TASKS"/>
       <deny-permission name="android.permission.REBOOT"/>
       <deny-permission name="android.permission.SEND_DEVICE_CUSTOMIZATION_READY"/>
       <deny-permission name="android.permission.SEND_SAFETY_CENTER_UPDATE"/>
       <deny-permission name="android.permission.SEND_SMS_NO_CONFIRMATION"/>
       <deny-permission name="android.permission.START_ACTIVITIES_FROM_BACKGROUND"/>
       <deny-permission name="android.permission.STATUS_BAR"/>
       <deny-permission name="android.permission.SUBSTITUTE_NOTIFICATION_APP_NAME"/>
       <deny-permission name="android.permission.UPDATE_DEVICE_STATS"/>
       <deny-permission name="android.permission.WRITE_SECURE_SETTINGS"/>
       <permission name="com.android.permission.USE_INSTALLER_V2"/>
     </privapp-permissions>
   </permissions>
   EOF
   ```

   The allowlist is specific to the tested Store and Android version. Android
   enforces privileged permission allowlists; a different Store version can
   request additional permissions and prevent boot. For different versions,
   inspect and update the allowlist first. Do not disable global enforcement.

5. Package and install the module:

   ```sh
   (cd "$WORK" && zip -qr module.zip module.prop system)
   adb -s "$DEVICE" push "$WORK/module.zip" /data/local/tmp/andarium_play_store_test.zip
   adb -s "$DEVICE" shell "su -c 'magisk --install-module /data/local/tmp/andarium_play_store_test.zip'"
   ```

   Check for Magisk's `Done` message. Remove the temporary device ZIP after
   installation and keep or securely delete the local temporary directory
   according to your needs; it contains the Store APK.

   ```sh
   adb -s "$DEVICE" shell 'rm /data/local/tmp/andarium_play_store_test.zip'
   ```

6. Reboot Android. If Andarium returns to Home, start Android again with Root
   enabled. **ADB over network** resets on each run, so turn it back on and
   reconnect. If Android does not boot, use the snapshot to recover.

## Enable downloads and verify

Exempt the Store from battery restrictions; in this experiment its background
download service crashed without the exemption:

```sh
adb -s "$DEVICE" shell "su -c 'cmd deviceidle whitelist +com.android.vending'"
adb -s "$DEVICE" shell 'cmd deviceidle whitelist | grep com.android.vending'
adb -s "$DEVICE" shell 'dumpsys package com.android.vending | grep -E "android.permission.(MANAGE_USERS|GET_ACCOUNTS_PRIVILEGED|INTERACT_ACROSS_USERS|INSTALL_PACKAGES): granted|com.android.permission.USE_INSTALLER_V2: granted"'
```

Check that the exemption is listed and all five permissions are granted. Open
Play Store, confirm the existing account appears, and install an app. If it
fails, inspect Android's crash logs before making further changes; the previous
test also logged a `WRITE_SECURE_SETTINGS` denial, but installation succeeded
without granting that permission.

When finished, turn off **ADB over network**. Revoke Shell access in Magisk if
it is no longer needed.

## Rollback

In Magisk's **Modules** tab, disable or remove **Andarium Play Store privilege
test**, then reboot. Remove the battery exemption after reconnecting ADB:

```sh
adb -s "$DEVICE" shell "su -c 'cmd deviceidle whitelist -com.android.vending'"
```

Confirm the module is disabled or removed and verify the guest boots and the
Store's permissions have reverted. If boot or package state cannot be recovered,
restore the snapshot. Disabling the module does not automatically remove the
battery exemption.
