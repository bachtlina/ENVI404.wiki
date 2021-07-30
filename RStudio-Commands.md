* "#" creates a comment that will not be read as code
       * helpful to place comments next to code so you remember what you did when coming back to the code later
* Tools-Global Options- Git/SVN allows you to get SSH key to connect to GitHub
* commit and push to save and update changes to code on GitHub
* na.rm = TRUE - removes NA from data when pulling statistics
* rm( ) removes selected data frame
       * ex) df in environment but you want to remove it rm(df)
* if spaces in header use ``
       * ex)`Title with space`
* c(-:-) creates a sequence, : means increase by 1
       * ex) c(1:36)-1,2,3,4,5,6,...36
* (...)- input of a function or mathematical function
* [...]- indices or location values
* {...}- loop command
* = something is equal
* == test of equality
* logical operators: ==, <, <=, >, >=, !=
* [...,...] Number of rows, number of columns
       * [1,2] 1st row, 2nd colun
* [...,] row, all columns
       * [2,] 2nd row, all columns
* [,...] all rows, column
       * [,3] all rows, 3rd column 
* c- concatenate, stacks them
      * ex) c(1,4,6,12,8,24) creates column with those numbers 
* cbind- adds lists to create columns
     * ex) columns <- cbind(column1, column2, column3)
* rbind- adds lists to create rows
     * ex) rows <- rbind(row1, row2, row3)
* df <- data.frame() to create data frame, must be the same number of observations
     * ex) df <- data.frame(wi, vi, ui) data frame created for adv.analysis
* for easier readability, can break lines within parentheses after comma 
* ::- go to this package and use command from this package, helpful if multiple packages are being used with similar command names
     * ex) stats::filter
* select(dataframe, col, col)- slims down data by selecting certain columns
     * ex) select(df, wi, vi)
* filter works for rows
* pivot_longer- lengthen data (computer can read it easier)
* pivot_wider- widen data (more logical for us to read)
* paste- sticks given things together
* na_if(..) ex) na_if(-9999) changes values such as -9999 to NA
* nrow- number of rows
     * ex) in loop if you want to select each row in data prcp (i in 1:nrow(prcp))
     * ex) ggplot2-grid.arrange(p1, p2, nrow=1) tells it to create one row with both graphs 
* colSums- adds columns up
* rep- repeat
     * ex) > rep(8,4)- 8 8 8 8,  rep(NA,6)- NA NA NA NA NA NA, rep(1:5)- 1 2 3 4 5
* filter(str_detect(column, "what you're looking for))- useful when needing to separate values 
* if there is an issue with ï.. being placed in data header (rename(df, time = ï..time))
* create array to fill with data ex) uiuj <- array(NA, dim = c(3,3)) 3 rows by 3 columns, fills with NA until data is placed within

Rmarkdown/graphing
* knit- output to word, pdf or html
* "```" means code
* {r in R 
     * ``` (starts chunk)
          {r}
       ``` (ends chunk)
* echo = FALSE - does not pass it to the document
     * want to run plot but not show code that comes along with plot
* warning = FALSE - hides warning messages from showing up in knitted document
* link with "[ ]    ( )"
* two spaces at the end of lines so R Markdown knows to go to the next line
* ggplot- exclusively uses data frames, + allows you to layer
* geom_bar specifies bar graph
* ggtitle() allows you to create a title for graph
* labs- labels (x = "", y = "") or xlab() ylab()
* xlim, ylim to set limits
      * ex) xlim(-2, 2) ylim(-2, 2)
* element_blank- means don't put those in the plot
      * ex) if i want to remove x axis title- axis.title.x = element_blank()
* *Text* * italics 
* **Text** ** bold
* when saving images, important to save as EPS
* theme(aspect.ratio= 1) makes ggplot graph a square, important in publications

library(grid)
library(gridExtra)
* grid.arrange helps to place multiple graphs together
* need to name graph letter and number- p1 <- ggplot(...)
     * ex) grid.arrange(p1, p2, arrangeGrob(p3, p4, p5, p6, nrow=4), nrow=1, top = "Allegheny River")- p1 and p2 are in one row together, arrangeGrob adds next 4 graphs on the side in 4 rows
     * when using arrangeGrob to place multiple graphs together, top = will give you universal title, right = textGrob("") and left = textGrob("") will place titles on left and right, bottom = textGrob("") will give footnote

library(latex2exp)
* helpful when using subscripts and superscripts
        * ex) TeX('$W_i$') makes i subscript

Rcolorbrewer: https://www.r-graph-gallery.com/38-rcolorbrewers-palettes.html