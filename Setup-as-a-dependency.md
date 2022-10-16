# How to set up as a dependency ?
It's simple to add Dimensional Expansion as a dependency to your mod.
### Step 1: Add the docteam repository to your build file.
```gradle
repositories {
   maven { url 'https://api.docteam.tk' }
}
```
### Step 2: Add the repository in your build file.
Here is a table with the lastest versions with minecraft versions.
| MC Versions | DE Versions |
| ----------- | ----------- |
| 1.19.2      | [![Generic badge](https://img.shields.io/badge/release-0.6.1a-dark_green.svg)](https://shields.io/) |
| 1.19        | [![Generic badge](https://img.shields.io/badge/release-0.6a-dark_green.svg)](https://shields.io/) |
| 1.18.2      | [![Generic badge](https://img.shields.io/badge/release-0.5.1a-dark_green.svg)](https://shields.io/) |
| 1.18.1      | [![Generic badge](https://img.shields.io/badge/release-0.4.1a-dark_green.svg)](https://shields.io/) |
| 1.17.1      | [![Generic badge](https://img.shields.io/badge/release-0.2a-dark_green.svg)](https://shields.io/) |
| 1.16.4      | [![Generic badge](https://img.shields.io/badge/release-0.1a-dark_green.svg)](https://shields.io/) |
```gradle
dependencies {
    implementation 'net.killarexe.dimensional-expansion:dimensional-expansion-<mc-version>:<version>'
}
```
### Step 3: Add Dimensional Expansion as dependency on your mod TOML file
Here is an exemple:
```toml
[[dependencies.<modid>]]
    modId="dimensional_expansion"
    mandatory=true #false if not
    versionRange="[<version>, <version>)"
    ordering="NONE"
    side="BOTH"
```
