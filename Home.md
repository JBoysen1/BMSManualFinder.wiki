# Welcome to BMS Manual Finder
If you have ever wanted to be able to search through the set of Falcon BMS manuals in one go to find information, try this out! 

Search for words or phrases or use "fuzzy" search to locate sections that contain your choice of keywords. Search results tell you what page in what manual to look up. Or why not simply press the link to open the page in a browser of your choice.

![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/c11b781b-43a6-4915-a2b2-9dff2cc8d1a0)


# Installation
Find releases here: https://github.com/JBoysen1/BMSManualFinder/releases/tag/v1.0-beta.7

There are two .zip downloads under Assets. Choose the smaller one, BMSManualFinder_beta6.zip. (The larger one is relevant only as a workaround, see below).

With either download, extract (unzip) to any location. Do try and avoid C:\Program Files\ or C:\Program Files (86)\\, since this will require always running with admin rights (elevation).


# First launch
Run the application "BMSManualFinder.exe". 

The first time the program is run, an index needs to be built. Check the path on the upper left. If you have BMS installed, the path should be pre-filled and valid. If you run on a separate machine with the BMS Docs copied over, please fill out the path to the BMS Docs Folder of your choice.

Then press the Build Index button and wait for an "Index OK" message - it should take no more than 30-40 seconds.

If launching gives a .NET Desktop Runtime message like

![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/a0d3a47c-72d4-4517-9177-cb55e95d856d)

you should download the larger "standalone" version of the app from Assets. It comes with all necessary runtimes included. 


# Next launch
If the index was built as part of first launch, the index is ready and does not need to be built again. This time the app might take a couple of seconds to launch because it loads the index first.


# Searching
Enter a word or a phrase in the search box and press Enter or push the Search button. This will look for that particular word or phrase throughout the manuals.

To widen the search, try the Proximity or the Flex search options. They search for manual sections where the search words are close but not necessarily adjacent. Flex does the same thing but does not require all words in the phrase to be present, just most of them. As such, Flex will give the most hits. A pro-tip is to try Proximity first for fewer but more accurate results, then Flex for the widest search possible.

Below is an example of this versatility where info is wanted about the campaign priorities settings. The first search with the phrase "campaign priorities" yields no results, since those words are never stated right next to each other in the manuals. But turn on Proximity Search and the requested info appears:

![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/771b346a-c7b6-4401-8374-f60757380a22)

![image](https://github.com/JBoysen1/BMSManualFinder/assets/19960057/69e13ab3-908f-4683-b007-374ced1a8c42)


# Details and configuration

The BMS docs do not change between releases, so each time a new release or hotfix comes out we just need to rebuild the index once to be up-to-date until next release.

## Manuals covered by the app

By default, the tool searches through 12 Falcon BMS manuals - the 6 main manuals in the "Docs\00 BMS Manuals folder", the -1 and -34 manuals for the F-16 and the F-15, the brevity guide and the VR guide document.

Which manuals the tool should search can be customized by editing the "\Config\ManualList.cfg" file. Note that any modifications of this file requires the index to be rebuilt upon next launch.

With the standard 12 manuals to search through, the application can require use of up to 500 Mb of RAM while building the index. Subsequent launches require about half of that.

## Custom edits to manuals
In case anyone does custom edits of the manuals, searching that text can work too. So if you add something to “TO 1F-16CMAM-1 BMS.pdf” and leave the edited version under the Docs tree, rebuild the index to include that. That enables you to search for your own custom text afterwards in the app.

Another approach could be to make an own copy of, say, “TO 1F-16CMAM-1 BMS.pdf”, edit it and rename it to “TO 1F-16CMAM-1 BMS Custom.pdf” and leave it somewhere under the Docs tree. Then just add that new filename to Manual.Cfg, rebuild the index and you should be good to go.

## Location of Docs

The index is built from the path given on the top left, say, "F:\Falcon BMS 4.37\Docs". Any subfolder below that is scanned for the manuals mentioned in the "\Config\ManualList.cfg" file. 

If running on a machine with BMS installed the app will suggest the Docs subfolder under the BMS install as top-level folder. If running on a machine without BMS, the app is unable to suggest a top-level path so you need to enter one yourself. 

Note that if you have docs under theater installs in BMS that you would like to index for searching, they are not found under the main Docs folder. In this case, you should index from one level higher, basically the BMS main folder "F:\Falcon BMS 4.37" and also add the theater docs filenames to the "Config\ManualList.cfg" file to get them included in the index.

## Browsers
As from Beta-v6, the app detects installed browsers and sets them up for use with deep-links to manual pages. It will always include the system default browser and up to 2 other browsers.

The Config\Browser.cfg can be used if you would like to add and use an additional non-installed browser that could not be detected by methods relying on install check. In that case, add a line in the Browser.cfg with information for the extra browser.

## Misc
From Beta-v6 the app writes events to a log-file in the Log\ subfolder. The file can be useful for troubleshooting any issues.


# Other resources
The app has been announced on the Falcon BMS forums - please use that for issue reporting: https://forum.falcon-bms.com/topic/26457/bms-manual-search
