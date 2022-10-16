# How to set up as a dependency ?
It's simple to add Dimensional Expansion as a dependency to your mod.
### Step 1: Add the jitpack repository to your build file.
```gradle
repositories {
   maven { url 'https://api.docteam.tk' }
}
```
### Step 2: Add the jitpack repository to your build file.
Currently the last version is 0.6.1a for 1.19.2.
```gradle
dependencies {
                                                                              //1.19.2     //0.6.1a
    implementation 'net.killarexe.dimensional-expansion:dimensional-expansion-<mc-version>:<version>'
}
```
