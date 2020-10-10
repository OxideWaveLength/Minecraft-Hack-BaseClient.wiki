# Exporting the client
This wiki is all about exporting your client and making it possible to launch it from the Minecraft launcher

* [Jar File](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#Jar-File)
  * [Eclipse](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#Eclipse)
  * [IntelliJ Idea](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#IntelliJ-Idea)
*  [JSon File](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#JSon-File)

## Jar File
### Eclipse
#### Note: Expand any point to see an image
<details>
  <summary>1. Right click the Client project</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94663161-a1daeb80-0309-11eb-8774-abe330c52529.png"></img>
</details>
<details>
  <summary>2. Click "Export" inside of the context menu that shows up</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94670678-27af6480-0313-11eb-849e-c932ed872fa4.png"></img>
</details>
<details>
  <summary>3. Expand the "Java" section</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94662916-588a9c00-0309-11eb-913f-13183c95c6c5.png"></img>
</details>
<details>
  <summary>4. Click on "JAR File"</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94663424-f3837600-0309-11eb-80e8-2b542a1ffe26.png"></img>
</details>
<details>
  <summary>5. Click "Next"</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94663347-d64ea780-0309-11eb-822a-c3c9adaaa730.png"></img>
</details>
<details>
  <summary>6. Expand "Client"</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94669314-5debe480-0311-11eb-9f56-8302da6f4c8a.png"></img>
</details>
<details>
  <summary>7. Uncheck, if checked, ".settings", "jars", "libs" to the left and ".classpath" and ".project" to the right</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94669321-5fb5a800-0311-11eb-8c00-a6d15644d66b.png"></img>
</details>
<details>
  <summary>8. Click on "Browse"</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94669326-604e3e80-0311-11eb-9434-4d758c468513.png"></img>
</details>
<details>
  <summary>9. Navigate to your ".minecraft" folder</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94672677-e076a300-0315-11eb-8ae1-2c835acd9a1a.png"></img>
</details>
<details>
  <summary>10. Enter the versions folder</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94670353-bf608300-0312-11eb-8259-56e2e90ec52f.png"></img>
</details>
<details>
  <summary>11. Create a new folder named after your client<sup><a href="https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#1">1</a></sup></summary>
  <img src="https://user-images.githubusercontent.com/60556091/94670355-bff91980-0312-11eb-9e02-e40aa253a7d5.png"></img>
</details>
<details>
  <summary>12. Enter the folder you have just created</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94671866-ba9cce80-0314-11eb-9c20-aaf323fa71b0.png"></img>
</details>
<details>
  <summary>13. Copy the folder's name inside of the "File Name" box<sup><a href="https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#2">2</a></sup></summary>
  <img src="https://user-images.githubusercontent.com/60556091/94670357-bff91980-0312-11eb-86c1-0b6bad58d487.png"></img>
</details>
<details>
  <summary>14. Click "Save"</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94670360-c091b000-0312-11eb-9349-88997a070d0e.png"></img>
</details>
<details>
  <summary>15. Click "Finish"</summary>
  <img src="https://user-images.githubusercontent.com/60556091/94670361-c091b000-0312-11eb-87fa-c593d59acfcd.png"></img>
</details>

16. [Copy the assets folder](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#copy-the-assets-folder)

***

### IntelliJ Idea
#### Coming soon

***

### Copy the "assets" folder
1. Open Vanilla/Optifine's 1.8.8 jar using a program that works with zip files
2. Open your exported jar using the same program or a similar one
3. Copy over the "assets" folder from the 1.8.8 jar into your exported client's

***

## JSon File

1. Download the [JSon file](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/files/5303989/BaseClientJson.zip) (as zip)
2. Unzip the file
3. Move the file inside of your client's folder
4. Rename the file to your client's name[<sup>2</sup>](https://github.com/OxideWaveLength/Minecraft-Hack-BaseClient/wiki/Exporting-the-client#2) (keeping the json extension)
5. Open the file and replace "BaseClient" on the second line with your client's name
6. Save and close the file


Now your version should be visible inside of the Minecraft launcher, above the 1.8.8 version

***

#### 1
Your folder's name must not contain spaces, use underscores ('-') instead
#### 2
This file's name must be the exact same as the folder's. It *is* case sensitive.