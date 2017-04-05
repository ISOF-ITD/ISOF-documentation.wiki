Exportera databasen till enskilda filar.

`node recordsToMultiFiles.js [output-dir]`

Importera sägen filarna i Mallet. Lista övar svenska "stopwords" finns här: [https://github.com/stopwords-iso/stopwords-sv](https://github.com/stopwords-iso/stopwords-sv)

`mallet import-dir --input [input-dir] --output sagenkarta-topic-input.mallet --keep-sequence --remove-stopwords --stoplist-file stopwords-complete`

Train topic model och exportera tabeller.

`mallet train-topics --input sagenkarta-topic-input.mallet --num-topics 20 --optimize-interval 20 --output-state topics-state.gz --output-topic-keys sagenkarta-keys.csv --output-doc-topics sagenkarta-topis.csv`