import spacy
from nltk import ngrams

nlp=spacy.load("en_core_web_sm")
sentence5="""Machine learning is best platform"""
doc=nlp(sentence5)
unigram=ngrams(doc, 1)
print(list(unigram))
biagram=ngrams(doc, 2)
print(list(biagram))
trigram=ngrams(doc, 3)
print(list(trigram))
