Well, it's absolutely awesome that this exists, and there's a huge quantity of information.  The insight I've always had _as a student_ is that the best pedagogical approach is to structure the learning around a real, running example.  This way you can branch out to the concepts everyone will need (vectors, data frames, reading data, running analyses ...) but always return to the larger context, so you have a end-to-end research _story_.  This is what _none_ of the books and online guides do, and it's what will work!  It would also provide a scaffold for seminars/workshops as students can apply the techniques they've learnt/are learning in the template study to their own research, whatever stage it's at.

## Other Topics

* DRY e.g. https://hilaryparker.com/2013/04/03/personal-r-packages/
* Patterns
  * `expand.grid(...) %>% rowwise() %>% do(.,foo(...))`
    * It would take you years to find this pattern without a mentor.  It's something you're likely to have to do with every data set i.e. _As a psychologist, I want to pre-process the data collected for each participant._