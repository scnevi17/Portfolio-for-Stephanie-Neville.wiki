Welcome to the Portfolio-for-Stephanie-Neville wiki!

##Portfolio 2

For this portfolio submission I first uploaded a script (collecttextscript.sc) that collected the non-XML text from my XML editions of each of my Jerome manuscripts. This way I can look at the text without the various tags I used when marking up the manuscripts.

Next, I uploaded a .txt file of each of the manuscript texts (parsedGeneva49.txt and parsedStGallen298.txt) after I ran that initial scripts on them, leaving only the non-XML text available.

I also uploaded two files (StGallenCells and Geneva49Cells) that I got after running the collecttextscript. These files represent the individual cells from each of the manuscripts. There is a line in the collecttextscript that I intended to use to remove the empty cells, or the spatia, from the texts, but it does not fully run at this time. Thus, the collecttextscript needs a bit of adjusting, and I will re-run this script on my full texts once I accomplish this. However, in the meantime, I can still use the folders containing all of the cells, which I created using the collecttextscript with that non-readable line extracted.

I also uploaded a script that allowed me to find the distinct words in a document and then send those distinct words to Perseus in order to find the lexicon entries for each (morphology.sc). I had a document where I saved the non-XML text from both of my manuscripts, which is also saved in my portfolio for reference as a .txt file. I ran this script on the file with materials from both manuscripts.

Next, I uploaded a .csv file for the results from Perseus (OrganizedLexicon2mss.csv) that included the distinct words between both manuscripts and the lexicon entry for each. Each entry is located on a separate line in the file.

I uploaded the script that I will use to align my texts (alignedtext.sc). There is a small piece that I am missing at this time, but it is close to completion. This text will align each of the texts sans XML tags with the parsed results I received from Perseus. 

I uploaded the script that I will use to remove the stop words from my aligned text (stoplist2.txt). I got this list by finding the distinct words between my two manuscripts and removing the most frequent ones. I also have a list that I can use to remove only the numbers from my texts (NumberList.txt). These numbers also appear in my stop list.

##Portfolio 3
For Portfolio 3, I have uploaded my working topic modelling script that I will run on my aligned text (alignedtext.sc). I have decided to approach this project using topic modelling because I am interested in seeing the patterns of words in both of the texts. 

First, I want to look at the two texts in conjunction with one another to see if there are any patterns in the presentation of these historical facts in the "Chronicle." For example, is the composition formulaic, or was each event recorded as a separate entity? This could also give me insight into the number of voices that went into the composition. For example, if there are two strong patterns of presentation for similar types of events, this could indicate that there were two people (at least) that played a large role in its creation. 

Second, I want to compare the patterns between these two manuscripts. As they are both from the same century, I do not expect to find vast differences in this are. However, any such differences could provide insight into variations in the historiography of each of the manuscripts as well as variations in the geographic dialects that could have been involved in the transmission of each of these texts.