This is a small program to help with the rather tedious task of getting pages from pdfs of the real books that you have bought into the MobileSheets Android app.

It combines two functions:
1) Extracting the pages from the pdf as picture files.
2) Displaying each song in turn and allowing the Artist, Title and set of pages making up the song to be entered, then moving them into a folder structure suitable for Batch Import into the MobileSheets Companion app.

# Extracting pages
To extract the pages from a pdf, go to _File/Extract Images..._ and enter the path to the pdf in the dialogue. You can use the ... Browse button to find it. When you press OK the images on all the pages will be extracted, in order, into a new folder on the desktop with the same name as the pdf (that folder must not already exist). Once it has finished, you could move the folder somewhere else if you want, but it's easiest to just leave it there until you have finished sorting out the songs. When it finishes the extract, the program will automatically go back to the main form and load the first song ready for identification.

Occasionally, there may be images in the pdf that can't be extracted. In my experience, these tend to be bad scans. The program will skip report the problem and skip them. If there are too many, you can cancel from the message box and the extract will stop.

You don't have to use this program to extract the pages. If you would rather use something else, make sure you end up with a folder containing just the image files (nothing else - not the pdf, for example) and that they are in the order that you want to process them, in particular that songs that go over several pages display in order in Explorer. You can then enter the folder path at the top of the main page, and press _Load_ to set up the first song for identification.