- manually checked off all the Mallory documents to add them to favourites on the site, and then downloaded the .csv and the archive xml links

- many letters contain direct transcriptions, just descriptions, and the image files contain somewhat similar URLs, might OSD?
	- the writing is very messy, the OSD we learned how to use in class would make so many errors that even with some automation it would take forever to clean everything up

- opening the .csv, think I might be able to turn this into a. relationship network, b. letter network (directed), and c. possibly temporal letter network?
- should also use openrefine to clean up the data a little 
	- upon examining the data, any relationship/directed letter network would almost entirely be just between george mallory and ruth mallory, not very exciting. very cute that he wrote his wife so often and said sweet things about her, though.
	- could I use palladio's map function and clean up dates and locations?

- saved a backup unedited copy

using libreoffice to do a first tidy-up and then moving to openrefine
- starting by manually deleting all blank columns
- for the purpose of the network, the lack of details on files "image 1" to "image 4" are not useful, deleting them
- for the purposes of this exercise, deleting columns that aren't useful for sorting into location, sender/recipient, or date
- removing sonnets, they came attached with letters usually
- letters TO george mallory are formatted differently in their summaries than the ones written FROM him. separating them into two .csvs so that I can work with them separately to figure out the important aspects of them

cleaning
- separated description by first line break to isolate the location part of the description
- using facets to merge a lot of locations, like the ones that list France with a date or "during the battle of the somme" -> somme river, france
- ran through all the keying functions to see how many facet cleanups could be made
- still had to fix a number of them manually because details weren't consistently formatted
- only one blank location for a letter where the prior location was england and the following location was wales, can't determine what it should be

historiographical decisions about location, a la the brey tutorial: 
- kharta shikar -> kharta
- Tingkye Dzong -> Dinggyê Township modern location name
- Gnatong -> Nathang Valley
- Sedongchen - > Padamchen source: https://www.gutenberg.org/files/39421/39421-h/39421-h.htm
- making the decision to lump all base camps in as mount everest - simpler readout and avoids unclear differences between camps, both within this context and with the potential that locations have changed over the past hundred years
- attempting to correlate ship letters to their closest or mentioned locations
- newcastle is hopefully newcastle-upon-tyne

coordinates were fairly easy to find through wikipedia, and seem to work as intended with preliminary palladio tests
- took forever to add even with using openrefine to fill all cells with the same location, but not sure there's a faster way

cleaning up dates:
- first step, consolidate multi-date letters to the last date in the list

MCPP/GM/3/1/1921/1 Letter from George to Ruth Mallory, April 1921 is being excluded from visualization because both date and location are unclear 

transformed from d/m/y to y/m/d with `value.toDate()` command
formatted date by creating new column and using `value.toString("yyyy-MM-dd")`

MCPP/GM/3/1/1915/1 Letter from George to Ruth Mallory, July 1915
- given a date of 1915-07-01 because the month and year are all that are provided and there are no letters prior to this one sent in July

MCPP/GM/3/1/1915/3 Letter from George to Ruth Mallory, July 1915
- given a date of 1915-07-30 because the previous message was on the 29th, the following was on the 31st, and the letter makes mention of Friday - the 29th of July was a Friday in 1915

MCPP/GM/3/1/1916/2 and MCPP/GM/3/1/1916/3, both Letter from George to Ruth Mallory, January 1916
- given dates of 1916-01-01 due to lack of date, even though there is already one letter properly dated to then. hoping that other factors (i.e. reference code) keep them in the correct order

MCPP/GM/3/1/1917/43 to MCPP/GM/3/1/1917/46
- given date of 1917-07-01 because only the month is provided

MCPP/GM/3/1/1922/2 
- given date of 1922-03-15 to place it in the middle of the month and with a date before the next letter and after the previous one

MCPP/GM/3/1/1914/19
provided location of Oxford because previous letter written the same day was located there

- installed merlot theme successfully
- not in love with the "fork me on github" banner but the rest of the theme is the most fun in the list. everything else feels too boring, too ugly, too tonally wrong for the project, or a combination thereof.

- the theme provides instructions on giving a title and description through the config file, but a failure to build tells me a colon cannot be present in this description. I'm sure there's some way to make it work in markdown, but for this specific use case it's no big deal and I'll just skip it.

- entering information, links, and horizontal lines is fairly easy, but when entering a picture, it tries to squish it to the width of the column rather than shrinking it while preserving its ratio.
	- I can see it's using html and introduced some size tags. what happens when I remove those?
	- yes!

- can't seem to figure out how to provide direct download links on a github page, I was hoping to add one in each section for its given .csv and nothing online is explaining it clearly. I will just add a link to a repository folder for them.

- creating another page to list all the data changes was thankfully fairly easy! for some reason the headers do not want to update when I change their size but if that's the only issue I will survive
	- seems to have fixed itself when I added a bigger header to the top of the page

- this open notebook feels weirdly short for how much time I put into this, but I guess most of the work was data cleanup?
