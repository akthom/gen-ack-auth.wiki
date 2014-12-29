Welcome to the gen-ack-auth wiki!


**Technoscience subset Proof of Concept for field exam:**

1. Corpus --
Previous work has focused on "bioinformatics" as our exemplar technoscience discipline.   For this small run, will:
 <br>a) Continue work with initial three journals studied, but expand to include most recent corpus
 <br>b) possibly expand to include more journals.  This might be too time consuming because who knows where each journal's acknowledgement statements are stored (might not be in <ack> tag)
1. Precision and recall --
Do a quick assessment of this -- then do a "brute force" find-and-replace of non-people PERSONS and then reassess
1. Gender sort of authors and acknowledgees
1. analysis

**For fuller study**

1. if we add more journals -- need to better explore where acknowledgements are stored in each journal's JATS.  This is going to be highly irregular.  Might need to think of a better way of automatically testing this out.
1. Need to more formally test the NER's precision and recall, and then explore whether we can add a "stop list" of funders that seem like names. 
<br> -may need to train our own classifier.
