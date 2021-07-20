* "#" creates a comment that will not be read as code
* Tools-Global Options- Git/SVN allows you to get SSH key to connect to GitHub
* commit and push to save and update changes to code on GitHub
* na.rm = TRUE - removes NA from data when pulling statistics
* rm( ) removes selected data frame
* if spaces in header use ``
* c(0:36) creates a sequence, : means increase by 1
* (...)- input of a function or mathematical function
* [...]- indices or location values
* {...}- loop command
* = something is equal
* == test of equality
* logical operators: ==, <, <=, >, >=, !=
* [...,...] Number of rows, number of columns
* [...,] row, all columns
* [,...] all rows, column
* c- concatenate, stacks them
* cbind- adds lists to create columns
* rbind- adds lists to create rows
* df <- data.frame() to create data frame, must be the same number of observations
* for easier readability, can break lines within parentheses after comma 
* ::- go to this package and use command from this package ex) stats::filter
* select(dataframe, col, col)- slims down data by selecting certain columns
* filter works for rows
* pivot_longer- lengthen data (computer can read it easier)
* pivot_wider- widen data (more logical for us to read)
* paste- sticks given things together
* na_if(..) changes values such as -9999 to NA
* nrow- number of rows
* colSums- adds columns up
* rep- repeat
* filter(str_detect(column, "what you're looking for))- useful when needing to separate values 

Rmarkdown/graphing
* knit- output to word, pdf or html
* "```" means code
* {r in R 
* echo = FALSE - does not pass it to the document
* link with "[ ]    ( )"
* two spaces at the end of lines so R Markdown knows to go to the next line
* ggplot- exclusively uses data frames, + allows you to layer
* geom_bar specifies bar graph
* ggtitle() allows you to create a title for graph
* labs- labels (x = "", y = "")
* xlim, ylim to set limits
* element_blank- means don't put those in the plot
* *Text* * italics 
* **Text** ** bold
* when saving images, important to save as EPS

Rcolorbrewer: https://www.r-graph-gallery.com/38-rcolorbrewers-palettes.html