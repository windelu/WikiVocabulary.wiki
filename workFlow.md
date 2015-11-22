# workflow
## 1、ectractRawText   
* [extractWikiPedia.jar](https://github.com/attardi/wikiextractor)
* add code(1.replace(' ','_')    2.</entity/>+ makeInternalLink(title, label).... ) in the  replaceInternalLinks(text)
 
* linux deal text : cat text Rawout.txt|grep -v '^\[\[....:  ' |grep .......   get entities2.txt
  
## 2、finish Vocabulary


### Entity-mention
* emVocabulary.jar
* main implement: extractvocabulary , loadvocabulary
* add function : outputvecMlist >> entity mention(sort by count)
* save the first five  and  get the text that every line is [[entity|mention]]

### Mention-entity
* meVocabulary.jar  
* main implement: extractVocabulary, loadvocabulary.
* **change first word of entity to upper, whether to change mention ????**
* 遇到//[//[...//]//]这样的，entity改变大写，那么mention呢？？
* add function:deleteNum(mention ,entityPro)

