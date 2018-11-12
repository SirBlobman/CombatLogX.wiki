# Creating a CombatLogX Expansion (Beta)

## Setting up your workspace
1. Download this repository using GitHub Desktop or as a ZIP file<br/>
If you used a zip file, make sure to extract it into a folder first
2. Open a terminal or command prompt and type `mvn clean install`
3. Create a new maven project and add the following into the `pom.xml`
```xml
<dependencies>
    <dependency>
        <groupId>com.SirBlobman.combatlogx</groupId>
        <artifactId>CombatLogX-API</artifactId>
        <version>9.0.0.0</version>
    </dependency>
</dependencies>
```

4. You can now create an expansion. Examples are provided [Here](https://github.com/SirBlobman/CombatLogX/tree/master/new/expansion)