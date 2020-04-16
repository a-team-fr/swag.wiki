## Installation from standalone package
* Windows <details><summary>(installation details)</summary>
  * From the [release page](https://github.com/a-team-fr/swag/releases/latest), download the [Inno setup](https://jrsoftware.org/isinfo.php) installer
  * Proceed with the setup 
</details>

* GNU Linux <details><summary>(installation details)</summary>
  * From the [release page](https://github.com/a-team-fr/swag/releases/latest), download the AppImage container.
  * Set the executable flag : 'chmod u+x swag*.AppImage'
  * Launch
</details>

* macOS >=10.13 <details><summary>(installation details)</summary>
  * From the [release page](https://github.com/a-team-fr/swag/releases/latest), download the DMG container.
  * Open the container and move the Swap.app into your applications folder
  * Authorize execution of swag from the security panel of the sytem settings
</details>


## Installation from source
It is strongly advised to use the latest stable Qt version (Qt5.14.1 at the time of the project start).

1. git clone the project and get its submodules
```
git clone https://github.com/a-team-fr/swag.git
git submodule update --init
```

2. Open the project with QtCreator

3. Build & run