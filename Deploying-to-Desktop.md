
Building the actual Jar files that are deployed uses an ad-hoc and very much legacy process.  Overall, 
all the java sources are compiled independently of eclipse, then a windows command script builds all
the classes into jars, and signs all the jars.  The results is a ready-to-deploy folder full of jars.

