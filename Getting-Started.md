# How to download the library?
_ If you are new to modding with 3rd parties libraries, you probably want to take a closer look to the following._

Add the Modrinth's Maven Repository in build.gradle:
```groovy
    repositories {
        maven {
		    name = 'Modrinth'
		    url = 'https://api.modrinth.com/maven'
		    content {
			includeGroup 'maven.modrinth'
		}
	}
    }
```
Then, add the mod implementation, still in build.gradle:

```groovy
    dependencies{
        //other dependencies
        modImplementation("maven.modrinth:the-spell-library:${project.the_spell_library_version}")
    }
```

Then add the version variable in gradle.properties. Replace the version below by the version number of the library you want. You can find the best version for you on modrinth. This ensure you to have a fast access to the version:
```ini
    the_spell_library_version= <version>
```