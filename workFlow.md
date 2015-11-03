# workflow
    ## ectractRawText   
* [extractWikiPedia.jar](https://github.com/attardi/wikiextractor)
* add code(1.replace(' ','_')    2.</entity/>+ makeInternalLink(title, label).... ) in the  replaceInternalLinks(text)
 
* linux deal text : cat text Rawout.txt|grep -v '^\[\[....:  ' |grep .......   get entities2.txt
  
## finish Vocabulary
 ### Mention-entity
* meVocabulary.jar  
* main implement: extractVocabulary, loadvocabulary.
* **change first word of entity to upper, whether to change mention ????**

*add function:deleteNum(mention ,entityPro)
 ### entity-mention
* emVocabulary.jar
* main implement: extractvocabulary , loadvocabulary
* add function : outputvecMlist >> entity mention(sort by count)

