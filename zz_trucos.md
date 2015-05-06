Tips varios. Sección oculta. 2015.05.06


### Wiki GitHub

Información:  
https://help.github.com/categories/wiki/  
https://help.github.com/articles/about-github-wikis/  

Ejemplos interesantes:  
https://github.com/ethereum/wiki/wiki



#### Sintaxis Markdown

Ejemplo uso etiquetas markdown:  
https://guides.github.com/features/mastering-markdown/



#### Emoji interesantes  
http://www.emoji-cheat-sheet.com/

:white_medium_small_square:
:black_medium_square:
:white_medium_square:
:black_large_square:
:white_large_square:
:white_check_mark:
:black_square_button:
:white_square_button:
:black_circle:
:white_circle:
:red_circle:
:large_blue_circle:


#### PANDOC 

Tool en Linux, pasa de ODT a formato markdown.  
http://pandoc.org/README.html

EJEMPLO USO:  
Destino markdown y origen HTML:  
`pandoc input.html -t markdown_github -o output`


To convert it to HTML, use this command:  
`pandoc test1.md -f markdown -t html -s -o test1.html`
> 
The filename test1.md tells pandoc which file to convert.  
The -s option says to create a “standalone” file, with a header and footer, not just a fragment.  
And the -o test1.html says to put the output in the file test1.html.  

