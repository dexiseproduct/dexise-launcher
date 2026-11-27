# Some Launcher releases

Installers and the update feed for Some Launcher. The source lives in a private
repository; only ships here.

The launcher reads `api.github.com/repos/someproduct/somelauncher-releases/releases/latest`:
the newest tag is compared with the running version, and the `*setup.exe` asset
is downloaded when the player clicks "Проверить обновление".

Do not delete old releases: installs on older versions need their own installer.
