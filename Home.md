### Random code

Read a file and set its contents as an invisible iframe's src, access this data with the variable `idoc` in the console.

***

### Split paragraphs

Enter text (e.g. a book) into the textarea on the left, then on the right will appear the text split by its punctuation marks (line breaks added).

Also, select the type of quotation marks used from the drop-down menu to centre all the dialogue/quotes.

Press the red (left) and green (right) buttons on the far-right of the page to highlight and scroll to the previous or next line respectively.

Also, the green button will start reading aloud (TTS) from the next line if volume >=0.1; press the red button to stop the reading.

Has a draggable vertical bar that adjusts the max width of the split lines of text.

***

### File attributes.bat

Enter your (full) file/directory path (with or without quotes) and the console will print all the non-blank file attributes.

***

### 105_x_68m_Football_pitch_metric.svg

Vector image of a standard football pitch, completely in metric and with 12cm wide pitch markings (scaled).

***

### 105_x_68m_Football_pitch_metric.html

* Click with the left/right mouse buttons to put down a marker for the home/away team.
* Click on a marker with the middle mouse button to remove it.
* Click on a marker with any other mouse button and hold button down with any other button to drag it.
* Displays the distances to the left/right goal lines from the current cursor position.
* Team names in scoreboard are editable.

***

### crosshair circle with lines.ani

Cursor for windows:

![](https://i.imgur.com/M3hMK8W.png)

***

### unknown_files.reg

Sets all unknown file extensions to open with [HxD](https://mh-nexus.de/en/downloads.php?product=HxD20) by default; edit to set it to your own desired program.

***

### file_find_replacer.bat

For calling with another .bat file structured like so:

```
call "...\file_find_replacer.bat" "C:\Program Files\AvsPmod\plugins\" "avisynth_c.h"
call "...\file_find_replacer.bat" "C:\Program Files\AvsPmod\plugins\" "config.h"
...
```

The first string is the location of file_find_replacer.bat
The second string is both the directory containing the file named with the third string and the directory, along with its subdirectories, that will be searched for replacement.
The third string is the name of the files in the second string's subdirectories that will be replaced and the file in the second string's directory that will replace them.

e.g.

> C:\Root
> > test file.txt (new)
> > > subdir1
> > > > test file.txt (old)

> > > subdir2
> > > > test file.txt (old)

> > > subdir3

```
call "...\file_find_replacer.bat" "C:\Root" "test file.txt"
```

In this situation, the instances of "test file.txt" in subdir1 and subdir2 will be replaced by the one in C:\root

N.B. Does not work with hidden files.

***

### iFrame page switcher.html

Input URLs into the textarea (one per line) and switch between them.

N.B. Will need to use [this Chrome extension](https://github.com/crabshank/Chrome-Ignore-X-Frame), or another extension that ignores X-frame options, for this to work on most sites.