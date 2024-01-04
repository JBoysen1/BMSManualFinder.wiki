# Welcome to BMS Manual Finder
If you have ever wanted to be able to search through the set of Falcon BMS manuals in one go to find information, try this out! 

Search for words or phrases or use "fuzzy" search to locate sections that contain your choice of keywords. Search results tell you what page in what manual to look up. Or why not simply press the link to open the page in a browser of your choice.

![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/c11b781b-43a6-4915-a2b2-9dff2cc8d1a0)


![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/22c0ad2b-74d2-4b17-b635-a7d3629c4fb5)


# Installation
Find releases here: https://github.com/JBoysen1/BMSManualFinder/releases/tag/v1.0-beta.6

Extract (unzip) to any location. Do try and avoid C:\Program Files\ or C:\Program Files (86)\\, since this will require always running with admin rights (elevation).


# First launch
Run the application "BMSManualFinder.exe"

The first time the program is run, an index needs to be built. Check the path on the upper left. If you have BMS installed, the path should be pre-filled and valid. If you run on a separate machine with the BMS Docs copied over, please fill out the path to the BMS Docs Folder of your choice.

Then press the Build Index button and wait for an "Index OK" message - it should take no more than 30-40 seconds.


# Next launch
If the index was built as part of first launch, the index is ready and does not need to be built again. This time the app might take a couple of seconds to launch because it reads the entire index.


# Searching
Enter a word or a phrase in the search box and press Enter or push the Search button. This will look for that particular word or phrase throughout the manuals.

To widen the search, try the Proximity or the Flex search options. They search for manual sections where the search words are close but not necessarily adjacent. Flex does the same thing but does not require all words in the phrase to be present, just most of them. As such, Flex will give the most hits. A pro-tip is to try Proximity first for fewer but more accurate results, then Flex for the widest search possible.

Below is an example of this versatility where info is wanted about the campaign priorities settings. The first search with the phrase "campaign priorities" yields no results, since those words are never stated right next to each other in the manuals. But turn on Proximity Search and the requested info appears:

![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/771b346a-c7b6-4401-8374-f60757380a22)

![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/69e13ab3-908f-4683-b007-374ced1a8c42)


# Details and configuration
By default, the tool searches through 11 Falcon BMS manuals - the 6 main manuals in the "Docs\00 BMS Manuals folder" and the -1 and -34 manuals for the F-16 and the F-15 and the VR guide document. You can adjust which manuals the tool should search by editing the "\Config\ManualList.cfg" file. Note that any modifications of this file requires the index to be rebuilt upon next launch.

With the standard 11 manuals to search through, the application can require use of up to 500 Mb of RAM while building the index. Subsequent launches require about half of that.

The 3 suggested browsers (Firefox, Chrome and Edge) have all been tested as able to open a pdf on a certain page from a deep link.

Deep links for browsers require that the path in "\Config\Browser.cfg" to the browser executable is valid. If the paths in the file do not match the installs on your PC, the file can be modified to make the deep-link feature work.

Right now Browser.cfg must have an entry for each of the 3 mentioned browsers, but not all 3 suggested browsers (Firefox, Chrome and Edge) need to be installed. If only one of them is installed, just make sure that the line in Browser.cfg for that browser contains a path to a valid executable. (This is work-in-progress right now. Later on, the plan is to let Browser.cfg fully decide which browsers can be used for lookup. This would be useful on systems where none of the three browsers are available but, eg. Opera is available).

# Other resources
The app has been announced on the Falcon BMS forums - please use that for issue reporting: https://forum.falcon-bms.com/topic/26457/bms-manual-search
