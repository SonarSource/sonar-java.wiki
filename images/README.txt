# Adding images to the wiki

Images can be added to this git repository, pushed on github, and used in the markdown using the following syntax:
[[images/man-fails-to-understand.png]]

# Generated images

Images in `automaton` directory have been generated from the file `automaton/regex-graph.txt`.

All `png` in the `automaton` directory can be deleted and re-generated using the command:
```
git clone git@github.com:alban-auzeill/regex-graph.git
cd regex-graph
./gradlew build
rm path/to/sonar-java.wiki/images/automaton/*.png
./gradlew run -Dworking-dir=path/to/sonar-java.wiki/images/automaton -Dgenerate=regex-graph.txt
```
