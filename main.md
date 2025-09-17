https://learn.microsoft.com/en-us/visualstudio/install/import-export-installation-configurations?view=vs-2022

{
  "policies": {
    "DisableAppUpdate": true,
    "DisableSystemAddonUpdate": true,
    "DisableFirefoxStudies": true,
    "DisableTelemetry": true,
    "AppAutoUpdate": false,
    "BackgroundAppUpdate": false,
    "DisablePocket": true,
    "FirefoxSuggest": false,
    "TranslateEnabled": false,
    "BlockAboutConfig": true,
    "Certificates": { "ImportEnterpriseRoots": true },
    "Preferences": {
      "browser.download.dir": "C:\\Users\\Public\\Downloads",
      "browser.search.suggest.enabled": false
    }
  }
}


Install (capture) — system-wide, silent, reproducible

Copy the signed MSI (preferred) to the packaging VM. Example silent MSI command (run elevated):

msiexec.exe /i "MozillaFirefox_x64_en-US.msi" /qn /norestart `
  INSTALL_DIRECTORY_PATH="C:\Program Files\Mozilla Firefox" `
  INSTALL_MAINTENANCE_SERVICE=false `
  PREVENT_REBOOT_REQUIRED=true `
  /L*V "C:\Windows\Temp\firefox_msi_install.log"


INSTALL_MAINTENANCE_SERVICE=false prevents the Mozilla Maintenance Service from being installed (good in air-gapped environments).

Use logging (/L*V) to capture install diagnostics. Supported MSI options and property names are documented by Mozilla. 
Mozilla Támogatás

(If you must use the EXE) the full installer supports silent via /S. EXE installs are simpler but provide fewer customization knobs than MSI; prefer MSI for enterprise deployments. 
Mozilla Támogatás

Place your policies.json into the distribution directory (inside the install path) before the first start of Firefox so settings are applied immediately. 
Mozilla Támogatás

(Optional) set MOZ_CRASHREPORTER_DISABLE=1 as a system environment variable in the packaging VM to stop Breakpad crash dialog/reporting if your policy requires no remote crash submissions. Alternatively use the policy/Preferences to disable automatic submission. 
firefox-source-docs.mozilla.org
+1
