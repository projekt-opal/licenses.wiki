Steps to anonymize Java code:

* Check: upb, dice, opal, wilke  
  * `grep -riE "upb|dice|opal|wilke" ./src/`
  * `grep -iE "upb|dice|opal|wilke" ./*`
  * r recursive
  * i Ignore uppercase vs. lowercase.
  * E extended-regexp
* Rename packages `org.dice_research.opal` to `org.example`
* Replace author lines  
  SHA256(Adrian Wilke) = '33a1cc8d616a72f953d8e15274194bcd5aac2b78fbe6b4a4d1a911e0f2ef00cd'  
  `find ./src/ -type f -exec sed -i 's/Adrian Wilke/33a1cc8d616a72f953d8e15274194bcd5aac2b78fbe6b4a4d1a911e0f2ef00cd/g' {} \;`
* Manual replacements
* Pushing code to GitHub using another login is hard, the upload form can be used instead