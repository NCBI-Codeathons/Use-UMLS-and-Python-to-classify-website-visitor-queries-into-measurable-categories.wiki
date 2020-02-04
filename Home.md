# How to implement an MVP version of this project

This is a **codeathon repo**, meaning, we spent three days coding what we thought would be a cool app. Three days of designing, blocking out, and coding is shorter than you might think. The repo is a bit of a mess. Therefore some revisions afterward were needed to pull out and enhance a minimum viable product (MVP) that reduces the complexity in exchange for an easier-to-user tool set.

This wiki will highlight a VERY SMALL part of the work, that a person with basic Python knowledge, and a web person with information architecture knowledge, can use to build your own a "minimum viable product." The MVP is comprised of 4 scripts that can run on out-of-the-box exports from Google Analytics, to classify your health/medical search logs to
* The Unified Medical Language System (UMLS)
* Your own site-specific additions such as branding, person names, etc.

See the README on the [repo home page[(https://github.com/NCBI-Codeathons/Use-UMLS-and-Python-to-classify-website-visitor-queries-into-measurable-categories) for more about WHY you would benefit from doing this; here you will learn more about the HOW.

If your site is similar to the pilot site, an intern who knows basic Python and an IA person should be able to tag 70 percent of your search volume within one week, and render the results in Tableau. We recommend a drill-down discovery interface at four levels of specificity, and interactive charts. The process will be much faster if the two roles can be handled by one person, or the two people are co-located.

In the pilot site, after analyzing three months of both log types with the clustering / lexical similarity procedure and manually building the files within data/matchFiles, 70 percent of the search volume could be tagged by running scripts 01, 02, and 05 from the command line without intervention.

To understand the project file structure, see [https://drivendata.github.io/cookiecutter-data-science/](https://drivendata.github.io/cookiecutter-data-science/).

Click links on the right to learn more. 

You may post issues in the issues section, but support may not be available.