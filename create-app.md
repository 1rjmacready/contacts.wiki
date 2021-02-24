#### Go to the [Spring Initializer](https://start.spring.io/) and select the following fields

![](https://github.com/1rjmacready/contacts/blob/main/images/Screen_Shot_2021-02-22_at_6.53.03_AM.jpg)

Note: the mark-up for the image above

`![](https://github.com/1rjmacready/contacts/blob/main/images/Screen_Shot_2021-02-22_at_6.53.03_AM.jpg)` 

was generated with the following script (it is good to know a bit of scripting):
```
#!/bin/bash
# replaces spaces with underscores from the file names in the current directory
for f in *\ *; do mv "$f" "${f// /_}"; done

for f in `ls Screen*`; do
  echo "![](https://github.com/1rjmacready/contacts/blob/main/images/$f)"
done
```

I have a Mac, this really comes in handy when you are studying for a certification. I might be watching a course on AWS, maybe something to study for a certification and I'll keep hitting [CMD-SHIFT-4] and generating a bunch of screen shots (on Mac, default name for screen shots start with `Screen Shot`). I run the script above after I go through a section, I upload the images and then just paste the generated markdown for all the images and paste them in a wiki page and I can study on the train ride into town. If you are doing screenshots from acloudguru, pluralsite, etc.., this repository must be private since those images are not yours to share with others.

[Home](https://github.com/1rjmacready/contacts/wiki)



