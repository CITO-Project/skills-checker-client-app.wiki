## Real world scenario animations

The Skills Checker tool is designed to help users to self assess their skills through the use of range of goal specific scenarios or ‘tasks’. Each task consists of a real world scenario that the user is asked to consider and rate how easy or difficult they would find completing that task in their daily lives.

The Skills Checker application currently includes 4 different ‘goals’, across 4 different contexts (personal, economic, education and social). This means that there are a total of 16 different tasks, each of which has an associated animated scenario. Each animation is realised as an MP4 video file that includes both visual elements and a audio track that provides a voice over that describes the scenario and explains the problem that the user is being asked to consider. In addition to the video file, there are associated subtitles that are captured in separate VTT files and played back with the video.

Each task animation follows a standard pattern consisting of 4 parts:

![image](https://user-images.githubusercontent.com/99421431/159955192-dcfed8ce-d663-4b20-b081-d3e1cf82dcbc.png)

### Animations

The table below lists all of the content developed for the Skills Checker application, the length of each animated video and the file name for the Irish English version of the animation. The duration quoted for each animation may differ slightly for the other localised versions of each animation but should be broadly consistent with the times listed. The naming convention used for the file names is <category>-scenario-<number>-<locale>.mp4

Animations were authored in Adobe Animate and rendered as MP4 videos at 24fps with a data rate of 920kbps. All rendered animations have a resolution of 1494 x 840. This resolution was considered to be appropriate for use during the CITO project trials as iPads were chosen by the project partners as the device that would be used. Additionally the higher resolution provides users on larger form factor devices such as laptops or desktop with an improved experience as it removes any blurriness that might result from scaling lower resolution video files. The impact on mobile users, who would need to download these higher resolution videos via a mobile network, was considered to be relatively low.

![image](https://user-images.githubusercontent.com/99421431/159958513-f00afde4-5723-4b0d-aeca-e304e7e2b70d.png)

### Subtitles

Rather than being integrated directly into the animated video files, the subtitles for each video are saved in an individual text files using the Web Video Text Tracks Format. This allows the wording and timing of the subtitles to be changed without the need to edit and render the video file itself. This approach was originally adopted with the aim of minimising the need to localise each individual video file to each country (Ireland, Norway and Malta).

The VTT files are retrieved by the Skills Checker when loading a video and played in parallel. If necessary, the styling of the subtitles can be adapted using CSS to adapt them to the specific needs of end users. The use of a separate captioning file in this way also provides additional flexibility, allowing the video to be played without the captions if/when appropriate. The default behaviour of the application is the look for a .VTT file with the same file name as the video being retrieved. For example if the application loads personalscenario-01-en-ie.mp4 it will attempt to retrieve the associated subtitles file personalscenario-01-en-ie.vtt. In addition to being supported by the Skills Checker application, VTT files are also supported by many online video platforms including YouTube.

### Example VTT file
Below is an example VTT file for personal-scenario-01. There are 3 different captions used for this video. Each caption has an associated start and end time. These are interpreted by the video player and used to determine when the caption should appear and disappear. Multiple lines of captioning can be displayed at any given time as illustrated by the first caption in the example.

![image](https://user-images.githubusercontent.com/99421431/159960312-fb0939a5-24dc-4f9b-bea9-eba6d2282c86.png)


## How can I adapt the animations? 

Each of the 17 animations were localised to the 3 countries in which the Skills Checker application will be trialled as part of the CITO project. This resulted in the creation of 51 individual animations. The main concerns when localising the animations included:

* **Language:** Any text elements in the animations such as timetables, job adverts, etc. were localised both by translating into native languages
(Norwegian) and also the preferred phrasing of the country in question (Malta). The narration for each video was also specific to each country with different recordings being made for Ireland, Norway and Malta. In the case of the Irish voice overs these were carried out by Learnovate where
as the Norwegian and Maltese voice overs were provided by the project partners in those countries.
* **Names, Locations, Currency:** The names and locations used in the scenarios illustrated by the animations were also adapted to the specific countries
* **Persona:** The persona used to represent the application was also adapted both to match the voice over but also to align with the country inquestion (e.g. Maria, the persona for the Maltese versions of the animations was given dark hair)


### Animation content 

The MP4 files of the completed animations are available in the three  different languages to [download](https://drive.google.com/uc?export=download&id=1YWiA2xa9OnD-CwdqXGlB8NUtMBGAmFYf ). To aid future localisation  and adaptation please see below for the specific links to the design assets that were used to create the animated content. These assets are free to 
download and will aid the reproduction of the animated content alongside the [storyboard files](https://drive.google.com/file/d/1yUL1VxCkqM6zgfdgSxKgNXXnnU-cBq8X/view?usp=sharing). 

### Sketch App

The following assets are free to download and to use without attribution from Sketch App:

* [Backgrounds](https://www.sketchappsources.com/free-source/3983-ira-illustrations-sketch-freebie-resource.html)
* [School Bus](https://www.sketchappsources.com/free-source/2238-colorful-city-icons-sketch-freebie-resource.html)
* [Icons; cloud, sun](https://www.sketchappsources.com/free-source/1842-extensive-weather-icons-pack-sketch-freebie-reosource.html)
* [Devices/Business](https://www.sketchappsources.com/free-source/3428-business-flat-illustrations-sketch-freebie-resource.html)
* [Car](https://www.sketchappsources.com/free-source/3840-connected-cars-landing-page-sketch-freebie-resource.html)
* [Fence](https://www.sketchappsources.com/free-source/2140-garden-icons-set-sketch-freebie-resource.html)
* [Phone/keyboard](https://www.sketchappsources.com/free-source/986-macbook-themed-keyboard-sketch-freebie-resource.html)

### Freepik

The following assets are available for free from Freepik if you download Freepik resources as a free user and include the attribution line "Designed 
by Freepik:

* [Italy Map](https://www.freepik.com/premium-vector/italian-map_2455042.htm) – Social Goal, Animation 2
* [Bus](https://www.freepik.com/free-vector/transport-traffic-vehicles-design_4875062.htm) – Social Goal, Animation 1
* [Books](https://www.freepik.com/premium-vector/colored-books-pack_812031.htm) – Social Goal, Animation 3; Education Goal, Animation 4
* [Spaghetti](https://www.freepik.com/free-vector/food-dish-collection_3671089.htm) – Social Goal, Animation 3
* [Plants](https://www.freepik.com/free-vector/horticulture-scenes-set_5971302.htm) – Social Goal, Animation 4
* [Thought Bubble](https://www.freepik.com/free-vector/group-speech-bubbles_5825567.htm) – Career Goal, Animation 1 and 2; Education Goal, Animation 2 and 3

### Shutterstock 

There are seven remaining assets that are licensed via Shutterstock. Shutterstock provides a 1 month free trial, which gives you access and keep up to 10 assets:

![image](https://user-images.githubusercontent.com/99421431/159963577-eb27d409-e7a4-4e04-a1d9-188d25c2fece.png)


Please see below for the links to the Shutterstock assets and where these assets are located in the animations:
* [Man in wheelchair](https://www.shutterstock.com/image-vector/teenage-boy-physical-disability-creation-set-1329106658) – Education Goal, Animation 2
* [Old woman](https://www.shutterstock.com/image-vector/old-lady-character-constructor-trendy-granny-687385303) – Social Goal, Animation 3
* [Woman tourist](https://www.shutterstock.com/image-vector/african-american-traveler-woman-animation-kit-1170657151) – Career Goal, Animation 1
* [Old man](https://www.shutterstock.com/image-vector/old-man-character-constructor-creation-set-692364727) – Social Goal, Animation 1; Personal Goal, Animation 4; Career Goal, Animation 4
* [Boy](https://www.shutterstock.com/image-vector/african-american-boy-constructor-diy-kit-1140251975) – Personal Goal, Animation 1
* [Woman](https://www.shutterstock.com/image-vector/doctor-character-constructor-female-creation-set-700234282) – Education Goal, Animation 1 and 3; Career Goal, Animation 4; Personal Goal, Animation 1
* [Man](https://www.shutterstock.com/image-vector/doctor-character-constructor-male-creation-set-687385225) – Education Goal, Animation 4; Personal Goal, Animation 3; Social Goal, Animation 2; Social Goal, Animation 4; Career Goal, Animation 2 and 3
* The avatars (Maria, Frank, Petra).

### Resources

Check out these resources below that will support the localisation and adaptation process:

* [Animation storyboard files](https://drive.google.com/uc?export=download&id=1yUL1VxCkqM6zgfdgSxKgNXXnnU-cBq8X) 
* [Animation audio files](https://drive.google.com/uc?export=download&id=1LVRx8yqIxd76YHUZA5EfyDJmF1PTntPn)
* [Animation subtitle files ](https://drive.google.com/uc?export=download&id=1YeCLMYTWu0lvFJgsPA8H44WbHAOocfTh) 
* [MP4 animation files (Norwegian, English, Maltese, and Simplified English versions)](https://drive.google.com/uc?export=download&id=1yUL1VxCkqM6zgfdgSxKgNXXnnU-cBq8X)


