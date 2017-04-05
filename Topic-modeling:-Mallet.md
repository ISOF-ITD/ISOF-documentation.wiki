Exportera databasen till enskilda filar.

`node recordsToMultiFiles.js [output-dir]`

Importera sägen filarna i Mallet. Lista övar svenska "stopwords" finns här: [https://github.com/stopwords-iso/stopwords-sv](https://github.com/stopwords-iso/stopwords-sv)

`mallet import-dir --input [input-dir] --output sagenkarta-topics.mallet --keep-sequence --remove-stopwords --stoplist-file stopwords-complete`

Train topic model och exportera tabeller.

`mallet train-topics --input sagenkarta-topics.mallet --num-topics 20 --optimize-interval 20 --output-state output/topics-state.gz --output-topic-keys output/sagenkarta-keys.csv --output-doc-topics output/sagenkarta-topis.csv`

`mallet train-topics --input sagenkarta-topics.mallet --num-topics 10 --optimize-interval 20 --output-state output/state.gz --output-topic-keys output/topic-keys.csv --output-doc-topics output/doc-topics.csv --xml-topic-report output/topic-report.xml --xml-topic-phrase-report output/topic-phrase-report.xml --diagnostics-file output/diagnostics.xml --word-topic-counts-file output/word-topic-counts.csv`